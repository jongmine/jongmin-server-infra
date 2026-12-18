# 아키텍처

목표 구조와 구성 요소별 진행 상태. 결정의 이유는 [adr/](adr/)에 있다.

## 왜 바꾸는가

서버가 1대(Ryzen)에서 3대로 늘었다. 한 대에 프록시·앱·관측·관리 도구가 모두 얹혀 있던 구조를,
**서버마다 용도와 역할이 하나씩**인 구조로 정리한다. 그 과정에서 쓰지 않는 것을 덜어 낸다.

## 서버와 역할

| 서버 | 위치 | 신뢰 구역 | 역할 | 접근 |
|---|---|---|---|---|
| `marshall` | OCI VM (2 OCPU·8GB) | edge | 인터넷 진입점: 프록시, 침입 차단, 외부 점검 | 인터넷(80/443) |
| `gibson` | 집 (Ryzen) | workload | 테넌트 실행, 테넌트용 프록시 | Tailscale만 |
| `fender` | 집 (N100, 16GB) | platform | 관측, SSO, 배포 관리 | Tailscale만 |

원칙 두 가지([ADR 0002](adr/0002-trust-zones-and-state-placement.md)):

- **신뢰 구역을 섞지 않는다.** 인터넷에 열린 서버, 팀원이 쓰는 서버, 관리자만 쓰는 서버를 분리한다.
- **상태는 집에 둔다.** DB·지표·계정 데이터는 집 서버에. marshall은 언제든 다시 만들 수 있어야 한다.
  예외: Terraform 상태(Cloudflare R2)와 플랫폼 비밀값(Infisical Cloud)([ADR 0012](adr/0012-secrets-infisical.md)).

서버는 이중화하지 않는다. 한 대가 죽으면 그 역할만 멈추고, fender가 죽어도 서비스는 계속 돈다
([ADR 0011](adr/0011-failure-blast-radius.md)).

```mermaid
graph LR
    U((사용자)) -->|HTTPS| M
    subgraph OCI
        M[marshall<br/>Traefik · CrowdSec · blackbox]
    end
    subgraph 집
        G[gibson<br/>Traefik · 테넌트]
        F[fender<br/>Grafana · Mimir · Loki · Tempo · Pyroscope<br/>Keycloak · Komodo Core]
    end
    M -->|Tailscale| G
    G -.->|지표·로그·트레이스| F
    M -.->|지표·로그| F
    G -.->|배포: Periphery가 접속,<br/>Core가 명령| F
    M -.->|배포: Periphery가 접속,<br/>Core가 명령| F
    A((관리자·팀원)) -->|Tailscale| F
    A -->|Tailscale| G
```

집 공유기에는 포트포워딩을 두지 않는다. 외부 트래픽은 marshall을 거쳐 Tailscale로만 집에 들어온다.
요청은 marshall Traefik → gibson Traefik → 테넌트별 프록시 네트워크 순으로 간다
([ADR 0013](adr/0013-two-tier-proxy.md)). fender에는 프록시를 두지 않고 `tailscale serve`로 HTTPS를 붙인다.

## 계층

| 계층 | 도구 | 관리 대상 | 실행 위치 |
|---|---|---|---|
| 클라우드 | Terraform | OCI VM, Cloudflare DNS, Tailscale 접근 규칙 (상태는 R2) | 관리자 Mac |
| 서버 | Ansible | 계정, SSH, 방화벽, Docker, Tailscale, Komodo Periphery | 관리자 Mac |
| 비밀값 | Infisical Cloud | 플랫폼 비밀값 (`infisical run --`로 주입) | 관리자 Mac |
| 서비스 정의 | compose 파일 | 무엇을 어떤 설정으로 띄울지 | 이 레포 `stacks/` |
| 배포 | Komodo | compose를 서버에 적용 | fender(Core) ↔ 각 서버(Periphery) |
| 검증 | GitHub Actions | lint, 비밀값 검사, 형식 검사, 배포 전 검사 규칙 시험 | GitHub (배포는 하지 않음) |

테넌트는 **자기 레포의 compose 파일**로 배포한다. 이 레포는 서버와 규칙만 제공한다
([tenants.md](tenants.md)).

## 구성 요소 상태

상태: `운영`(새 구조로 동작) · `옛 구조`(동작 중이나 전환 대상) · `예정` · `제거 예정`

| 구성 요소 | 목표 위치 | 상태 | 비고 |
|---|---|---|---|
| Traefik v3 | marshall, gibson | 옛 구조 (gibson) | 둘 다 파일 방식 라우트, 지원 기간 안의 버전 |
| CrowdSec (+AppSec) | marshall | 예정 | fail2ban을 대체. marshall 로그만 본다 |
| blackbox exporter | marshall | 예정 | 외부 관점 점검, marshall→gibson 프록시 점검 |
| Mimir·Loki·Tempo·Pyroscope·Grafana | fender | 옛 구조 (gibson, Prometheus) | Prometheus를 Mimir로 바꿈([ADR 0006](adr/0006-observability-lgtm.md)) |
| Alloy (수집 에이전트) | 세 서버 | 예정 | 테넌트 이름을 붙임. cAdvisor·node-exporter 대체 |
| Keycloak | fender | 예정 | GitHub 로그인 중계만. 첫 연결 대상은 Grafana |
| Komodo Core / Periphery | fender / 세 서버 | 예정 | 접속은 Periphery가 시작, 명령은 Core가 내림. 설정은 Resource Sync(`stacks/fender/komodo/`). 실행 계정·경로는 [ADR 0014](adr/0014-host-accounts-and-paths.md) |
| Healthchecks.io | 외부 서비스 | 예정 | 알림 경로 자체 감시 |
| Infisical Cloud | 외부 서비스 | 예정 | 플랫폼 비밀값. ansible-vault를 대체 |
| 테넌트 DB 백업 | — | 뒤로 미룸 | 실사용자 데이터가 들어오기 전에 다시 필수. 플랫폼은 Grafana DB와 Keycloak DB를 2b에 |
| Tailscale 접근 규칙 | Terraform | 옛 구조 (수동) | 서버명 태그, 기본 차단 |
| Portainer | — | 제거 예정 | 쓰지 않는다. Komodo로 대체 |
| Homepage·Glances | — | 제거 예정 | Komodo·Grafana로 대체 |
| Datadog 에이전트 | — | 제거 예정 | |
| cloudflare-ddns | — | 제거 예정 | DNS가 marshall로 넘어간 **뒤에** 제거 |
| 옛 `roles/`·`playbooks/`·`inventory/` | — | 옛 구조 | 전환 완료 후 삭제 |

