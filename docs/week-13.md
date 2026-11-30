# 13주차 활동지 / Week 13 Worksheet

**배포와 문서화 / Deployment and documentation**

- 수업일 / Class date: 2026-11-25 (13주차)
- 참여자 / Present: 아디브, 아이만, 아킬, 아마르
- 결과보고서 / Report chapter: 7장 검증과 실행 환경
- 최종 반영 / Feeds into: 제출물 ② ③ / Submissions ② ③

---

## 실행 방식 / How it runs

**둘 다 / Both.** 휴대폰은 Expo Go로 로컬 실행(개발·시연), 웹은 Vercel에 배포했다. 웹 배포를 고른 이유: 교수님과 다른 팀이 앱을 설치하지 않고 QR이나 링크만으로 바로 써 볼 수 있어야 하기 때문. `main`에 병합하면 자동으로 다시 배포된다.

## 공개 URL (선택·가점) / Public URL (optional, bonus)

https://mukji-mobile.vercel.app

## 비밀 정보 처리 / Secret handling

- [x] 환경변수 분리 Env vars: `EXPO_PUBLIC_SUPABASE_URL`, `EXPO_PUBLIC_SUPABASE_KEY` (공개용 anon 키)는 `.env`와 Vercel 환경변수에, AI·카카오 키는 Supabase Edge Function secrets에만 둔다(앱에 들어가지 않음).
- [x] .gitignore: `.env` 무시, `mobile/.env.example`만 커밋
- [x] 커밋 이력에 키 없음 No key in history: `git log --all -- mobile/.env .env` 결과 없음 (2026-12-01 확인)

## 타 팀원 PC에서 README만으로 실행 / Ran elsewhere using README only

- [ ] 성공 Success: **기록을 남기지 못했다.** 대신 웹 배포로 누구나 같은 버전을 설치 없이 실행할 수 있게 했다. README에는 설치·실행·흔한 문제 해결(Common problems) 절이 있다.

## README 완성도 / README completeness (`Irfnaimann02/mukji` README.md)

- [x] 문제정의 Problem ("The problem")
- [x] 사용자 Users ("Who it is for")
- [x] 실행방법 How to run ("How to run", "Setting up your own Supabase")
- [x] 아키텍처 Architecture ("Architecture")
- [x] 팀원 Team ("Team")
```
