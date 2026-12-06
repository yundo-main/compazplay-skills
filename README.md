# compazplay-skills

`compazplay.com` 통합 교육 포털 및 하위 교육 사이트(`ping9.compazplay.com` 등) 개발·운영을 위한 AI 에이전트 스킬 모음입니다.

## 포함된 스킬

| 스킬명 | 경로 | 설명 |
| :--- | :--- | :--- |
| `compazplay-architecture` | `skills/compazplay-architecture/SKILL.md` | 전체 포털 아키텍처, 라우트 맵, 신규 교육 사이트 추가/연결 규약 |
| `compazplay-sso-auth` | `skills/compazplay-sso-auth/SKILL.md` | `*.compazplay.com` 양방향 SSO 쿠키, Google/GitHub OAuth, Vite 하위 앱 SSO 어댑터 (`references/vite-sso-adapter.md`) |
| `compazplay-supabase-db` | `skills/compazplay-supabase-db/SKILL.md` | 공유 Supabase(`sqyamqlvrhignebhtazb`) 비파괴 확장(Additive-only) 원칙 및 기존 `is_admin()`·`classes` 재사용 |
| `compazplay-design-system` | `skills/compazplay-design-system/SKILL.md` | 빈티지 황동 나침반(`compaz`) 컬러 토큰, 공통 복귀 엠블럼 아이콘, 타이포그래피, Tailwind v4 캐시 관리 |
| `compazplay-strategy-slg-ui` | `skills/compazplay-strategy-slg-ui/SKILL.md` | 전략 시뮬레이션(SLG) 게임형 대화 교육 UI 규약 — 영지 지도, 투명 누끼 멘토 4인, 4대 지표 의사결정 엔진, 심화 가이드 연동 (`sw` · `data` 표준) |
| `compazplay-deploy-ops` | `skills/compazplay-deploy-ops/SKILL.md` | GitHub(`SHA-1`/작성자), Vercel 배포·환경변수 체크리스트, Notion 문서 업로드 루틴 |

## 적용 방법

다른 교육 사이트 프로젝트(예: `ping9-edu`)에 적용하려면 저장소의 `skills/` 폴더 내용을 대상 프로젝트의 `.agents/skills/`(또는 글로벌 `~/.gemini/config/skills/`)에 복사하거나 `npx skills add yundo-main/compazplay-skills`로 설치하세요.
