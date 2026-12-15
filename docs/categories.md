# GitHub 스킬 대시보드 — 카테고리 구조

작성일: 2026-12-10
목적: GitHub에서 찾은 웹디자인·UI 스킬을 카테고리별로 조회하고, 서로 조화롭게 조합할 수 있게 정리한 구조안
기준: GitHub에는 다운로드 순위가 없어 스타(★)·포크·최근 업데이트를 기준으로 정리함. 수치 확인일: 2026-12-10

---

## 1. 최상위 카테고리 (대시보드 왼쪽 사이드바)

| # | 카테고리 | 설명 | 대표 스킬 |
|---|---|---|---|
| 1 | 웹디자인 | 웹페이지 전체 설계, 일관된 화면 만들기 | garden-skills, web-design |
| 2 | UI/UX | 화면 요소, 사용성, AI 티 나는 UI 다듬기 | ui-ux-pro-max-skill, unslop |
| 3 | 디자인 시스템·토큰 | 색·폰트·간격·컴포넌트 규칙 | refactoring-ui-skill, ux-ui-agent-skills |
| 4 | 모션·인터랙션 | 전환, 스크롤, 마이크로 인터랙션 | transitions.dev, genjutsu |
| 5 | 접근성·플랫폼 가이드 | HIG, Material, WCAG 기준 검토 | platform-design-skills, apple-design-skill |
| 6 | 프론트엔드·대시보드 | 프론트엔드 품질 향상, 대시보드 전용 UI | Claude-Code-Frontend-Design-Toolkit, dashboard-design-skill |
| 7 | 학습·참고 | 설치용 스킬이 아닌, 배우기용 지도·모음 | web-skills |

> 원칙: 스킬 1개는 주 카테고리 1개에만 넣고, 겹치는 성격은 `관련 카테고리`로 표시한다.

---

## 2. 카테고리별 하위 구조

### 1) 웹디자인
- **1-1 종합 스킬팩**
  - garden-skills — ConardLi/garden-skills, 16,505★ / 포크 1,842
  - 웹디자인·지식 검색·이미지 생성 모음. 하루 다이어리처럼 기능이 많은 앱에 적합.
- **1-2 페이지 설계 (스펙 우선)**
  - web-design — xiaopu-ai/web-design, 841★ / 포크 87
  - 스펙을 먼저 정하고 일관된 웹페이지를 만드는 Claude Code용 스킬.
- **1-3 크리에이티브 웹디자인**
  - genjutsu — AThevon/genjutsu, 976★ / 포크 71
  - GSAP, Motion, Three.js, CSS 기반 모션·디자인 시스템. 모션 카테고리(4)와도 관련됨.

### 2) UI/UX
- **2-1 종합 UI/UX**
  - ui-ux-pro-max-skill — nextlevelbuilder/ui-ux-pro-max-skill, 161,778★ / 포크 16,986
  - 여러 플랫폼에서 전문 UI/UX를 만드는 스킬. Claude Code, Cursor, Codex 등에서 사용 가능.
  - ui-skills — ibelick/ui-skills, 12,017★ / 포크 582
  - 디자인 엔지니어용 스킬 모음. 컴포넌트 단위로 UI를 다룰 때 적합.
- **2-2 AI 티 제거 / 다듬기**
  - unslop — heydamir/unslop, 28,356★ / 포크 1,869
  - AI가 만든 것 같은 UI를 디자인된 화면으로 바꿔주는 스킬.
  - superdesign-skill — superdesigndev/superdesign-skill, 1,131★ / 포크 93
  - Claude Code, Cursor용. AI-slop UI를 출고 가능한 프론트엔드로 다듬는 스킬. (후보)
- **2-3 방향 탐색·비교**
  - oil-ui — oil-oil/oil-ui, 4,509★ / 포크 268
  - 여러 방향을 탐색하고 나란히 비교한 뒤 실제 스크린샷 기준으로 다듬는 UI 스킬. (후보)

### 3) 디자인 시스템·토큰
- **3-1 규칙·토큰 기반**
  - refactoring-ui-skill — edisonmbli/refactoring-ui-skill, 611★ / 포크 40
  - 『Refactoring UI』 기반 151개 규칙, 디자인 토큰 생성, Tailwind 매핑.
- **3-2 시스템·검증 중심**
  - ux-ui-agent-skills — plugin87/ux-ui-agent-skills, 3,301★ / 포크 321
  - DTCG 토큰, WCAG 2.2 AA~AAA, 2,144개 디자인 시스템, 26개 스킬. (후보)

