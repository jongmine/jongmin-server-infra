# 0005. SSO는 Keycloak

상태: 확정 · 2026-11-24 (2026-12-14 개정)

## 배경

관리 화면마다 계정이 따로였고, 일부는 프록시의 Basic Auth 하나로 보호했다.
테넌트 팀원에게 "자기 테넌트의 대시보드와 배포 화면만" 보여 주려면 사용자와 그룹을
한 곳에서 관리해야 한다.

## 결정

**Keycloak을 fender에 둔다. GitHub 로그인을 중계만 한다.** 비밀번호를 Keycloak에 두지 않는다.

- 관리자가 사용자를 미리 만들고 GitHub 계정과 연결한다. 아무 GitHub 계정이나 가입할 수 없다.
- 그룹은 테넌트 단위로 만들고 Keycloak에서 **손으로** 붙인다. GitHub 팀 자동 동기화가 아니다.
  그룹을 Grafana·Komodo에 전달하고, 그룹이 없는 사용자는 앱에서 거부한다.
- 예외: Keycloak 관리 콘솔과 Grafana·Komodo 최고 관리자는 로컬 계정 + 2단계 인증으로 둔다.
- Tailscale 로그인은 Keycloak에 연결하지 않는다.
- 첫 연결 대상은 Grafana, 다음은 Komodo다.
- DB는 Keycloak 전용 Postgres를 같은 compose 안에 둔다(서비스별 DB 분리).
- 사람을 뺄 때는 테넌트 그룹에서 제거(남은 그룹이 없으면 사용자 비활성화)하고, Grafana 세션·Komodo API 키·기기 공유·접근 규칙을 회수한다. CI용 키는 새로 발급한 뒤 옛 키를 폐기한다([tenants.md](../tenants.md)).
- Keycloak DB 복구 연습을 2b 완료 조건에 넣는다.

fender에 두는 이유: 계정 데이터는 상태이므로 집에 둔다([0002](0002-trust-zones-and-state-placement.md)).
테넌트 컨테이너와 같은 서버에 인증 서버를 두지 않는다.

## 확인 필요

- Keycloak 그룹 → Grafana 조직 자동 배정, Keycloak 그룹 → Komodo 권한 연결. 둘 다 아직 확인하지 않았다.
- 2b의 첫 시험으로 확인한다. 실패하면 Grafana만 GitHub 팀 방식으로 물러선다.

## 결과

- 테넌트 팀은 자기 Grafana 조직만 본다. 관측 데이터를 나누는 방법은 [0006](0006-observability-lgtm.md).
- 팀원 추가·제거가 그룹 한 곳에서 시작된다. 앱에 남은 세션·키는 따로 지운다.
- 비용: fender 메모리(컨테이너 상한 합에 포함, [0006](0006-observability-lgtm.md)), 업그레이드 부담.
  Keycloak이 멈추면 SSO 로그인이 막힌다. 로컬 관리자 계정으로 들어간다.

## 유지하는 이유

화면이 Grafana·Komodo 둘뿐이면 각 앱의 GitHub 로그인으로도 충분하다. 그래도 유지하는 이유는 **확장성**이다.
앱이 늘어도 로그인 연결과 그룹은 Keycloak 한 곳에서 정한다. 앱 안의 권한은 각 앱이 정한다.
로그인 제공자가 GitHub인 이유: 테넌트 팀원은 레포·PR 때문에 이미 GitHub 계정이 있고, 새 계정을 만들 필요가 없다.
다른 제공자(Google 등)는 필요할 때 Keycloak에만 추가한다. 앱 설정은 바뀌지 않는다.

## 검토한 대안

- Authentik, Authelia: 더 가볍다. Keycloak을 고른 이유는 실무에서 가장 흔히 만나는 도구이기 때문.
- 각 앱의 GitHub 로그인만: 위 "유지하는 이유".
