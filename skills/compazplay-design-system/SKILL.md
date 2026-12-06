---
name: compazplay-design-system
description: >-
  Use this skill when building or updating UI components, pages, CSS variables,
  or brand visuals for compazplay so all screens maintain the antique brass
  compass & warm parchment visual identity without Tailwind v4 cache issues.
---

# compazplay 디자인 시스템 (Antique Brass Compass)

## 1. 브랜드 아이덴티티 & 핵심 메타포

- **브랜드명**: `compazplay`
- **핵심 메타포**: **“탐험가의 지도실 (Cartographer’s Study) — 빈티지 황동 나침반으로 나의 학습 항로를 탐색하는 공간”**
- **핵심 에셋**: `public/images/compaz-compass.jpg` (빈티지 황동 나침반 + 고지도 양피지)
- **전용 심볼**: `src/components/compass-logo.tsx` (`CompassLogo` — 원형 나침반 엠블럼 `compaz-traveler-emblem.jpg` / 하위 앱 `compaz-icon.png`)
- **메인 복귀 아이콘 통일 규칙**: 모든 앱(포털·Ping9·리눅스·SW·데이터)과 심화 하위 페이지 상단 좌측에 동일한 `compazplay` 엠블럼 아이콘을 두고 클릭 시 `https://www.compazplay.com`(포털 내부에서는 `/` + 기본 세계 지도 뷰 초기화)으로 복귀시킵니다.
- **전략 시뮬레이션(SLG) 대화형 교육 화면**: `sw.compazplay.com`(청사진 군도), `data.compazplay.com`(메트리카 평원)처럼 게임형 영지 지도 + 멘토 대화/의사결정 UI를 구축할 때는 전용 스킬 **`compazplay-strategy-slg-ui`**를 함께 적용합니다.
- **무드 & 세계관**: **중세와 현대가 혼합된 세계관 (Medieval × Modern Blend)** — 중세·대항해 아날로그 감성(고지도, 석조 성채, 황동 나침반, 양피지 서재)과 현대 실무(SW 공학·데이터 분석·테일러드 전문가 복식)의 조화. **미래·SF·사이버펑크 스타일은 사용하지 않습니다.**
- **상세 컨셉 헌장 & AI 프롬프트 키트**: [references/brand-concept-charter.md](references/brand-concept-charter.md)

## 2. 컨셉 일관성 3대 원칙 (필수 준수)

1. **60 · 30 · 10 컬러 비율**: 배경 60%(`--bg`, `--surface`), 텍스트·1px 경계선 30%(`--fg`, `--border`), 포인트 10%(`--primary` 황동 CTA, `--patina` 완료·연동 상태).
2. **하위 교육 사이트 80 / 20 공식**: `compazplay.com`과 모든 하위 사이트(`ping9.compazplay.com` 등)는 **공통 80%(양피지·황동 토큰, 폰트, 카드/버튼 규격, 상단 포털 네비게이션)**를 공유하고, 과정별 개성은 **20%(히어로 일러스트·도표·뱃지)**에서만 변주합니다.
3. **금지 패턴 (Anti-Patterns)**:
   - 미래지향적 SF·사이버펑크·홀로그램 UI·네온 블루/퍼플 그라데이션, 순백(`#FFFFFF`) 차가운 SaaS 배경, 글래스모피즘, 3D 카툰 일러스트 금지
   - 임의 Tailwind 팔레트(`bg-blue-600`, `text-slate-900` 등) 하드코딩 금지 → 반드시 `var(--*)` 토큰 사용
   - 이모지 남발 금지 → `lucide-react` 아이콘 단일 세트 사용
   - UX 라이팅은 정중한 `~합니다 / ~해 보세요` 톤과 브랜드 어휘(`학습 항로`, `단계`, `실습 통과`)로 통일

## 3. 컬러 토큰 (`src/app/globals.css`)

| CSS 변수 | 라이트 모드 (양피지) | 다크 모드 (지도실) | 용도 |
| :--- | :--- | :--- | :--- |
| `--bg` | `#f5efe3` | `#15100c` | 페이지 배경 + 미세 방사형 그라디언트 |
| `--surface` | `#fbf8f1` | `#1e1712` | 카드·헤더 표면 |
| `--surface-subtle` | `#ede4d3` | `#282019` | 보조 배지·테이블 헤더 |
| `--border` / `--border-strong` | `#d9cbb3` / `#c2ae8c` | `#3a2e23` / `#534231` | 카드·입력창 경계선 |
| `--fg` / `--fg-muted` | `#231911` / `#695744` | `#f4ebdc` / `#b09d85` | 본문 및 보조 텍스트 |
| `--primary` / `--primary-hover` | `#9a6b2f` / `#7f5623` | `#d19f54` / `#e0b26d` | 앤티크 황동 골드 (주요 CTA·활성 필터) |
| `--patina` / `--success` | `#2d6a5e` | `#57a998` | 청동 파티나 그린 (SSO 연동·운영 중 상태) |

## 4. 타이포그래피 & 레이아웃 패턴

- **제목(`.font-display`)**: `"Iowan Old Style", "Gowun Batang", "AppleMyungjo", Georgia, serif`
- **본문**: `Pretendard` 기반 한글 산세리프 + 숫자 통계는 `tabular-nums`
- **코드/경로/좌표**: 모노스페이스 (`font-mono`), 지도 격자 배경 `.cartographic-grid` 활용
- **이미지 대비 규칙**: `compaz-compass.jpg` 위에 텍스트를 얹을 때는 반드시 다크 에스프레소 그라디언트 스크림(`from-[#17100a]/85 ... to-[#140e09]/92`)을 적용해 명도 대비를 확보합니다.

## 5. Tailwind CSS v4 빌드 주의사항 (필수)

- `src/app/globals.css` 최상단의 `@source "../";` 지시어를 제거하지 마세요.
- Google Drive(`CloudStorage`) 볼륨에서 CSS 변수나 새 Tailwind 유틸리티를 대폭 수정한 뒤 `.next` 캐시가 구 스타일을 재사용할 수 있습니다.
- 스타일 변경이 브라우저에 반영되지 않으면 반드시 클린 빌드를 수행합니다:
  ```bash
  rm -rf .next && npm run build
  ```
