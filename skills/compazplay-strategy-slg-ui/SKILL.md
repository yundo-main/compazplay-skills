---
name: compazplay-strategy-slg-ui
description: >-
  Use this skill when building or updating a compazplay subdomain academy in the
  interactive Strategy SLG (삼국지 전략판풍 대화형) game-screen style — such as
  sw.compazplay.com (청사진 군도), data.compazplay.com (메트리카 평원), or future
  domain academies (ml, sql, python, git, agent). Covers the 6-zone 100dvh HUD
  layout, painterly tactical map & transparent mentor portrait cutouts, 4-metric
  decision engine, deep guide integration, and Vercel static deployment rules.
---

# compazplay 전략 시뮬레이션(SLG) 대화형 교육 UI 규약

`compazplay`의 이론·실무 중심 하위 교육 사이트(`sw.compazplay.com`, `data.compazplay.com` 등)를 **전략 시뮬레이션(SLG) 게임 화면 + 대화형 의사결정 학습** 방식으로 일관되게 구축하기 위한 표준 스킬입니다.

- **기준 구현체 (`yundo-main/compazplay` 모노레포)**:
  - `apps/sw/` — **청사진 군도** (`https://sw.compazplay.com`)
  - `apps/data/` — **메트리카 평원** (`https://data.compazplay.com`)

---

## 1. 6대 화면 존(Zone) 레이아웃 규격 (`100dvh` 풀뷰포트)

1. **배경 전술 영지 지도 (`.map-viewport`)**
   - 16:9 페인터리 아이소메트릭 지형 일러스트(`assets/*-tactical-map.jpg`) + 미세 전략 타일 그리드 + 가장자리 비네트
   - 6개 거점 노드(`.territory-node`)를 실제 지형 랜드마크 좌표(`x%`, `y%`)에 배치하고 마름모 타일 오라(`대기`/`진행`/`점령`)와 담당 멘토 원형 초상화 표시
   - 거점 연결 항로선(`.map-routes`)은 `viewBox="0 0 100 100"`에 **반드시 `vector-effect: non-scaling-stroke`** 적용
2. **상단 지휘관 · 4대 지표 HUD 바 (`.hud-top`)**
   - 좌측: 공통 `compaz-icon.png` 원형 엠블럼 클릭 복귀 링크(`https://www.compazplay.com`) + 지휘관 칭호/레벨 + 명성(XP) + 점령 영지(`N/6`)
   - 중앙: 도메인별 핵심 4대 지표 바(`0~100`, 증감 플로팅 배지 애니메이션)
     - SW 공학 예시: `명세 · 일정 · 예산 · 품질`
     - 데이터 분석 예시: `정합성 · 검정력 · 예측력 · 전달력`
   - 우측: `지도 크게 보기` / `브리핑 열기` 토글 버튼
3. **우측 전술 패널 (`.tactical-panel`)**
   - 2개 탭 구성: **`거점 (6)`** (좌표·점령 상태 목록, 클릭 시 즉시 이동) / **`이웃 해역`** (`compazplay` 메인, 다른 하위 사이트, 심화 강의 바로가기)
4. **좌하단 투명 누끼 멘토 캐릭터 + 다크 대화/의사결정 창 (`.dialogue-layer`)**
   - 사각 프레임 없이 대화창 위로 자연스럽게 겹쳐 서는 상반신 투명 PNG(`.mentor-portrait`) + 하단 소프트 페이드 마스크(`mask-image: linear-gradient(to bottom, #000 82%, transparent 100%)`)
   - 다크 에스프레소 반투명 대화창(`rgba(16, 12, 9, 0.92)` + `backdrop-filter: blur(10px)` + 황동 헤어라인 테두리)
   - 화자 명패, 현재 거점·단계 표시, **`심화 도감 ↗`** 바로가기, `<hl>` 파티나 그린 키워드 강조, 2~3개 실무 의사결정 선택지, 선택 결과 피드백 바(`.outcome-strip`)
5. **하단 전략 액션 독 (`.hud-dock`)**
   - 좌측 원형 황동 버튼: **`임무`** (현재 거점 브리핑 열기)
   - 중앙 바: **`조언자`** (멘토 4인 도감) · **`전법 · 도감`** (기존 심화 가이드 카드 + 해금 전법) · **`설계실/관측실`** (확보 산출물·결정 기록·초기화) · **`안내`** (조작/단축키)
   - 우측 원형 파티나 버튼: **`출정`** (다음 미점령 거점으로 즉시 이동)
6. **거점 점령 토스트 배너 (`.capture-toast`)**
   - 거점 완료 시 확보 산출물 알림 표시 및 `localStorage` 자동 저장

---

## 2. 아트 디렉션 & 캐릭터 제작 원칙

