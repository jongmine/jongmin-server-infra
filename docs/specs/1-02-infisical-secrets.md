# 1-02 Infisical 비밀값 연결

상태: 대기 · 마일스톤: 1

## 목적

새 구조의 Ansible이 플랫폼 비밀값을 Infisical Cloud에서 받아 실행되게 한다.
레포에는 비밀값도 암호문도 두지 않고, 관리자 Mac에 평문 파일을 두지 않는다([ADR 0012](../adr/0012-secrets-infisical.md)).

## 범위 밖

- 옛 `inventory/group_vars/all/vault`의 수정이나 삭제.
- Komodo가 플랫폼 스택에 비밀값을 넘기는 경로(2단계, ADR 0012의 "확인 필요").
- Terraform 상태(R2)와 Terraform 인증 정보 주입(첫 Terraform 명세).
- 테넌트 비밀값(테넌트 팀이 자기 저장소에서 관리).
- 비상 사본 절차(내용이 아직 정해지지 않음).

## 만들 것

- Infisical 프로젝트와 환경 — 사용자가 콘솔에서 직접 만든다. 구현 세션은 값을 넣거나 보지 않는다.
  시험용 비밀값 `ANSIBLE_CANARY`(의미 없는 값) 하나만 사용자가 넣는다.
- `ansible/inventory/group_vars/all/vars.yml` — 환경 변수에서 읽는 연결 하나
  (`secret_canary: "{{ lookup('ansible.builtin.env', 'ANSIBLE_CANARY') }}"`).
- `ansible/verify/1-02.yml` — `secret_canary`가 비어 있으면 "`ANSIBLE_CANARY` 없음"으로 실패하고,
  있으면 값을 출력하지 않고 통과한다. 값이 결과에 들어갈 수 있는 task에는 `no_log: true`.
- `ansible/README.md`에 새 Mac에서의 준비 절차(Infisical CLI 설치, 로그인, 프로젝트 연결)를 5줄 이내로.
  프로젝트 연결 방식(`infisical init` 등)과 그 설정 파일을 커밋해도 되는지는 구현 전에 공식 문서로 확인한다.

## 완료 조건

1. `cd ansible && infisical run -- ansible-playbook verify/1-02.yml` 통과.
2. `infisical run` 없이 `cd ansible && env -u ANSIBLE_CANARY ansible-playbook verify/1-02.yml` 을 실행하면 0이 아닌 코드로 끝나고,
   무엇이 없는지(`ANSIBLE_CANARY`) 한 줄로 알려 준다.
3. 1번을 `-vvv`로 실행한 출력에 시험값이 없다(사용자가 자기 화면에서 값으로 직접 검색한다).
4. `git ls-files ansible/ | grep -i vault` 결과가 없다.
5. `gitleaks dir ansible/` 가 발견 0건(확인 필요: 명령 형식은 설치된 gitleaks 버전에서 확인).
6. 레포 루트에서 `ansible-playbook playbooks/site.yml --syntax-check` 가 여전히 통과한다(옛 구조 무영향).
7. Infisical 계정에 2단계 인증이 켜져 있음을 사용자가 확인하고 PR 본문에 "확인함"으로 적는다(화면 캡처 없이).

Red 확인: 구현 전에는 1·2가 "파일 없음"으로 실패한다.

## 전환과 되돌리기

옛 구조는 영향받지 않는다.
되돌리기는 PR revert와 Infisical의 시험용 비밀값 삭제.

**주의:** 구현 중 비밀값·토큰을 화면·로그·PR에 출력하지 않는다. 사용자에게 값을 묻지 않는다
(로그인과 값 입력은 사용자가 직접 한다).

## 참고

`ansible/AGENTS.md` · [ADR 0012](../adr/0012-secrets-infisical.md)
