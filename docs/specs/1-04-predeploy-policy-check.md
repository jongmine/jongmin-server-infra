# 1-04 배포 전 검사 (conftest)

상태: 대기 · 마일스톤: 1

## 목적

테넌트의 compose가 서버 격리를 깨지 않는지 배포 전에 검사한다. 검사기는 conftest(OPA/Rego),
**허용 목록** 방식이다([ADR 0009](../adr/0009-tenant-isolation-and-predeploy-check.md)). 허용 키와 거부 예제는 [부록](1-04-allowlist.md).
Komodo에 연결하는 것은 2단계다. 여기서는 **규칙과 그 시험**을 레포에서 완성한다.

## 범위 밖

- Komodo `pre_deploy` 훅 연결과 실제 배포 중단 시험(2a, Komodo를 세운 직후의 첫 시험). gibson에 conftest 설치와 규칙 배치(`/opt/policy/`, [ADR 0014](../adr/0014-host-accounts-and-paths.md), Ansible 몫, 2단계).
- 관리자 스택(`stacks/`) 검사, 라우트 파일 검사, 이미지 취약점 스캔, 이미지 출처 제한, 수집 대상으로 테넌트용 Alloy 설정을 만드는 일(2a).

## 만들 것

- `policy/` — Rego 규칙. [허용 목록](1-04-allowlist.md)에 없는 키·값은 거부한다(서비스 항목과 최상위 키 모두).
- `policy/check-compose` — 입력: compose 파일 경로, 테넌트 이름, 고정 프로젝트 이름. `docker compose -p <고정 이름> --profile "*" config`로
  **해석을 마친 결과**에 대해 `tenants/<테넌트>/policy.yml`을 데이터로 넣어 conftest를 실행한다. 위반이 있으면 종료 코드 1과
  위반 목록(서비스 이름, 항목, 이유)을 출력. 해석 결과에는 프로젝트·네트워크·볼륨 이름이 항상 채워지므로 이름은 **값으로 비교**한다
  (네트워크·볼륨·configs = `<프로젝트>_<키>`, 배정된 프록시 네트워크만 예외). 해석 뒤 사라지거나 덮이는 것은 원본 compose에서 검사한다:
  최상위 `name:`, `env_file`·`include`·`extends.file`(심볼릭 링크를 실제 경로로 풀어 스택 폴더 안인지 비교). 예외 bind mount도 정책 파일의 경로와 compose의 경로를
  실제 경로로 풀어 비교한다. 금지 목록도 같은 방법으로 푼다: 소켓의 실제 경로와 그 모든 상위 폴더(`/`, `/run`, `/var/run` 포함)가 금지 대상이고, 적힌 경로와 풀린 경로 중 하나라도 해당하면 예외에 적혀 있어도 거부한다. 풀 수 없는 경로는 거부한다.
- `tenants/<테넌트>/policy.yml` — 첫 테넌트의 정책 파일. 폴더 이름은 테넌트의 실제 이름을 쓴다(사용자에게 확인). 형식:
  `tenant`(테넌트 이름), `proxy_network`(배정 프록시 네트워크), `stacks`(스택 목록: 프로젝트 이름마다 메모리 합계·pids 합계 한도. 테넌트 전체 한도는 그 합), `db_ports`(DB 직접 접속 예외 포트),
  `scrape`(수집 대상: service·port·path), `exceptions.bind_mounts`(service·host_path·container_path·read_only·reason)·`exceptions.cap_add`(service·cap·reason, 둘 다 빈 채로). 예시는 [부록](1-04-allowlist.md).
- `policy/tests/` — 통과 예제와 거부 예제 compose 쌍, 그리고 전부 돌리는 `policy/tests/run`.

## 완료 조건

`policy/tests/run` 한 번으로 아래가 모두 확인된다.