### 4) 모션·인터랙션
- **4-1 전환·모션 라이브러리**
  - transitions.dev — Jakubantalik/transitions.dev, 6,804★ / 포크 333
  - 43개 이상의 UI 전환·모션 라이브러리 + 에이전트 스킬.
- **4-2 크리에이티브 코딩**
  - genjutsu — AThevon/genjutsu, 976★ / 포크 71
  - 주 카테고리는 웹디자인(1-3), 관련 카테고리는 모션(4).

### 5) 접근성·플랫폼 가이드
- **5-1 멀티 플랫폼 가이드**
  - platform-design-skills — ehmo/platform-design-skills, 686★ / 포크 60
  - Apple HIG, Material Design 3, WCAG 2.2 규칙 300개 이상. iOS, Android, 웹 공통.
- **5-2 Apple HIG 검토**
  - apple-design-skill — dickwu/apple-design-skill, 7,453★ / 포크 565
  - Apple HIG 기반 크로스플랫폼 UI/UX 검토. Flutter, Tauri, Electron, React Native 지원.

### 6) 프론트엔드·대시보드
- **6-1 프론트엔드 품질 향상**
  - Claude-Code-Frontend-Design-Toolkit — wilwaldon/Claude-Code-Frontend-Design-Toolkit, 1,445★ / 포크 163
  - Claude Code 출력 프론트엔드를 좋게 만드는 스킬·플러그인·MCP·CLAUDE.md 요령 모음. (후보)
- **6-2 대시보드 전용**
  - dashboard-design-skill — abdiraimov-otabek/dashboard-design-skill, 1,427★ / 포크 100
  - KPI 타일, 차트, 날짜 선택, 순위 목록, 스크린샷 QA까지 담은 대시보드 전용 스킬. (후보)

### 7) 학습·참고 (설치용 아님)
- **7-1 웹 개발 학습 지도**
  - web-skills — andreasbm/web-skills, 7,687★ / 포크 732
  - 웹 개발자로서 배워야 할 기술을 시각적으로 정리한 지도. 에이전트에 설치하는 스킬이 아니라 참고용으로 구분한다.

---

## 3. 참고용 카탈로그 (대시보드 구조 본보기)

- **ui-design-skills-pack** — umutc6230/ui-design-skills-pack
  - 33개 데스크톱 UI 스킬, 라이브 플레이그라운드 있음
  - https://desktop-ui-design-skills.vercel.app
  - 분류 방식이 참고됨: `aesthetic`(미적 스타일) / `layout`(레이아웃) / `hybrid`(혼합)로 태그를 나눠 조합하기 쉽게 함.

---

## 4. 스킬 1개당 저장할 필드 (카드·상세 공통)

- 이름, 저장소 주소, 설명 한 줄
- 스타 수, 포크 수, 최근 업데이트일, 언어
- 주 카테고리, 관련 카테고리
- 에이전트 호환: Claude Code / Cursor / Codex / Gemini CLI 등
- 태그: 예) `web-design`, `ui-design`, `tailwindcss`, `wcag`, `motion`
- 설치 방법, 데모 링크, README 요약
- 즐겨찾기 여부 (로컬 저장)

---

## 5. 조회·정렬·필터 구조

### 정렬
- 스타 순 (인기)
- 포크 순
- 최근 업데이트 순
- 추천 순 (아래 6번 조합 규칙 기준)

### 필터
- 카테고리 (위 1~7번)
- 에이전트 호환
- 언어
- 라이선스 유무 (확인된 경우만 표시)

### 검색
- 이름, 설명, 태그, 저장소명으로 검색

---

## 6. 조화(조합) 규칙 — 카테고리끼리 어떻게 묶을지

| 조합 | 예시 | 비고 |
|---|---|---|
| 기본 세트 | 웹디자인(1) + UI/UX(2) + 접근성(5) | 학교·플래너 앱에 가장 무난함. 추천 조합: garden-skills + ui-ux-pro-max-skill + platform-design-skills |
| 다듬기 세트 | UI/UX(2-2) + 디자인 시스템(3) | AI 티 제거 후 토큰으로 일관성 유지. 추천: unslop + refactoring-ui-skill |
| 고급 세트 | 웹디자인(1) + 모션(4) + 대시보드(6-2) | 화려한 화면·대시보드용. 추천: genjutsu + transitions.dev + dashboard-design-skill |
| 주의할 조합 | 디자인 시스템(3)이 2개 이상 겹칠 때 | 둘 다 토큰·규칙을 정의하면 충돌 가능. 1개만 주 스킬로 정하고 나머지는 참고용으로 둘 것 |
| 빠지기 쉬운 것 | 접근성(5)이 없는 조합 | 학생·교사 누구나 쓰는 앱은 WCAG 검토를 꼭 한 번 넣을 것 |

