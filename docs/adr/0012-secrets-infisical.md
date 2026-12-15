# 0012. 비밀값은 Infisical Cloud

상태: 확정 · 2026-12-14 · [0007](0007-secrets-ansible-vault.md)을 대체

## 배경

[0007](0007-secrets-ansible-vault.md)은 ansible-vault 암호문을 어디에 둘지 정하지 못했다.
레포는 공개다. 암호문도 공개 레포에 두고 싶지 않고, 관리자 Mac에 평문을 두고 싶지도 않다.
테넌트 비밀값을 관리자가 받아 넣는 방식은 테넌트가 늘면 병목이 되고, 값이 관리자를 거친다.

## 결정

**플랫폼 비밀값은 Infisical Cloud(무료 요금제)에 둔다.** 암호문도 이 레포에 두지 않는다.

- Terraform·Ansible은 관리자 Mac에서 실행한다. 비밀값은 `infisical run -- <명령>`으로 주입받는다.
- Ansible에서 비밀값을 다루는 task에는 `no_log: true`를 붙이고, 필요하면 `diff: false`도 붙인다
  (`--check --diff`가 템플릿 diff에 값을 찍지 않도록).
- Terraform 상태는 Cloudflare R2에 둔다.
- Infisical은 **다섯 번째 뿌리 계정**이다(GitHub·Cloudflare·OCI·Tailscale과 같은 급).
  2단계 인증과 비상 사본 절차의 대상이다.

**테넌트 비밀값은 테넌트 팀이 자기 저장소에서 관리한다.**

- 테넌트 서비스가 컨테이너 시작 때 자기 저장소에서 직접 가져온다.
- 관리자는 그 저장소에 접근할 토큰 하나만 입력한다. 값 자체는 받지 않는다.
- 테넌트 팀이 Komodo 스택 설정을 바꿀 수 없는 것은 그대로다([0009](0009-tenant-isolation-and-predeploy-check.md)).

## 확인 필요

- Komodo가 플랫폼 스택에 비밀값을 넘기는 경로(Periphery 설정의 `[secrets]` 등을 계속 쓸지).
- 비상 사본을 어디에 어떻게 두는지. Infisical 과금 알림.

## 결과

- 레포에 비밀값도 암호문도 두지 않는다.
- 관리자 Mac에 평문 파일이 없다. Mac을 바꿔도 Infisical에 로그인하면 된다.
- 비용: 외부 서비스가 하나 는다. Infisical이 멈추거나 계정이 잠기면 Ansible·Terraform을 실행할 수 없다.
  이미 떠 있는 서비스에는 영향이 없다.

## 검토한 대안

- ansible-vault + 공개 레포 커밋: 가장 단순하지만 암호문이 영구히 공개된다.
- ansible-vault + 비공개 레포 또는 로컬 보관: 레포가 둘이 되거나, 파일을 다시 잃을 수 있다.
- SOPS + age: diff가 보이지만 암호문이 레포에 남는 점은 같다.
- 자체 운영 비밀값 서버(Vault, Infisical 자체 설치): 운영할 서비스가 늘고, 그 서버의 비밀값을 또 어디에 둘지가 남는다.
