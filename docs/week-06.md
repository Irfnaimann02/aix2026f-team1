# 6주차 활동지 / Week 6 Worksheet

**저장소와 첫 PR / Repository and first pull request**

- 수업일 / Class date: 2026-10-07 (6주차)
- 참여자 / Present: 아디브, 아이만, 아킬, 아마르
- 최종 반영 / Feeds into: 제출물 ① 저장소 / Submission ①

---

## 초기 파일 / Initial files

- [x] README (`README.md`, root)
- [ ] LICENSE (root에는 없음, `mobile/LICENSE`만 있음 / only `mobile/LICENSE`, not at the root)
- [x] .gitignore (`.env` is ignored; `mobile/.env.example` shows the needed keys)

## 팀원 초대 수락 / Invitations accepted

- [x] 전원 All: every member has merged PRs in `Irfnaimann02/mukji`

## 브랜치 이름 규칙 / Branch naming rule

`<이슈 번호>-<짧은 설명>`, e.g. `1-map-screen`, `4-food-profile-filter`, `140-demo-polish`.
(`feature/T<번호>-…` 형식도 이야기했지만 실제로는 이 형식을 썼다 / We also discussed `feature/T<n>-…`, but used this one in practice.)

## 커밋 메시지 규칙 / Commit message rule

`#<이슈 번호> 무엇을 했는지` (e.g. `#54 Owner portal …`, `#140 Pre-demo fixes …`). PR 제목도 같은 형식.

## 각자 PR 번호 / 리뷰어 / Each member's PR / reviewer

| 팀원 | 첫 PR | 리뷰·병합 | 병합된 PR 수 (12/1) |
|---|---|---|---|
| 아디브 | #22 `setup-expo-project` (10/28) | 아마르가 병합 | 47 |
| 아이만 | #23 `1-map-screen` (10/31) | 아디브 리뷰·병합 | 14 |
| 아마르 | #25 `4-food-profile-filter` (10/31) | 아디브 리뷰·병합 | 12 |
| 아킬 | #26 `issue-2-tabs` (10/31) | 본인 병합 (리뷰 없음) | 25 |

## 브랜치 보호 설정 / Branch protection

- [ ] 설정 완료 Done: **설정하지 않았다.** `main` 보호 규칙은 꺼져 있고, "PR + 팀원 리뷰 후 병합"은 팀 약속으로만 지켰다. 첫 PR 중 하나(#26)는 리뷰 없이 병합되었다.

## 성찰 / Reflection: 리뷰가 형식적이지 않으려면

PR 설명에 "무엇을 확인했는지"(tsc, 테스트 수, 화면 확인)를 쓰고, 리뷰어는 실제로 앱을 실행해 본다. 마지막 주에는 리뷰에서 실제 버그(검색의 "맞지 않음" 표시, 채식 사용자에게 보이던 통닭 메뉴)를 찾았다. 다만 브랜치 보호를 켜지 않아서, 리뷰 없이 병합되는 경우를 막지 못했다.