## 진행 단계

진행은 GitHub 마일스톤과 이슈로 추적한다. 이 문서의 상태표는 단계가 끝날 때 갱신한다.

| 단계 | 내용 | 끝났다는 기준 |
|---|---|---|
| 0 | 현재 구조의 급한 보완 (세부는 레포 밖 비공개 목록) | 비공개 목록의 항목이 모두 닫힘 |
| 1 | 레포 개편 (명세 1-01~1-04) | 새 Ansible 뼈대·비밀값 연결·CI·배포 전 검사가 레포에서 통과 |
| 2a | fender 기반: Tailscale 접근 규칙 → 수집·저장, Komodo, Grafana 로컬 관리자, 테넌트 이름 체계. `pre_deploy` 중단 시험은 Komodo를 세운 직후 첫 시험 | Mimir 7일 실측 기준 통과(Prometheus로 물러선 경우에도 같은 실측 기준을 적용한다, [ADR 0006](adr/0006-observability-lgtm.md)), 재부팅 뒤 손대지 않고 전부 복구 |
| 2b | fender 로그인·테넌트: Keycloak → 조직 자동 배정 시험(실패 시 Grafana만 GitHub 팀 방식, [ADR 0005](adr/0005-keycloak-sso.md)) → 테넌트별 Grafana 조직 → QuickPizza. Grafana·Keycloak DB 백업 | Keycloak DB 복구 연습 통과, QuickPizza가 내부 배포되고 관측이 연결됨 |
| 3 | marshall (edge): 옛 gibson Traefik을 뒤쪽으로 두고 전환 | 외부 트래픽이 marshall을 거치고 집 포트포워딩 0 |
| 4 | gibson (workload): 새 Traefik, 테넌트 이전 | 테넌트가 Komodo로 배포, 옛 구조 삭제 |

- QuickPizza는 예시 테넌트다. 2b에서는 내부 배포와 관측 연결까지, 바깥 점검(canary) 역할은 4단계 뒤.
- 4단계의 DB 이전: 직전에 `pg_dump`를 한 번 받고, 옛 Postgres를 먼저 멈춘 뒤 새 컨테이너에 볼륨을 붙인다.

각 단계는 **새것을 옆에 세우고 → 검증하고 → 전환하고 → 옛것을 지우는** 순서로 진행한다.
단계 사이에는 서비스가 계속 동작해야 한다.

## 정해야 할 것

내용은 아직 정하지 않았다. 해당 단계의 명세를 쓰기 전에 정한다.

- 서버 OS·Docker 엔진 업데이트를 누가 언제 하는지(테넌트 팀 공지 포함).
- 관리자 Mac을 잃었을 때의 복구 절차(Terraform 상태, Infisical 로그인, SSH 키, 뿌리 계정 복구 코드).
- R2·Infisical 과금 알림.
- 위협 모델 문서 한 장(0단계 이후에 쓴다).

## 서버를 추가할 때

역할 그룹에 서버를 넣는 것으로 끝나게 설계한다. 고칠 곳은 네 군데다.

1. `terraform/` — 클라우드 서버라면 서버 목록에 한 줄, Tailscale 태그 추가
2. `ansible/inventory/hosts.yml` — 역할 그룹에 호스트 추가, 필요하면 `host_vars/<서버>/`
3. `stacks/<서버>/` — 그 서버에 띄울 compose
4. 이 문서의 "서버와 역할" 표

역할 그룹(`edge`/`workload`/`platform`)에 속하지 않는 새로운 용도라면 그룹을 추가하고 ADR을 쓴다.
호스트명은 기타 브랜드에서 고른다.

이름에는 세 층이 있고 바꾸는 시점이 다르다. 인벤토리 이름은 1단계부터 새 이름을 쓴다.
OS 호스트 이름과 Tailscale 기기 이름은 함께 바꾸며, fender는 2a 첫 작업, gibson은 4단계 끝(테넌트가 Komodo로 넘어간 뒤, 옛 구조 삭제 전)이다.
지표·로그 라벨과 Komodo 서버 이름은 인벤토리 이름에서 뽑으므로 그 사이에도 새 이름으로 보인다. 접근 규칙은 이름이 아닌 태그로 쓴다([ADR 0008](adr/0008-tailscale-access-model.md)).
OS는 전환이 끝날 때까지 Ubuntu 24.04 LTS에 머문다. 구조 전환과 OS 업그레이드를 겹치지 않는다.

## 옛 문서

개편 전 가이드(Traefik·Portainer·모니터링·CD 스크립트 등)는 옛 구조를 설명하므로 삭제했다.
필요하면 git 이력에서 그 가이드들을 지운 커밋의 부모를 본다:
`git log --diff-filter=D --oneline -- docs/`로 커밋을 찾고 `git show <커밋>^:docs/<파일명>`.
