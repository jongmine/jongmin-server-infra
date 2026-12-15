# 0013. 진입 경로는 2단 프록시(파일 방식)

상태: 확정 · 2026-12-14 · [0004](0004-traefik-at-edge.md)·[0008](0008-tailscale-access-model.md)·[0009](0009-tenant-isolation-and-predeploy-check.md)의 해당 부분을 대체

## 배경

[0008](0008-tailscale-access-model.md)·[0009](0009-tenant-isolation-and-predeploy-check.md)는 테넌트마다
호스트 포트 대역(예: 10000~10099)을 주고 접근 규칙을 대역 단위로 열었다. 테넌트가 늘수록 열린 포트와
규칙이 늘고, marshall에서 대역 전체(DB 포트 포함)에 닿는다.
[0004](0004-traefik-at-edge.md)는 gibson에 둘째 프록시를 두는 안을 "나중에, 라벨로" 적어 두었다.

## 결정

```
인터넷 → marshall Traefik(TLS, CrowdSec, 파일 라우트) → Tailscale
      → gibson Traefik(파일 방식, 진입점 하나) → 테넌트별 프록시 네트워크 → 컨테이너
```

- 프록시는 marshall·gibson 모두 Traefik(지원 기간 안의 버전). fender에는 두지 않고 `tailscale serve`로 HTTPS를 붙인다.
- 테넌트별 호스트 포트 대역은 폐기한다. 테넌트 구분은 `Host` 헤더로 한다.

지키는 조건:

1. 테넌트마다 프록시 네트워크를 따로 둔다.
2. gibson Traefik은 출발지가 marshall일 때만 받는다(Traefik 설정에서).
3. `forwardedHeaders.trustedIPs`는 marshall 주소 하나.
4. 라우트의 뒤쪽 주소는 `서비스이름.네트워크이름`.
5. 호스트 포트는 DB 직접 접속용만 예외. Tailscale 주소에만 묶고, marshall에는 열지 않는다.
6. Docker 주소 풀을 넓힌다(테넌트마다 네트워크가 는다).
7. 공개 서비스 추가는 테넌트 팀이 `stacks/gibson/traefik/routes/<테넌트>.yml`에 라우트 한 줄을 PR로 올리고 관리자가 승인한다.

관측: CrowdSec은 marshall 로그만 본다. marshall → gibson 프록시를 blackbox로 점검하고,
gibson에서 "상대가 marshall이 아닌 요청"에 경보를 건다.

## 결과

- gibson에 열린 포트는 프록시 하나와 DB 예외뿐이다. 테넌트가 늘어도 늘지 않는다.
- marshall이 침해되어도 gibson에서 닿는 곳은 프록시 포트 하나(공개된 HTTP 경로)다.
- 비용: gibson Traefik이 새 단일 장애 지점이 된다(멈추면 모든 테넌트 서비스가 멈춘다).
  라우트는 여전히 관리자 승인을 거친다.

## 검토한 대안

- 포트 대역 유지: 위 배경의 문제.
- gibson Traefik을 Docker 라벨로(Docker provider): 기각. 이미지의 `LABEL`은 compose 검사로 못 잡는다.
  라벨로 공용 프록시 설정 전체를 건드릴 수 있다. Docker 소켓이 필요하다.

## 전환 주의

3단계에서는 marshall이 옛 gibson Traefik을 뒤쪽으로 두고 전환한다. 새 gibson Traefik은 4단계에서 세운다.
