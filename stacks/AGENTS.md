# stacks/ — 무엇을 띄울지

관리자가 운영하는 서비스의 compose 파일. Komodo가 이 폴더를 읽어 배포한다.
테넌트의 compose는 여기에 두지 않는다(테넌트 레포에 있다).

## 구조

```
<서버>/<스택>/compose.yaml      예: fender/observability/compose.yaml
<서버>/<스택>/<설정 파일>        compose가 마운트하는 설정은 같은 폴더에
common/<스택>/                  모든 서버에 띄우는 것 (예: 수집 에이전트)
gibson/traefik/routes/<테넌트>.yml   테넌트 라우트. 테넌트 팀이 한 줄을 PR로 올린다
fender/komodo/                  Komodo 설정 (Resource Sync)
```

폴더 하나 = Komodo Stack 하나. 함께 배포되고 함께 죽어도 되는 것끼리 한 스택으로 묶는다.
예외: `fender/komodo/`는 스택이 아니라 Resource Sync 설정이다(Core는 Ansible이 띄운다, [ADR 0003](../docs/adr/0003-ansible-for-hosts-komodo-for-deploys.md)).
서버 추가 = `<서버>/` 폴더 추가 + Komodo에서 `common/` 스택을 그 서버에 연결.
`fender/komodo/`에도 주소·비밀값·tailnet 이름을 쓰지 않는다. 값을 밖에서 넣는 방법은 확인 필요.

## 작성 규칙

- 이미지 태그는 버전까지 고정한다. `latest` 금지. 올리는 것은 Renovate PR로.
- 비밀값은 compose에서 `${KEY}`로 읽는다. 파일에 값을 쓰지 않는다. 원본은 Infisical([ADR 0012](../docs/adr/0012-secrets-infisical.md)).
  Komodo가 값을 스택에 넘기는 경로(Periphery 설정의 `[secrets]`와 Environment의 `KEY=[[KEY]]`를
  계속 쓸지)는 **확인 필요**. compose 파일에 `[[KEY]]`를 직접 쓰지 않는다(치환되지 않을 수 있다).
- 모든 서비스에 `restart`, `healthcheck`, 메모리 상한을 둔다.
- 포트를 공개할 때는 필요한 것만. 서버 간 통신에 쓰는 포트는 Tailscale 인터페이스로만 받는다
  (호스트 방화벽이 강제하지만 compose에서도 의도를 드러낸다).
- compose 파일에는 서버 주소(Tailscale 주소 등)를 쓰지 않고 `${변수}`로 받는다(compose 파일에만 해당).
  테넌트 라우트의 뒤쪽 주소는 `서비스이름.네트워크이름`이라 서버 주소가 들어가지 않는다.
  marshall 라우트에 gibson 주소를 넣는 방법은 **확인 필요**, 3단계 명세에서 정한다(후보: Tailscale 기기 이름,
  Traefik 템플릿의 환경 변수). 아래 "템플릿 엔진을 끼우지 않는다" 규칙과의 관계도 그때 정한다.
- 테넌트 라우트 파일(`gibson/traefik/routes/`)에는 템플릿 문법(`{{`)을 쓰지 못한다. Traefik이 템플릿으로 해석해
  환경 변수를 읽을 수 있기 때문이다. CI에서 검사한다.
- 데이터는 named volume에. bind mount는 같은 스택 폴더 안의 설정 파일만.
- DB는 서비스마다 따로 둔다. 여러 서비스가 한 DB 서버를 공유하지 않는다.
- 서버별 보관 기간·자원 상한 같은 값은 compose에 직접 적는다. 템플릿 엔진을 끼우지 않는다.

## 검증

```bash
docker compose -f <서버>/<스택>/compose.yaml config -q     # 형식
promtool check rules <규칙 파일> && promtool test rules <시험 파일>   # 알림 규칙을 고쳤다면
```

배포는 Komodo UI의 Deploy 버튼. 배포 뒤 명세의 완료 조건을 실행한다.
마운트된 설정 파일만 바꾸면 compose와 이미지가 같아 Deploy로는 컨테이너가 다시 만들어지지 않는다.
그 서비스를 Komodo에서 재시작하거나(reload를 지원하면 reload) 다시 만든 뒤, 새 설정이 적용됐는지 확인한다.