1. 규칙을 지킨 compose → 종료 코드 0.
2. 아래 각각을 **하나만** 위반한 compose → 종료 코드 1, 출력에 해당 항목 이름이 있다.
   - 권한: `privileged: true` / `network_mode: host` / `pid: host` / `cap_add`의 `SYS_ADMIN`, `CAP_SYS_ADMIN`, `ALL`, `NET_BIND_SERVICE` (값과 무관하게 거부, 각각 따로)
   - 마운트: Docker 소켓(짧은·긴 문법) / 스택 폴더 안 bind mount(`./data`) / 스택 폴더 밖 bind mount(`../` 포함) / 스택 폴더 밖 `env_file` / 폴더 밖을 가리키는 심볼릭 링크인 `env_file` / 최상위 `volumes`의 `driver`·`driver_opts`(값과 무관하게 거부, 각각 따로)
   - 포트: `ports:`의 DB 예외가 아닌 포트(`"8080:80"`, 호스트 포트를 생략한 `"80"`, 긴 문법 각각) / DB 예외 포트인데 바인딩 주소가 없음(`"5432:5432"`) 또는 입력값과 다름
   - 이름: `container_name` / 네트워크 `aliases` / `links` / 점이 들어간 서비스 이름 / 원본 compose에 최상위 `name:`이 있음 / 입력한 프로젝트 이름이 `<테넌트>`도 `<테넌트>-…`도 아님 / 정책 파일의 스택 목록에 없음 (각각 따로)
   - 네트워크: `external: true`인데 배정된 프록시 네트워크가 아님(다른 테넌트의 네트워크 포함) / `name:`이 `<프로젝트>_<키>`와 다름
   - 볼륨: `name:`이 `<프로젝트>_<키>`와 다름 / `external: true` (각각 따로)
   - 자원: 메모리 상한 없음 / pids 상한 없음 / 상한이 0 이하(`pids_limit: -1`, `mem_limit: 0` 각각, 상한 없음으로 본다) /
     메모리 상한, pids 상한(`pids_limit` 또는 `deploy.resources.limits.pids`) × `deploy.replicas`(없으면 1)의 합이 그 스택의 한도 초과(메모리·pids 각각, `replicas: 3`으로만 넘는 경우도 각각 따로)
   - configs: 최상위 `configs`의 `file:` / `environment:` / `external:` / 해석 결과의 `name:`이 `<프로젝트>_<키>`와 다름 (각각 따로)
   - 허용 목록 밖의 키: [부록](1-04-allowlist.md) 거부 예제 표의 키 하나하나 / `profiles` / `scale` /
     표에 없는 키 `sysctls`, `cgroup_parent`, `runtime`, `memswap_limit`, `deploy.resources.reservations`, 서비스 네트워크의 `mac_address` (각각 따로)
3. 아래는 통과한다.
   - 정책 파일 예외의 (서비스, 호스트 경로, 컨테이너 경로, 읽기 전용)과 정확히 같은 bind mount(경로는 실제 경로로 풀어 비교, 한 값만 달라도 거부, 따로 시험. 시험은 임시 폴더를 만들어 쓴다) / 예외에 적힌 `cap_add`
   - 인라인 `content:`만 쓴 `configs`
   - 정책 파일에 적힌 DB 예외 포트이고 바인딩 주소가 입력값과 같음(그 밖의 `ports:`는 거부)
   - compose 안에서 만든 네트워크(`default` 포함). DB가 내부 네트워크에만 있는 compose
4. 예외에 Docker 소켓, `privileged`, DB 예외 밖의 포트를 적어도 여전히 거부된다.
   소켓을 포함하는 상위 폴더(`/`, `/run`, `/var/run`)의 마운트도 예외와 무관하게 거부된다(읽기 전용 포함, 각각 따로 시험). 예외에 적힌 경로가 소켓 폴더를 가리키는 심볼릭 링크인 경우, 소켓 파일을 직접 가리키는 링크인 경우도 각각 거부.
5. 문법이 틀린 compose나 없는 정책 파일, 스택 항목에 `memory`나 `pids`가 없거나 0 이하 → 종료 코드 1 (각각 따로, 열린 채로 통과하지 않는다).
6. 규칙이 0개 로드되면(빈 `policy/`로 실행) → 종료 코드 1.
7. 위반이 둘 이상이면 전부 출력한다.
8. `conftest verify --policy policy/` 가 통과한다(Rego 단위 시험). 허용 키 집합이 부록 표와 같은지 보는 단위 시험이 있다.

Red 확인: 규칙을 "항상 통과"로 둔 상태에서 `policy/tests/run`이 실패해야 한다. 이 출력을 PR에 남긴다.

DB 예외 포트의 바인딩 주소([ADR 0013](../adr/0013-two-tier-proxy.md))는 레포에 적지 않고 환경 변수 하나로 받는다. 시험에는 문서용 주소
(RFC 5737, 예: `192.0.2.10`)를 쓴다. 정책 파일의 한도·포트 값은 사용자에게 확인한다. 검사와 배포가 같은 `-p`·`-f`·`.env`를 쓰는지는 2a 연결 때 확인한다.

## 전환과 되돌리기

서버에 영향이 없다. 되돌리기는 PR revert. 지금 운영 중인 테넌트의 compose가 이 검사를 통과하는지는 여기서 강제하지 않는다. 결과만 확인해 테넌트 팀과 협의할 목록으로 사용자에게 전달한다(공개 이슈에 쓰지 않는다).

## 참고

[ADR 0009](../adr/0009-tenant-isolation-and-predeploy-check.md) · [ADR 0013](../adr/0013-two-tier-proxy.md) · [tenants.md](../tenants.md)