- **세계관 핵심 원칙 (중세 × 현대 혼합 · 미래 스타일 금지)**:
  - `compazplay`의 모든 SLG 교육 화면은 **중세/대항해 아날로그 감성(석조 성채, 항구, 천문대, 고지도, 황동 제도기구, 양피지)과 현대 실무(SW 공학, 데이터 분석, 정장·재킷·안경·노트 등 현대적 전문가 실루엣)가 조화롭게 혼합된 세계관**으로 통일합니다.
  - **절대 금지**: 미래지향적 SF, 사이버펑크, 우주선, 홀로그램 UI, 네온 글로우, 메카/로봇 갑옷, 삼국지 역사 인물·고대 무장 갑옷 그대로 차용 금지.
  - 도메인별로 중세·현대 혼합 복식(예: 황동 단추 코트, 가죽 조끼, 재단된 블레이저, 안경, 나침반·돋보기·차트 두루마리)을 갖춘 오리지널 멘토 캐릭터 4인을 제작합니다.
- **일러스트 생성 규칙**:
  - **전략 지도 (`16:9`)**: 황금빛 햇살 + 앤티크 양피지 대지(`#D3BC91`) + 청동 파티나 수역(`#2B6359`), 중세 석조 성채·항구·천문대·다리 지형 기반, **텍스트·UI·숫자·미래형 구조물 일절 금지**, 좌하단·하단 중앙은 대화창 가독성을 위해 약간 어둡고 차분하게 구성
  - **멘토 포트레이트 (`3:4`, 상반신 3/4 측면, 우측 대화창 응시)**: 중세 길드 소품과 현대적 테일러드 복식이 어우러진 세미 리얼 페인터리 화풍, **100% 단색 순백(`#FFFFFF`) 배경**으로 생성 후 외곽 플러드필(외부 연결 영역만 제거해 내부 아이보리 셔츠/문서 보존) + 1~2px 안티앨리어싱 디프린지로 투명 PNG(`540x720`) 변환
- **컬러 팔레트**: `compazplay-design-system` 토큰을 다크 전략실 톤으로 변주(`--ink-dark: #140f0b`, `--brass: #d4a657`, `--patina: #48a894`, `--parchment: #f5efe3`)

---

## 3. 기존 심화 강의·SSO·포털 연동 규약

1. **기존 심화 HTML 가이드 보존 및 연결**:
   - 메인 `index.html`은 SLG 대화형 진입 화면으로 두고, 기존 심화 문서들은 하위 경로에 보존해 **`전법 · 도감` 모달**과 **대화창 `심화 도감 ↗`**에서 바로 열리도록 연결합니다.
   - 모든 심화 하위 페이지 상단에는 공통 `compaz-icon.png` 복귀 바(`compazplay / ← <대륙명> 지도 / <단계명>`)와 `<script type="module" src="/assets/compazplay-sso.js"></script>`를 삽입합니다.
2. **모노레포 & 포털 통합**:
   - `apps/<domain>/` 생성 (`package.json`에 `node --check` 기반 `build`/`typecheck`/`test` 등록)
   - `packages/registry/src/index.ts`의 `BUILTIN_SSO_SITES`에 사이트 추가
   - `apps/portal/src/lib/explorer-world.ts` 해당 권역에 `directSiteUrl`·`directSiteLabel` 연결
   - `apps/portal/src/lib/__tests__/validators.test.ts` 사이트 목록 테스트 갱신
   - `supabase/migrations/`에 비파괴 멱등 `INSERT ... ON CONFLICT DO UPDATE` 시드 SQL 추가
3. **Vercel 정적 프로젝트 설정**:
   - 연결 리포: `yundo-main/compazplay`, `rootDirectory: "apps/<domain>"`, `framework: null`, `outputDirectory: "."`, `sourceFilesOutsideRootDirectory: true`, `commandForIgnoringBuildStep: "npx turbo-ignore"`

---

## 4. 필수 시각·품질 함정 방지 체크리스트

세부 구현 템플릿 및 검증 항목은 [references/slg-implementation-checklist.md](references/slg-implementation-checklist.md)를 따릅니다.

- **SVG 항로선 왜곡 방지**: `preserveAspectRatio="none"` SVG의 `.route-line`에 `vector-effect: non-scaling-stroke;` 필수 (누락 시 선이 두꺼운 직사각형으로 퍼짐)
- **`[hidden]` 덮어쓰기 방지**: `.outcome-strip[hidden], .dialogue-next-btn[hidden] { display: none !important; }` 명시 (`display: flex`가 HTML `hidden`을 덮어쓰는 버그 방지)
- **거점 마커 겹침 방지**: 우측 전술 패널 영역(`x >= 80%, y <= 44%`)을 피해 거점 좌표 배치
- **다크 스크롤바 적용**: `.tactical-body`, `.slg-modal-body`에 황동 다크 커스텀 스크롤바(`scrollbar-color`, `::-webkit-scrollbar`) 적용
- **키보드 단축키**: `Space`/`Enter`(다음 대사), `1`~`3`(선택지 결정), `Esc`(모달 닫기)
- **배포 전 E2E 확인**: 로컬 서버 + 브라우저(`1440x900`)로 이미지 로드, 대화→선택지→지표 변화→점령→전법 모달→심화 페이지 왕복, 콘솔 오류 0건 검증
