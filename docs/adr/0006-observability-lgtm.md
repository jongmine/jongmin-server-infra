# 0006. 관측은 Grafana 스택

상태: 확정 · 2026-11-24 (2026-12-14 개정)

## 배경

지표·로그·트레이스 스택이 앱과 같은 서버(gibson)에 있었고, Datadog 에이전트도 함께 돌았다.
앱 서버가 죽으면 관측도 같이 죽었다. 요구는 "Datadog처럼 한 화면에서 지표→로그→트레이스를 오가는 것".
테넌트 팀에게도 그 수준의 관측을 자기 데이터만 보이게 제공하려 한다.

## 결정

**Mimir·Loki·Tempo·Pyroscope·Grafana를 fender에** 둔다. 수집은 각 서버의 **Alloy**가 맡는다
(컨테이너·서버 지표도 Alloy 내장 기능으로 받아 cAdvisor·node-exporter를 대체).

- Mimir는 2단계에 바로 넣는다(한 프로세스, classic 구조, Kafka 없이). Prometheus를 옮기지 않고 대체한다.
  버전을 고정하고, 마이너를 올릴 때마다 classic 구조 지원 여부를 확인한다.
- Pyroscope 프로파일링은 필수(앱 에이전트 방식).
- 앱은 OpenTelemetry(OTLP)로 자기 서버의 Alloy에 보낸다. Alloy가 fender로 전달한다.
- **테넌트 격리:** 테넌트 이름은 Alloy가 붙인다(앱이 정하지 않는다). Mimir 포트는 Alloy·Grafana만 닿는다
  (테넌트 컨테이너는 [0008](0008-tailscale-access-model.md)의 gibson 방화벽 규칙으로 막는다).
  Loki·Tempo·Pyroscope도 같은 방식으로 나눈다. 테넌트별 시계열 상한을 켠다. Grafana 조직은 테넌트별로 둔다.
  테넌트 팀은 자기 조직에서 편집 권한을 갖는다. 그 권한으로 만든 알림 연락처(webhook)가 내부 주소를 호출할 수 있는지는 확인 필요.
- 보관 기간: 보안 로그 90일, 앱 로그 30일, 지표 15일, 트레이스 3일.
- 알림은 4갈래: 플랫폼(관리자) / 테넌트(자기 조직의 규칙·연락처) / 배포(Komodo) / 알림 경로 자체 감시(Healthchecks.io).
  알림 규칙은 `promtool test rules`로 시험한다. Claude 사용량 모니터링은 하지 않는다.
- fender(16GB)의 컨테이너 메모리 상한 합은 12GB 이하로 잡는다.
- 외부 관점 점검은 marshall의 blackbox exporter가 한다. Datadog 에이전트는 제거한다.

## 2a 실측 기준

세 서버 수집을 붙이고 7일 운영한 뒤 본다. **수치는 독립 리뷰어의 제안값이다.**

- Mimir 메모리 상한 3GB에서 OOM 종료 0회, fender 전체 메모리 11GB 이하, 15분 부하 평균 2 이하.
- SSD 하루 쓰기량과 온도를 기록한다. 24시간 범위 대시보드가 5초 안에 열린다.
- **물러서는 기준:** OOM 종료 1회, 또는 위 항목 둘 이상이 일주일 내내 어긋남.
  물러서면 Prometheus로 가고 **테넌트별 지표 격리를 포기한다**(`tenants.md`에 알린다).

## 결과

- gibson이 죽어도 직전까지의 지표와 로그가 fender에 남는다.
- 비용: fender 한 대에 관측이 모여 있다. fender가 죽으면 플랫폼 알림이 멈추고, 알림 경로 감시가 그 사실을 알린다
  ([0011](0011-failure-blast-radius.md)).
- 보관 기간이 늘어 N100 SSD의 쓰기와 발열 부담이 커진다. 실측으로 확인하고, 디스크 온도 알림을 반드시 둔다.

## 검토한 대안

- Datadog 유지: 무료 범위가 좁고, 운영 경험이 남지 않는다.
- Prometheus 유지: 서버 3대에는 충분하지만 테넌트별 지표 격리가 안 된다. 실측 실패 시의 후퇴안이다.
- VictoriaMetrics 계열: 자원은 덜 쓴다. Grafana 스택을 고른 이유는 이미 운영 중이고 자료가 많아서.
