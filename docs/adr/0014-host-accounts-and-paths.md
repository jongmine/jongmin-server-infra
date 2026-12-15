# 0014. 서버 계정과 파일 위치

상태: 확정 · 2026-12-16

## 배경

새 구조에서는 Ansible이 세 서버의 계정을 관리한다([0003](0003-ansible-for-hosts-komodo-for-deploys.md)). 그런데 누가 어떤 계정으로 들어오는지, Komodo Periphery가 어떤 권한으로 도는지, 스택 폴더와 배포 전 검사 규칙이 어디에 놓이는지는 정해져 있지 않았다. 테넌트 팀에게는 서버 계정을 주지 않는다([0009](0009-tenant-isolation-and-predeploy-check.md)).

## 결정

**계정** (세 서버 공통, Ansible이 관리)

| 계정 | 용도 | 권한 |
|---|---|---|
| 관리자 개인 계정 1개 | 사람의 접속. Ansible도 이 계정으로 들어와 권한을 올린다 | SSH 키만. 평소에는 Tailscale로만, 비상 시 집 서버는 내부망 SSH([0008](0008-tailscale-access-model.md)). sudo는 비밀번호 필요. `docker` 그룹에 넣지 않는다 |
| `komodo` 시스템 계정 | Komodo Periphery 실행 | 로그인 셸 없음, sudo 없음, `docker` 그룹 |
| `root` | — | 직접 로그인 금지 |

관리자를 `docker` 그룹에 넣지 않는 이유: 그 그룹은 사실상 root 권한이다. 필요하면 `sudo docker`를 써서 기록이 남게 한다.
Ansible 전용 계정은 만들지 않는다(관리자 한 명, 실행 위치는 관리자 Mac 하나). 테넌트별 리눅스 계정도 만들지 않는다(격리는 컨테이너·네트워크·배포 전 검사로 한다).

**경로**

| 경로 | 내용 | 소유·권한 |
|---|---|---|
| `/etc/komodo/periphery.config.toml` | Periphery 설정 | root 소유, `komodo` 그룹은 읽기만 |
| `/opt/komodo/` | Periphery의 `root_directory`. Komodo가 받은 레포와 스택 폴더(관리자 스택, 테넌트 스택). Periphery 키(`keys/`)와 스택별 `.env`도 여기에 놓인다 | `komodo` 소유. 사람이 직접 고치지 않는다. 하위 폴더 이름은 Komodo가 정한다(확인 필요) |
| `/var/lib/docker/` | Docker 데이터(기본 위치 그대로). named volume은 `volumes/<프로젝트>_<키>/` | Docker 기본값 |
| `/opt/policy/` | 배포 전 검사 규칙과 `tenants/<테넌트>/policy.yml` | root 소유, 읽기 전용. Ansible이 배치한다(2단계) |
| `/var/backups/<서비스>/` | DB 덤프를 잠시 두는 곳 | root 소유, 다른 계정은 읽지 못함. 옮긴 뒤 지운다 |

**Periphery 실행 방식:** systemd 시스템 서비스로 두고 `User=komodo`로 실행한다. 설치는 Ansible이 한다([0003](0003-ansible-for-hosts-komodo-for-deploys.md)). Periphery 설정에서 서버 터미널을 끈다(`disable_terminals = true`). 컨테이너 터미널은 테넌트에게 주므로 켜 둔다. fender의 Komodo Core(compose 파일과 DB 볼륨)의 위치는 2a 명세에서 정한다.

## 확인 필요

- Komodo 문서의 설치 스크립트: 시스템 설치는 바이너리 `/usr/local/bin/periphery`, 서비스 `/etc/systemd/system/periphery.service`, 설정 `/etc/komodo/periphery.config.toml`,
  `root_directory` 기본값 `/etc/komodo`이고 root로 돈다. 사용자 설치(`--user`)는 실행 계정이 `docker` 그룹에 있고 `root_directory`에 쓰기 권한이 있어야 한다.
  시스템 서비스를 `User=`로 돌리는 예는 문서에 없다. **2a에서 확인한다.** 막히면 root 실행으로 물러선다(아래 대안). Periphery 키를 `/etc/komodo/`로 옮길 수 있는지도 2a에서 확인한다.

## 결과

- 사람과 Ansible의 서버 작업은 모두 관리자 개인 계정의 sudo를 거친다.
- **한계:** `docker` 그룹에 든 `komodo` 계정은 사실상 root 권한이다. `/opt/policy/`를 root 소유로 두는 것은 실수와 단순한 덮어쓰기를 막는 것이지 보안 경계가 아니다.
- **한계:** 테넌트 스택 폴더는 모두 `komodo` 소유라 리눅스 권한으로는 서로 나뉘지 않는다. 그래서 배포 전 검사가 `env_file`·`include`·`extends.file`을 실제 경로로 풀어 비교한다([명세 1-04](../specs/1-04-predeploy-policy-check.md)). 폴더 밖 읽기를 막는 이 검사가 같은 나무 아래의 Periphery 키와 다른 스택의 `.env`도 지킨다.

## 검토한 대안

- Periphery를 컨테이너로 실행: 소켓을 쥔 컨테이너가 하나 더 생기고, 컨테이너 안 경로와 호스트 경로가 달라 bind mount가 헷갈린다.
- rootless Docker: 낮은 포트와 일부 네트워크 기능에 제약이 있고 기존 볼륨 소유권이 바뀐다. 4단계에서 gibson을 새로 세울 때 userns-remap과 함께 다시 본다.
- Periphery를 root로 실행(설치 스크립트 기본): 동작은 가장 확실하다. `User=komodo`가 2a에서 막히면 이쪽으로 물러선다.
