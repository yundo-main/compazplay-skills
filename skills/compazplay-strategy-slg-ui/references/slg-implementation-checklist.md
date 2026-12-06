# compazplay Strategy SLG 구현 체크리스트 & 모듈 템플릿

## 1. 표준 디렉터리 구조 (`apps/<domain>/`)

```text
apps/<domain>/
├── package.json                  # node --check 검증 스크립트 (build/typecheck/test)
├── index.html                    # 6-Zone SLG 풀뷰포트 진입 화면
├── assets/
│   ├── compaz-icon.png           # 공통 compazplay 엠블럼 아이콘
│   ├── compazplay-sso.js         # .compazplay.com 공용 Google SSO 어댑터
│   ├── <domain>-tactical-map.jpg # 16:9 페인터리 영지 지도 (텍스트·UI 없음)
│   ├── mentor-<1..4>.png         # 540x720 투명 누끼 멘토 포트레이트 4종
│   ├── <domain>-campaign-data.js # MENTORS, TACTICS_CODEX, DEEP_GUIDES, TERRITORIES, getRankInfo
│   ├── <domain>-strategy.css     # SLG 6-Zone 스타일시트 (다크 황동·파티나 팔레트)
│   └── <domain>-strategy.js      # 상태 관리(localStorage), 지도/HUD/대화/모달 엔진
└── <deep-guide-dirs>/            # 기존 심화 강의 HTML (상단 compazplay 복귀 바 + SSO 스크립트 포함)
```

## 2. 캠페인 데이터 스키마 (`<domain>-campaign-data.js`)

- `MENTORS`: `{ id, name, title, realm, specialty, portrait, accent, quote, bio }`
- `DEEP_GUIDES`: `{ id, num, title, subtitle, desc, href, badge }`
- `TACTICS_CODEX`: `{ id, code, name, category, territoryId, summary, guideUrl, guideLabel }`
- `TERRITORIES` (권장 6개 거점):
  - `{ id, order, name, shortName, subtitle, coords, x, y, mentorId, deliverable, tacticIds, guideUrl, steps }`
  - `steps`:
    - `{ type: "dialogue", mentorId, text }` (`<hl>키워드</hl>` 지원)
    - `{ type: "decision", mentorId, prompt, choices: [{ label, tag, quality: "best"|"partial"|"risky", delta, xp, responseMentorId, response }] }`

## 3. 필수 CSS 안전장치

```css
.route-line {
  fill: none;
  stroke: rgba(240, 201, 122, 0.48);
  stroke-width: 2.2;
  stroke-dasharray: 6 6;
  vector-effect: non-scaling-stroke;
}

.outcome-strip[hidden],
.dialogue-next-btn[hidden] {
  display: none !important;
}

.mentor-portrait {
  object-fit: contain;
  object-position: center bottom;
  -webkit-mask-image: linear-gradient(to bottom, #000 82%, transparent 100%);
  mask-image: linear-gradient(to bottom, #000 82%, transparent 100%);
}
```

## 4. 신규 도메인 배포 체크리스트

1. `apps/<domain>/` 생성 및 `pnpm install && pnpm typecheck && pnpm test && pnpm build` 통과
2. 로컬 프리뷰 서버(`python3 -m http.server`) + `1440x900` 브라우저에서 6개 거점 배치·대화·선택지·모달·심화 링크 왕복 검증
3. Vercel 팀(`yundo3`)에 `compazplay-<domain>` 프로젝트 생성 (`rootDirectory: "apps/<domain>"`, `framework: null`, `outputDirectory: "."`, `sourceFilesOutsideRootDirectory: true`, `commandForIgnoringBuildStep: "npx turbo-ignore"`)
4. 커스텀 도메인 `<domain>.compazplay.com` 연결 및 가비아 DNS `CNAME <domain>` 추가
5. `supabase/migrations/` 비파괴 시드 SQL 추가