---

## 7. 대시보드 화면 구조 (카테고리 구조와 연결)

- **왼쪽 사이드바:** 최상위 카테고리 1~7번 + 각 카테고리별 스킬 수
- **위쪽 상단바:** 검색창, 정렬(스타/포크/최근/추천), 에이전트 필터
- **가운데 카드 그리드:** 카테고리 선택 시 해당 스킬만 표시
- **오른쪽 상세 패널:** 카드 클릭 시 설명, 호환, 설치 방법, 데모 링크 표시
- **아래쪽 내 스택 트레이:** 고른 스킬 2~3개를 담아 조합 규칙(6번)으로 충돌·빠진 부분 안내

---

## 8. 출처

- GitHub 검색 기준일: 2026-12-10, 스타·포크 수는 해당 시점 확인값
- 웹디자인 5개: garden-skills, web-skills, genjutsu, web-design, platform-design-skills
- UI 5개: ui-ux-pro-max-skill, unslop, ui-skills, apple-design-skill, transitions.dev
- 후보로 추가 확인한 스킬: refactoring-ui-skill, superdesign-skill, oil-ui, ux-ui-agent-skills, Claude-Code-Frontend-Design-Toolkit, dashboard-design-skill, ui-design-skills-pack

---

## 9. UI안 — 칸반형 대시보드 (2026-12-15 추가)

참고한 방식: 영업 CRM 대시보드 데모의 구조(단계별 칸반 보드 + 숫자 지표 개요 + 달력 일정)를 스킬 대시보드에 맞게 바꾼 안이다. 아직 프로토타입 구현은 하지 않고, UI안만 기록한다.

### 화면 3개로 구성

1. **보드 화면 (기본)**
   - 칸반 열 두 가지 모드를 전환할 수 있게 한다.
     - 카테고리 모드: 열 = 최상위 카테고리 1~7번, 카드 = 스킬
     - 단계 모드: 열 = 후보 → 검토 중 → 적용 예정 → 적용 완료, 카드 = 스킬
   - 카드에는 이름, 한 줄 설명, 스타 수, 추천 배지(강력 추천/추천/관심/참고), 에이전트 호환 표시
   - 카드를 끌어서 단계 이동(단계 모드), 클릭하면 오른쪽 상세 패널 열림
   - 열 머리글에 개수와 강력 추천 수 표시

2. **개요 화면**
   - 큰 숫자 지표: 전체 스킬 수, 강력 추천 수, 적용 완료 수, 즐겨찾기 수
   - 카테고리별 분포 막대/도넛 차트, 최근 업데이트된 스킬 목록
   - 조합 규칙(6번) 기준으로 빠진 카테고리(특히 접근성 5번) 경고 표시

3. **내 스택 화면 (달력 일정 대신)**
   - 고른 스킬 2~3개를 한곳에 모아 조합 충돌·빠진 부분 안내
   - 설치 명령어 한 번에 복사, 조합 이름 저장(로컬 저장)

### 디자인 방향

- 다크 모드 + 청록 포인트를 기본으로 하되, 라이트/다크 전환을 반드시 넣는다. 학교 PC·밝은 교실에서는 라이트가 가독성이 좋다.
- 카드 중심, 정보 밀도는 낮게. 숫자 지표는 크게, 보조 정보는 작게.
- 모션은 모션 명령어 치트시트 기준: 화면 전환 Ease Out + Fade In, 카드 등장 Stagger, 단계 이동 시 카드가 부드럽게 자리 잡는 Spring(과하지 않게), 숫자 지표 Count Up. reduced-motion에서는 애니메이션을 끈다.

### 반응형·접근성 주의

- 칸반 열이 많아지면 가로 스크롤이 생긴다. 모바일에서는 열을 접어 목록형(카테고리 아코디언)으로 바꾼다.
- 드래그만으로 단계를 옮기게 하지 말고, 카드 메뉴에서도 단계 변경이 가능하게 한다(키보드·터치 대응).
- 추천 배지는 색만으로 구분하지 말고 글자(강력 추천 등)를 함께 표시한다.

### 다음 결정 사항

- 보드 기본 모드를 카테고리 모드로 할지, 단계 모드로 할지
- 프로토타입을 만들 때 실제 스킬 데이터는 이 파일의 목록부터 넣을지, GitHub에서 새로 가져올지
