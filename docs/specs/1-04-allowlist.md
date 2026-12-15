# 1-04 부록: 허용 목록

명세 [1-04](1-04-predeploy-policy-check.md)의 배포 전 검사가 통과시키는 키. 허용 목록은 `docker compose config`로 해석한 결과에 적용한다. **목록 밖은 전부 거부한다.**
기준: Kubernetes Pod Security Standards(Baseline·Restricted)와 CIS Docker Benchmark의 컨테이너 실행 항목(특권, 호스트 네임스페이스, 호스트 경로 마운트, 호스트 포트, capability)에 맞췄다.

## 서비스에 허용하는 키

| 키 | 조건 |
|---|---|
| `image`, `command`, `entrypoint`, `environment`, `working_dir`, `user`, `restart`, `healthcheck`, `depends_on`, `expose`, `tmpfs`, `read_only`, `init`, `stop_signal`, `stop_grace_period`, `cap_drop` | — |
| `env_file` | 스택 폴더 안의 파일만. 원본 compose에서 심볼릭 링크를 실제 경로로 풀어 검사한다(`include`·`extends.file`도 같다) |
| `networks` | 이름 목록만(`aliases`, `ipv4_address` 등 하위 키 없음) |
| `volumes` | 최상위에 정의한 볼륨만(이름 없는 볼륨 `- /data` 거부). 옵션은 `read_only`만(`subpath`·`nocopy` 등 거부) |
| `configs` | 최상위 `configs`의 인라인 항목을 가리키는 것만 |
| `mem_limit`, `pids_limit`, `cpus`, `deploy.resources.limits`, `deploy.replicas` | 상한이 0 이하이면 "상한 없음"으로 본다 |

정책 파일의 예외로만 허용: `ports`(DB 직접 접속 예외 포트), `cap_add`(값과 무관하게 예외 밖은 전부 거부), bind mount.

## 최상위에 허용하는 키

| 키 | 조건 |
|---|---|
| `name` | 해석 결과에만 있다. 값이 고정 프로젝트 이름과 같아야 한다. 원본 compose에 있으면 거부 |
| `services` | 위 표의 키만 |
| `networks` | 빈 정의, `internal: true`, 배정된 프록시 네트워크의 `external: true`만. 해석 결과의 `name:`은 `<프로젝트>_<키>`(배정 프록시 네트워크는 그 이름)와 같아야 한다 |
| `volumes` | 빈 정의만. 해석 결과의 `name:`은 `<프로젝트>_<키>`와 같아야 한다 |
| `configs` | 인라인 `content:`만. `file:`·`environment:`·`external:` 원본은 거부. 해석 결과의 `name:`은 `<프로젝트>_<키>`와 같아야 한다 |
| `x-*` | 확장 필드(재사용용 조각) |

## 거부 예제

각 행의 키마다 따로 완료 조건 2의 거부 사례가 된다(완료 조건의 일부다. 구현 세션은 고치지 않는다).

| 키 | 왜 막는가 |
|---|---|
| `use_api_socket` | Docker 소켓에 닿는다. 마운트가 아니라서 마운트 검사에 걸리지 않는다 |
| `volumes_from` | 다른 컨테이너의 볼륨을 가져온다 |
| `network_mode: container:<이름>`, `pid`, `ipc`, `userns_mode`, `uts`, `cgroup` | 다른 컨테이너나 호스트의 네트워크·프로세스·공유 메모리·네임스페이스에 붙는다 |
| 최상위 `secrets`, 최상위 `configs`의 `file:` | 호스트 파일을 읽는다(`volumes` 밖이라 마운트 검사에 걸리지 않는다) |
| `post_start`, `pre_stop` | 훅을 특권으로 실행할 수 있다 |
| 최상위 `networks`의 `driver`(값과 무관, 예: macvlan), `driver_opts`, `ipam` | 집 내부망에 직접 닿거나 서버의 주소·경로를 가로챈다 |
| 서비스 네트워크의 `ipv4_address`, `aliases` | 주소나 이름으로 다른 대상을 가로챈다 |
| `build` | 서버에서 빌드한다. `context: /`로 호스트 파일을 이미지에 담을 수 있다 |
| `logging` | 로그 크기 상한을 우회한다 |
| `hostname`, `external_links`, `extra_hosts`, `dns` | 이름 조회를 바꿔 다른 대상으로 보낼 수 있다 |
| `devices` | 호스트 장치에 닿는다 |
| `security_opt` | seccomp·AppArmor 같은 보호를 끌 수 있다 |
| `labels` | 라우트·프로젝트 이름·수집 대상을 속일 수 있다 |

## 따로 정한 것

- **bind mount:** 스택 폴더 안 경로도 거부한다. 예외가 아닌 bind mount는 풀어 보지 않고 전부 거부한다(레포에 커밋한 심볼릭 링크가 폴더 밖을 가리킬 수 있다).
  예외는 정책 파일에 적힌 (서비스, 호스트 경로, 컨테이너 경로, 읽기 전용) 조합과 같을 때만 통과한다. 경로는 문자열이 아니라 실제 경로로 풀어 비교한다. `propagation` 같은 다른 옵션이 있으면 거부한다.
  금지 목록도 같은 방법으로 푼다: 소켓의 실제 경로와 그 모든 상위 폴더(`/`, `/run`, `/var/run` 포함)가 금지 대상이고, 적힌 경로와 풀린 경로 중 하나라도 해당하면 예외에 적혀 있어도 거부한다(소켓이나 소켓 폴더를 가리키는 링크 포함). 풀 수 없는 경로는 거부한다. 한계: 검사 뒤 배포 전에 링크가 바뀌면 못 잡는다. 예외 경로는 테넌트 컨테이너가 쓸 수 없는 곳에만 둔다.
- **`labels`:** 전부 거부한다. 라우트는 파일 방식([ADR 0013](../adr/0013-two-tier-proxy.md)), 수집 대상은 정책 파일로 정한다.
- **`configs`:** 설정 파일을 bind mount 대신 넣는 표준 방법이다. 인라인 `content:`만 허용한다.
  `read_only: true`인 서비스에는 인라인 configs를 쓸 수 없다(Compose가 거부한다. Compose 소스에서 확인).
  `content:` 안의 `${변수}`는 배포 프로세스의 환경 변수로 채워진다. ADR 0009의 2a 시험(배포 프로세스의 환경에 비밀값이 없다)이 `configs`에도 해당한다.

## 정책 파일 예시

형식은 명세 [1-04](1-04-predeploy-policy-check.md). 값은 예시다(실제 테넌트의 값은 구현 때 사용자에게 확인).
```yaml
tenant: quickpizza
proxy_network: quickpizza-proxy
stacks: { quickpizza: { memory: 2g, pids: 512 } }   # 프로젝트 이름마다 서비스별 상한 × replicas 합계의 한도
db_ports: [5432]                         # 바인딩 주소는 레포에 적지 않고 환경 변수로 받는다
scrape: [{ service: api, port: 9090, path: /metrics }]   # 관리자가 이 값으로 테넌트용 Alloy 설정을 만든다
exceptions: { bind_mounts: [], cap_add: [] }   # 항목마다 reason(사유)을 적는다
```
