# MSKTOOL SPEC — 구조 · 임상 규칙 · 데이터 명세

> **기준 커밋** `8f42627` (main, v35, 2026-11-30 기준 최신) · **문서 작성** 2026-12-02
> 이 문서의 모든 수치·동작·필드명은 저장소의 `index.html` 코드를 직접 읽어 확인한 것입니다.
> 코드와 이 문서가 다르면 **코드가 우선**입니다. 커밋이 올라가면 수치(검사 수·규범 수 등)는 달라질 수 있으니, 인용 전에 코드에서 다시 확인하세요.

---

## 0. 한눈에 보기

| 항목 | 값 |
|---|---|
| 배포 주소 | <https://dltjdwo9609.github.io/MSKTOOL/> (대소문자 구분, 소문자 `/msktool/`은 404) |
| 저장소 | `dltjdwo9609/MSKTOOL` (main 브랜치 루트 = GitHub Pages 배포본) |
| 실행 형태 | 서버·로그인·결제 없는 **단일 HTML 웹앱(PWA)**. `index.html` 하나에 HTML/CSS/JS/규범 데이터/Apps Script 원문이 모두 들어 있음 |
| `index.html` 크기 | 705,462 bytes (8f42627 기준) |
| 검사 | **91종** — 연령대 규범 비교 **24종** + 참고용 **67종** |
| 규범표 | **26개** (`window.NORMS`, data.json). 그 안의 조합(variants) 30개 |
| 화면 | 4단계(정보 → 부위·가설 → 검사 → 결과). <960px 1단계씩, ≥960px 2단 |
| 저장 | 이 기기 `localStorage`가 원본, Google Sheets는 선택 사본 |
| 회원용 출력 | 1080px 폭 PNG 레포트 + 화면용 고객 설명문 |
| 외부 라이브러리 | 없음(프레임워크·CDN·웹폰트·분석 스크립트 없음) |

---

## 1. 프로젝트 개요

### 1.1 무엇을 하는 앱인가

MSKTOOL은 물리치료사·트레이너가 **1:1 세션에서 회원을 평가하고 그 결과를 회원에게 설명·전달하는** 근골격계 평가 도구입니다.

1. 회원의 성별·만 나이·키·체중을 넣고
2. 아픈 부위(바디차트)·불편한 동작·임상 문진·가설을 정리하면
3. 그 조건에 맞는 검사를 추천하고
4. 측정값을 **같은 성별·연령대의 규범**과 비교해 위치(백분위·5단계·중앙값·좌우 균형·지난 평가 대비 변화)를 보여 주며
5. 회원에게 그대로 보여 줄 수 있는 **설명문**과 **PNG 레포트**를 만듭니다.

### 1.2 누구를 위한 것인가

- **주 사용자**: 물리치료사, 트레이너 (1:1 세션을 운영하는 사람)
- **의도된 수준**: 저년차부터 고년차까지. 특히 "병원이나 센터에서 EBP(근거중심실무)를 하고 싶지만 훈련이 부족해 무엇부터 볼지 모르는 사람"이 같은 순서·같은 기준으로 상담·평가할 수 있게 하는 것이 목표입니다.
- **회원(고객)**: 결과를 쉬운 말로 이해하고, 자기 위치와 다음 관리 방향을 납득하는 것.

### 1.3 산출물

| 산출물 | 내용 | 어디서 |
|---|---|---|
| 3단계 검사 카드 | 검사 목적·프로토콜·팁·측정 입력·자동 계산·글자 소견 | 화면 |
| 4단계 결과 | 규범 비교 카드(백분위·5단계·중앙값·LSI·변화), 영역 요약, 가설 검증, 동작 조절 반응 | 화면 |
| 고객 설명문 | 검사별 한 줄 결과 + 검사 의의(쉬운 말) + 관리 방향 | 화면 4단계 아래 |
| 회원용 레포트 | 1080px PNG. 요약 → 영역 요약 → 오늘의 몸 상태 → 검사 카드 → 담당자 한마디 → 홈트 포인트 → 안내 | `이미지로 저장 (PNG)` |
| 회원 기록 | 회원·날짜별 측정값·문진·한마디. 재평가 시 이전 값 자동 채움 | 기기 + (선택) 구글 시트 |

### 1.4 하지 않는 것 (비목표)

- **진단하지 않습니다.** 모든 화면·레포트에 "참고 자료이고 진단을 대신하지 않는다"는 안내가 붙습니다.
- 서버가 없습니다. 계정·로그인·결제·구독이 없습니다.
- 의료기기 인증을 받은 제품이 아닙니다.
- 앱 안에서 논문을 검색하거나 AI가 소견을 생성하지 않습니다. 문구는 전부 코드에 정적으로 들어 있습니다.

### 1.5 설계 원칙 (제작자가 정한 것 — 개선안이 지켜야 함)

1. **측정 도구 UI를 만들지 않는다.** 스톱워치·카운터는 넣지 않습니다. "트레이너가 핸드폰으로 하면 되는 것"이기 때문입니다.
2. **'쉬움 모드' 같은 지름길을 만들지 않는다.** 기본 평가 흐름을 건너뛰게 하는 모드는 "기본을 회피하는 방향"이라 거절된 이력이 있습니다.
3. **근거 없는 친화 문구를 넣지 않는다.** 회원용 문장은 쉽게 쓰되, 임상적 근거·수치와 어긋나게 낙관적으로 쓰지 않습니다.
4. **용어는 '동일 연령대'·'연령대 기준'.** '또래'는 쓰지 않습니다.
5. **가설은 진단이 아니라 가설.** 회원에게는 "지금의 가설"과 "확인해 볼 단서"로 말합니다(특히 허리 0·1·2단계).
6. **통증이 줄었다 ≠ 힘줄이 적응했다.** 건병증은 증상 수정 뒤 반드시 점진 부하로 넘어갑니다.

---

## 2. 저장소 · 배포 구조

### 2.1 저장소 파일

```
MSKTOOL/
├─ index.html               # 앱 전체(생성물). HTML + CSS + JS + 규범 JSON + Apps Script 원문
├─ manifest.webmanifest     # PWA 매니페스트
├─ sw.js                    # 서비스 워커(오프라인 캐시)
├─ icon-192.png
├─ icon-512.png
├─ apple-touch-icon.png
├─ .nojekyll                # GitHub Pages Jekyll 처리 비활성
├─ README.md                # 사용자용 소개
└─ SPEC.md                  # 이 문서
```

저장소에는 **빌드 스크립트가 없습니다.** `index.html`이 유일한 실행 코드입니다.

### 2.2 `index.html`의 구성 (위에서 아래로)

| 순서 | 블록 | 내용 |
|---|---|---|
| 1 | `<head>` 공개 메타 | title, description, author, OG/Twitter 카드, theme-color(light/dark), PWA 아이콘·매니페스트 링크 |
| 2 | `<script>` 인라인 1개 | `?steps=off`(또는 `all`)일 때 `<html data-steps="off">`로 모바일 단계 나눔을 끄는 점검용 스위치 |
| 3 | `<style>` | 전체 CSS(약 1,130줄). 디자인 토큰은 `:root` 변수 |
| 4 | `<body>` 마크업 | 헤더, 모바일 단계 탭, 4개 섹션, 푸터, FAB, 사용 통계 모달 |
| 5 | `<script id="s-norms">` | `window.NORMS={...}` — 규범 데이터 전체가 **한 줄 JSON**으로 들어 있음 |
| 6 | `<script id="s-meta">` | 검사 정의(`TESTS` 91종), 동작 범주(`MOVE_INFO`), 부위별 임상 패널(`PART_CLIN`), 출처(`SOURCES` 등), 고객용 문구(`CLIENT_WHY`), 한계 문구(`LIMITS`) |
| 7 | `<script id="s-gsheet" type="text/plain">` | Google Apps Script **원문 텍스트**(실행되지 않음). 앱의 시트 연결 안내에서 1클릭 복사용 |
| 8 | `<script id="s-app">` | 앱 로직 전체. `(function(G){ 'use strict'; ... })(window)` 형태의 IIFE 하나 |
| 9 | `<script id="s-pwa">` | http(s)일 때만 `./sw.js` 등록(file:// 단일 파일에서는 조용히 건너뜀) |

### 2.3 빌드 파이프라인 — **가장 중요한 제약**

`index.html`은 사람이 직접 고치는 파일이 아니라 **생성물**입니다. 제작자는 별도 작업 공간(저장소 밖)에서 아래 소스를 고쳐 `build.py`로 합칩니다.

| 소스 | 크기(참고) | 내용 |
|---|---|---|
| `style.css` | 87KB | CSS |
| `body.html` | 12KB | body 마크업 |
| `meta.js` | 236KB | 검사 정의·문구·출처 |
| `app.js` | 326KB | 계산 엔진 + 렌더러 |
| `data.json` | 83KB | 규범 수치 |
| `google-apps-script.gs` | — | 시트 동기화 백엔드 |
| `build.py` | — | 위 파일을 합쳐 단일 HTML + PWA 폴더 생성 |

**따라서:**

- 저장소의 `index.html`을 직접 고치면 다음 빌드에서 **덮어써집니다.** 개선안은 "`index.html`의 어느 함수/블록을 어떻게 바꾼다" 형태로 구체적으로 적어, 제작자가 소스에 반영할 수 있게 해야 합니다.
- 반대로, 지금 당장 동작을 확인·시험하는 것은 `index.html`을 직접 고쳐도 됩니다(실행에 지장 없음).
- `build.py`는 단일 HTML(`physio-norm-eval.html`)과 PWA 폴더(`work/normeval-web/`)를 함께 만듭니다(둘 다 제작자 작업 공간의 경로이고 저장소에는 없음). 서비스 워커 캐시 버전은 `index.html` + 매니페스트 + 아이콘 내용의 SHA-256 앞 10자리입니다.

### 2.4 PWA · 오프라인

- `manifest.webmanifest`: `name` "MSKTOOL · 근골격계 임상 추론 평가", `short_name` "MSKTOOL", `display: standalone`, `orientation: portrait-primary`, `theme_color #0f766e`, 아이콘 192/512(`any maskable`).
- `sw.js`:
  - **화면(navigate)**: 네트워크 우선 → 실패 시 마지막 `index.html` 캐시. 새 배포가 바로 반영됨.
  - **정적 파일**: 캐시 먼저 보여 주고 뒤에서 갱신(stale-while-revalidate).
  - **외부 출처(script.google.com 등)는 가로채지 않음.**
  - 캐시 이름 `pne-shell-<해시>`, activate에서 이전 `pne-shell-*` 삭제.
- 설치: Android Chrome 메뉴 → 앱 설치, iOS Safari 공유 → 홈 화면에 추가.

### 2.5 외부 연동 (전부 푸터, 회원용 출력에는 나가지 않음)

| 링크 | 값 |
|---|---|
| 블로그 | `https://blog.naver.com/pt-lsj` |
| 인스타그램 | `https://www.instagram.com/delight_s_jae/` |
| 오픈채팅 | `https://open.kakao.com/o/gzNdrMYi` (참여코드 `MSKTOOL`) |
| 개선 의견·오류 제보 | `https://docs.google.com/forms/d/e/1FAIpQLSfi-pw8PiD__ac4vH2FRhzCnU1potP-Tqbdg-jUwznxffuqxw/viewform` |

- **방문 통계**: Google Analytics 4 측정 ID `G-2207VYT7DX`(2026-12-02 추가). `build.py`의 `GA_HEAD`가 표준 gtag.js 스니펫(`gtag/js?id=G-2207VYT7DX` + `gtag('config', …)`)을 `<head>` 맨 위(제목·OG 메타 앞)에 넣고, 단일 HTML과 PWA `index.html`이 같은 스니펫을 씁니다. 회원용 PNG·A4·설명문에는 나가지 않으며, 모으는 것은 페이지 방문·기기·유입 경로 수준입니다(회원 이름·측정값은 보내지 않음).
- 푸터에는 고가 장비 검사 스위치(4종)와 '내 사용 통계' 버튼도 있습니다.

---

## 3. 실행 구조

### 3.1 4단계와 반응형

| 단계 | `data-stp` | 내용 |
|---|---|---|
| 1 | 1 | 평가 목적, 회원 기록, 성별·나이·키·체중·BMI |
| 2 | 2 | 부위(바디차트+칩), 동작 12범주, 임상 문진, 가설, 부위별 임상 패널 |
| 3 | 3 | 검사 목록(맞춤 추천/전체/세트/건병증), 입력 카드 |
| 4 | 4 | 결과 카드·영역 요약·가설 검증·고객 설명문·레포트 |

- **<960px**: 한 번에 한 단계. 상단에 붙는 단계 탭(`#mSteps`)과 좌우 스와이프로 이동, 마지막 단계로 가는 FAB(`#fab`).
- **≥960px**: 네 단계를 2단으로 펼침. 모바일 단계 CSS는 `@media screen and (max-width:959.98px)`, 넓은 화면은 `@media screen and (min-width:960px)`.
- **A4 인쇄**: `@media print` + `@page{size:A4;margin:14mm 12mm}`. 인쇄 머리말(`#printHead`)에 센터·날짜·회원명·성별/나이/체격·임상 요약·한마디·홈트가 들어가고, `.noprint` 요소(치료사용 패널·푸터·버튼)는 빠집니다. 모바일 단계 CSS는 인쇄에 적용되지 않습니다.
- 점검용 스위치: `?steps=off`로 모바일에서도 네 단계를 이어 볼 수 있습니다.

### 3.2 전역 상태 `S`

앱의 모든 화면 상태는 `s-app` 안의 객체 `S` 하나에 모입니다. 주요 필드:

| 그룹 | 필드 | 의미 |
|---|---|---|
| 기본 | `sex`(M/F), `age`, `height`, `weight` | 만 나이, cm, kg |
| 목적 | `goal` | `pain`(통증·재활, 기본) / `perf`(무통증·체력) |
| 선택 | `parts[]`, `moves[]`, `body[]` | 부위 칩 / 동작·조건 / 바디차트 부위 id |
| 보기 | `view`(rec/all), `cat`, `tend`, `loadSel`, `hiEnd`, `routine` | 맞춤 추천/전체, 분류, 건병증, 부하 칩, 고가 장비, 루틴 세트 |
| 측정 | `values{}`, `prev{}`, `variant{}`, `open{}` | 현재 값 / 이전 값 / 검사 변형 / 펼친 카드 |
| 문진 | `pain`, `irrit`, `cont`, `timePat[]`, `trend`, `special[]`, `neuro{}`, `pqrst{}`, `hypo{}`, `plan{}`, `hyStatus{}`, `hv` | 2단계 임상 기록 |
| 증상 수정 | `sym[]` (최대 3행), `symOpen`, `symGuide` | 동작·전략·MWM 방향·전/후 NRS |
| 출력 | `member`, `center`, `memo`, `homet` | 회원 이름·한마디·홈트. 작업 세션(`pne_v1`)에는 저장하지 않고, 회원 기록에 저장할 때만 남김(센터명은 `pne_center`에 유지) |
| 임시 | `recNotice`, `rtNotice`, `hyNote` 등 | 저장하지 않는 안내 문구 |

값 키는 **`검사id:측정키:좌우`** 규칙입니다. 예: `grip:abs:L`, `situp:n:`, `pfgs:kg:R`.

### 3.3 노출 API `window.APP` (콘솔·테스트용)

`app.js`는 IIFE 끝에서 `G.APP = {...}`로 계산 함수와 상태를 노출합니다. 주요 항목:

- 상태·계산: `S`, `recommend`, `evaluateAll`, `evalTest`, `evalMeasure`(간접), `testById`, `visibleTests`, `poolCount`
- 규범: `findNorm`, `normStat`, `bandIndex`, `BANDS5`, `pctRankText`, `testHasNorm`(간접), `usableTest`(간접)
- 추천: `testScore`, `topPickList`, `TOPPICK_MAX`, `loadOf`, `loadRank`, `loadCounts`, `moveMismatch`, `sijPartPicked`
- 검사: `renderTest`, `renderTestsHTML`, `bwmValue`, `bwmText`, `pfgsInfo`, `calcValue`(간접)
- 결과·출력: `renderResultsHTML`, `reportData`, `renderReportCanvas`, `downloadReport`, `clientText`, `resultText`
- 기록: `saveState`, `loadState`, `demo`, `demoState`, `saveClientFromUI`(간접)
- 문진: `clinicState`, `cleanClinic`, `clinicReportData`, `symState`, `PAIN_LABEL`, `IRR_LABEL`, `CONT_LABEL`, `TREND_LABEL`
- 동작: `MOVES`, `MOVE_COND`, `MOVE_CHIPS`, `MOVE_INFO`, `MOVE_LEGACY`, `migMove`

> 참고: `TESTS`, `NORMS`, `PART_CLIN`, `CLIENT_WHY` 등은 `s-meta`/`s-norms`의 전역 렉시컬 바인딩이라 콘솔에서 이름으로 바로 접근됩니다.

### 3.4 이벤트 처리

- 모든 클릭은 문서 하나에 붙은 **위임 리스너**가 처리합니다. 부위·동작·목적·분류·부하 칩은 `data-part`·`data-move`·`data-goal`·`data-cat`·`data-load` 같은 속성으로, 나머지 버튼은 `data-act` 값(`tog`, `hystat`, `hycheck`, `movetest`, `rep-save`, `rep-preview`, `gs-*`, `usage-*`, `memo-*`, `rec-*`, `routine-*`, `reset`, `demo` 등)으로 분기합니다.
- 입력은 `data-k`(v=현재값, p=이전값) / `data-t`(검사) / `data-m`(측정키) / `data-s`(좌우)로 상태에 곧바로 씁니다.
- 상태 변경 시 `saveState()`가 `localStorage['pne_v1']`에 저장하고 필요한 부분만 다시 그립니다(전체 `renderAll` 또는 국소 갱신).
- 0/1 판정(음성/양성 등)은 숫자 입력 대신 **원터치 토글 버튼**(`data-act="tog"`)이며, 저장값은 예전과 같은 `"0"`/`"1"`입니다. 같은 버튼을 다시 누르면 해제됩니다.

### 3.5 테마

- `<html data-theme="light|dark">`, 토글 `#themeBtn`, 저장 키 `pne_theme`.
- 첫 로드 때 `prefers-color-scheme`를 따르고, 사용자가 바꾸면 그 값을 기억합니다.

---

## 4. 임상 평가 흐름과 규칙

### 4.1 1단계 — 고객 정보와 평가 목적

- 성별 `M`/`F`(기본 F), 만 나이(입력 칸 `min=10`·`max=100`), 키(cm), 체중(kg).
- **BMI** = 체중 ÷ (키/100)². 구간: `<18.5` 저체중, `<23` 정상, `<25` 비만 전단계, `<30` 1단계 비만, `≥30` 2단계 비만.
- **평가 목적**
  - `통증 · 재활 평가`(기본): 아픈 부위·과민성·가설을 먼저 보고 저부하부터 추천. 임상 문진이 펼쳐진 채 시작.
  - `무통증 · 체력/퍼포먼스`: 부위가 비어 있으면 `전신`으로 시작, 통증·과민성·가설은 선택. 고부하 근력·체력 검사를 목록 앞쪽에 둠. 문진은 접힌 채 시작(단, 넓은 화면 ≥960px에서는 첫 로드 시 펼쳐짐). 결과에서 가설 검증 블록을 숨김.
- **고가 장비 검사 스위치**(푸터): HHD·포스플레이트·등속성·CPX 4종은 기본 꺼짐(`hiEnd=false`).
- **회원 기록 바**: 이름 입력·저장된 회원 선택·재평가·삭제·JSON 백업/가져오기·구글 시트 연결 상태.

### 4.2 2단계 — 부위·동작·문진·가설

#### (1) 부위 선택

- 부위 칩 10개: `목 · 어깨 · 팔꿈치 · 손목 · 흉추 · 허리 · 고관절 · 무릎 · 발목 · 전신`.
- 바디차트: 앞면/뒷면 몸 그림. 부위 id는 `면_부위_좌우` 규칙(`front_shoulder_L`, `back_neck_C`). 목·흉추·허리는 중앙(C)·왼쪽(L)·오른쪽(R) 3분할 패드. 뒷면은 앞면 좌표를 좌우 반전(`x' = 200 − x`).
- 바디차트 선택과 부위 칩은 같은 선택을 공유합니다. 실제 추천에 쓰는 부위는 **`effParts()` = 직접 고른 칩 + 바디차트가 가리키는 칩**입니다.
- 예전 기록 호환 id(`pelvis_L`, `buttock_R`, `thorax` 등)도 읽습니다.

#### (2) 동작·조건 12범주

`MOVES` 11개 + 조건 `자세 지속` = 12칩.

1. 앉고 일어서기 · 2. 오르내리기 · 3. 걷고 달리기 · 4. 균형·착지 · 5. 숙이고 들어올리기 · 6. 팔 올리고 뻗기 · 7. 밀기 · 8. 당기기·매달리기 · 9. 들고 이동하기 · 10. 돌리고 비틀기 · 11. 목 움직임 · 12. 자세 지속(조건)

- 각 범주는 `MOVE_INFO`에 **고객 표현(`say`) · 핵심 평가 포인트(`point`) · 보강 운동 방향(`train`) · 하위 상황(`subs`) · 연관 검사(`tests`)** 를 가집니다.
- **동작↔검사 연결의 유일한 출처는 `MOVE_INFO.tests`** 입니다. 로드할 때 `syncMoveTags()`가 이 목록에서 `TESTS[i].moves`를 다시 계산해 덮어씁니다. 검사 정의의 `moves`를 손으로 맞출 필요가 없습니다.
- 연관 검사 수: 앉고 일어서기 13, 오르내리기 6, 걷고 달리기 16, 균형·착지 9, 숙이고 들어올리기 12, 팔 올리고 뻗기 8, 밀기 6, 당기기·매달리기 3, 들고 이동하기 4, 돌리고 비틀기 8, 목 움직임 4, 자세 지속 6.
- 동작을 고르면 칩 아래에 그 동작의 카드가 열리고, 검사 버튼을 누르면 3단계 해당 카드가 펼쳐집니다(모바일은 3단계로 먼저 이동). 지금 보기(세트·분류·부하 칩)에 그 검사가 없으면 **전체 검사 보기로 바꿔서** 꺼냅니다(`openTestCard`).

#### (3) 임상 문진 (치료사용, 회원용 출력에는 쉬운 말만)

| 항목 | 값 |
|---|---|
| 통증 타입 `pain` | `nociceptive` / `neuropathic` / `mixed` |
| 과민성 `irrit` | `low`(<1분) / `mid`(<5분) / `high`(10분+) — 예전 `moderate`는 `mid`로 이행 |
| 통증 지속성 `cont` | `cont` 지속적 / `intermit` 간헐적 |
| 24시간 패턴 `timePat[]` | 아침 강직·낮·오후·저녁·야간통·보행 시 |
| 경과 추세 `trend` | `better` 나아지는 중 / `same` 비슷함 / `worse` 심해지는 중 |
| 특수 증상 `special[]` | 잠김·힘빠짐·딸깍 소리·찌르는 느낌·먹먹함 |
| 신경학적 선별 `neuro` | 감각·근력·반사·신경장력(체크 = 이상 소견) + 메모. **통증 타입이 neuropathic/mixed일 때만 화면에 나옴** |
| PQRST | `p`(200자)·`q`(150)·`r`(150)·`s`(40)·`t`(150) |
| 가설 `hypo` | `h1`·`h2`·`h3` 각 200자 = **1·2·3순위** |
| 중재 계획 `plan` | `p1`·`p2`·`p3` 각 200자 (가설과 짝) |
| 해결 상태 `hyStatus` | `open` 미해결 / `prog` 진행중 / `done` 해결 |
| 가설 검증 `hv` | `match` 일치 / `partial` 부분 일치 / `revise` 가설 수정 — 치료사용, 회원 레포트에 나가지 않음 |

- 가설 순위를 ↑↓로 바꾸면 **같은 줄의 중재·해결 상태가 함께 이동**합니다.
- 가설 칩(`HYPO_CHIPS`)은 `PART_CLIN`의 분류 이름에서 만들어집니다(부위별 + `전신` 3개). 허리는 단계별로 묶어 보여 줍니다(1단계 구동 요인 / 2단계 서술 라벨).

#### (4) 전 관절 공통 증상 수정 `sym`

- 최대 **3행**. 행마다: `move`(동작, 80자), `strat[]`(전략 칩, 최대 12개·각 40자), `mwm`(찾은 MWM 방향, 120자), `pre`·`post`(NRS 0~10 정수).
- 전략 칩 10개: `MWM(통증 없는 활주)` · 정렬 교정 · 견갑 안정화 · 골반·코어 안정화 · 발목·고관절 보조 · 부하 조절 · 속도 조절 · 가동 범위 조절 · 호흡 조절 · 테이프·보조기.
- 판정: `drop = pre − post`, `pct = drop/pre`, **`ok = drop > 0 && post ≤ 2`**(즉시 반응 0~2점).
- 어깨는 별도로 SSMP 4단계(흉추·경추 자세 → 견갑골 위치 → 상완골두 → 근수축)를 씁니다.

#### (5) 부위별 임상 패널 `PART_CLIN` (9부위)

목·흉추·허리·어깨·팔꿈치·손목·고관절·무릎·발목. 각 부위는 `tag`, `cls`(분류 [원문, 설명, 칩 이름, 단계]), `extra`(분류 밖 가설), `red`(주의신호), `guide`(중재 가이드), `proto`(단계별 프로토콜), `tests`(연결 검사), `evidence`·`say`(허리)를 가집니다. **전부 치료사용 접힘 패널이며 회원 레포트·인쇄에 나가지 않습니다.**

- **허리**: `stages` 3개(0 스크리닝 → 1 통증 구동 요인 → 2 서술 라벨) + 분류 7개. "단일 검증 체계가 아닌 통합 제안"임을 `evidence`에 명시하고, 고객에게는 진단이 아니라 가설로 설명합니다. 마미증후군 의심 증상은 즉시 응급 의뢰.
- **목**: 5Ds & 3Ns를 검사 전에 확인. **흉추**: Scheuermann 등 HVT 금기, 혈관성 TOS는 즉시 병원.
- 부위 패널은 그 부위를 골랐을 때만 열립니다.

### 4.3 검사 추천 엔진

#### 점수

`testScore(t)` = (고른 부위와 겹치는 `t.parts` 수 × 2) + (고른 동작과 겹치는 `t.moves` 수 × 2). 동작 겹침 수는 따로 `mv`로 셉니다.

#### 맞춤 추천(`recommend()`)의 필터 — 순서대로

1. `t.hiEnd && !S.hiEnd` → 제외(고가 장비 4종).
2. `testFitsAge(t, age)` 실패 → 제외. `ageFit: [최소, 최대]` 밖이면 맞춤 추천에서 빠지고, `전체 검사 보기`에서는 꺼낼 수 있음. 나이 미입력 시 기준 나이 **35세**.
3. `t.tend`·`t.clin`인데 해당 부위를 안 골랐으면 제외.
4. `sijcluster`인데 허리·뒤쪽 골반(둔부)·고관절 칩이 없으면 제외(앞쪽 골반만 골랐을 때는 안 나옴).
5. 고른 동작과 하나도 맞지 않는 **동작 전용** 검사 제외(`moveMismatch`). 단 `moves`가 빈 검사, `clin`·`tend` 검사는 유지.
6. 아무 부위·동작도 안 골랐으면 `core` 검사만, 점수 1로.
7. 점수 ≤ 0 제외.

#### 정렬

- **부하가 목록의 뼈대**: 통증·재활은 `low → mid → high`, 무통증 체력은 `high → low`.
- 같은 부하 안에서는 동작에 더 맞는 검사(`mv` 큰 것) → 점수 높은 것.

#### 묶음

- `main`: 규범 비교가 가능한 검사(나이 입력 + `refOnly` 아님 + 해당 나이·성별 규범 존재).
- `ref`: 그 외(참고용).
- `held`: **과민성 `high`일 때 고부하 검사**만 따로 접힌 '고부하 검사' 목록으로. 메인 목록에서는 빠집니다.
- `all = main + ref + held`.

#### 🎯 오늘 우선 추천

- 조건: 루틴 세트·건병증 보기·전체 보기 아님 + 부위나 동작을 하나 이상 골랐고 + 보이는 목록이 6개 이상일 때.
- 정렬: (동작을 골랐으면) **동작까지 맞는 검사가 부위만 맞는 검사보다 무조건 먼저** → 점수 → 맞춘 동작 수 → 부하 순서(목적 고려) → 목록 순서.
- 개수: 동작을 골랐으면 최대 **5**, 부위만 골랐으면 **3**. 아래 목록에 최소 3개가 남도록 줄이고, 3개도 못 채우면 우선 추천을 만들지 않음.
- 아래 부하 묶음에서는 우선 추천 검사를 빼서 같은 카드가 두 번 나오지 않게 함.

#### 보기 모드

- `맞춤 추천`(기본) / `전체 검사` / 건병증 보기(`tend`) / 루틴 세트(`routine`).
- 부하 칩(`loadSel`)으로 `저부하·기초` / `중부하·기능` / `고부하·스포츠` 중 하나만 볼 수 있음. 세트에는 적용하지 않음.
- 분류 칩 `CATS`: `근력·지구력`(43) · `균형·안정`(24) · `유연성`(12) · `심폐·민첩`(12).

#### 루틴 세트 (내장 7종)

| id | 이름 | 구성 |
|---|---|---|
| `base6` | 기초체력 6종 | 성인 grip·sts1·situp·sitreach·sls·walk1mile / 시니어 grip·chair30·sts5·sls·sitreach·step2 |
| `knee` | 무릎·하체 재활 | 성인 heelraise·sts1·sls·ybalance·sidebridge·sitreach / 시니어 heelraise·chair30·sts5·tug·sls·walk6 |
| `shoulder` | 어깨·상체 안정성 | 성인 grip·pushup·ckcuest·plank·sidebridge / 시니어 grip·ckcuest·plank·sidebridge·sitreach |
| `balance` | 균형·코어 집중 | 성인 sls·ybalance·plank·sidebridge·situp·ckcuest / 시니어 sls·tug·eight·chair30·step2·sts5 |
| `tend_knee` | 슬개건·아킬레스 | slds·hop·heelraise·sls |
| `tend_hip` | 둔근·햄스트링 건병증 | sls30·slgh·slhb·sls |
| `tend_shoulder` | 어깨 건병증·RCRSP | ssmp·pset·shotput·ckcuest·grip |

- 세트는 나이 구간(성인 20~59 / 시니어 60+)이 바뀌면 자동으로 구성이 갈아 끼워집니다.
- 사용자가 저장한 세트(`localStorage['pne_presets_v1']`, `{name, tests[]}`)는 나이와 무관하게 그대로 씁니다.

### 4.4 3단계 — 검사 정의와 입력

#### 검사 수준 필드 (`TESTS` 항목)

| 필드 | 필수 | 의미 |
|---|---|---|
| `id` | ✔ | 고유 id. 측정값 키·기록·규범 참조에 쓰임 |
| `name` | ✔ | 화면 이름 |
| `parts[]` | ✔ | 연결 부위(10칩) |
| `moves[]` | ✔ | 연결 동작. **로드 시 `MOVE_INFO`에서 자동 재계산** |
| `equip` | ✔ | 장비 |
| `cat` | ✔ | 4분류 중 하나 |
| `core` | | 기본 추천(부위 미선택 시) 6종: grip·sitreach·chair30·sts1·sls·walk1mile |
| `load` | ✔ | `low`·`mid`·`high` (91종 전부 지정) |
| `ageFit` | | `[최소, 최대]` 권장 연령(19종) |
| `variant` | | 입력 방식 선택(9종) |
| `refOnly` | | 참고용(67종). 규범 백분위 없음 |
| `tend` | | 건병증·어깨 재활 8종 |
| `clin` | | 부위별 임상 17종 |
| `perf` | | 무통증 체력·퍼포먼스 13종 |
| `hiEnd` | | 고가 장비 4종 |
| `guide` | ✔ | `{watch, say}` — 치료사용 보는 법 + 고객용 한 줄 |
| `protocol[]` | ✔ | 측정 절차 문단 |
| `tip` | ✔ | 주의 한 줄 |
| `note` | | 추가 안내(74종) |
| `measures[]` | ✔ | 측정 항목(총 183행) |

#### 측정 항목 필드 (`measures`)

| 필드 | 의미 |
|---|---|
| `k` | 측정 키(검사 안에서 고유) |
| `label` | 화면 라벨 |
| `unit` / `fmt` | 단위 / 표기(`int`, `dec1`, `dec2`, `time`) |
| `sides` | 좌·우 따로 입력 |
| `lsi` | 좌우 균형(LSI, min/max×100, 목표 90%) |
| `rng` | 입력 허용 범위(밖이면 안내) |
| `ph` | 입력 예시 |
| `norm` | 규범 id (`data.json` 키) |
| `src` | 규범 출처 id 직접 지정 |
| `derived` | `rel`(체중 대비 악력) / `bwm`(중량 ×BW) |
| `calc` | 자동 계산: `ybal`(Y밸런스 %LL), `walk1mile`(VO₂max), `run15vo2`(VO₂max), `ssmp`(가장 많이 줄인 폭) |
| `inputOnly` | 계산 재료 칸(결과 카드에 안 나감) |
| `noPrev` | 이전 값 칸 없음 |
| `when` | 특정 변형에서만 보임 |
| `txt` | 글자 소견 칸(숫자 대신) |
| `inCard` | 다른 주 측정 카드 안 한 줄로 붙음(PFGS 통증 NRS) |
| `toggle` | 0/1 원터치 버튼 라벨 배열 |
| `from` | ×BW 계산에 쓸 `[측정키, 좌우, 배수]` 목록 |

#### 검사 변형 9종

| 검사 | 키 | 선택 |
|---|---|---|
| 푸시업 | `pushup` | 표준 푸시업 / 무릎 푸시업 |
| Y-밸런스 | `ybal` | 거리로 계산 / %LL 직접 입력 |
| 무릎-벽 거리 | `wblt` | Foot flat / Toes on wall |
| PAIVM | `paivm` | 통증 재현 / 저가동성 / 과가동성 |
| 보행속도 | `dist` | 4m 구간 / 10m 구간 |
| 인버티드 로우 | `kind` | 인버티드 로우 / 턱걸이 |
| 자세 지속 | `pos` | 오래 앉기 / 오래 서기 / 쪼그리기 |
| 케틀벨 | `kbgoblet` | 고블릿 스쿼트 / 케틀벨 스윙 |
| 오버헤드 프레스 | `ohpress` | 바벨 OHP / 케틀벨 원암 프레스 |

#### 자동 계산식 (코드에 있는 그대로)

- **Y-밸런스 %LL** = (앞 + 뒤안쪽 + 뒤바깥쪽) ÷ (다리 길이 × 3) × 100
- **1마일 걷기 VO₂max** (Kline 1987): `132.853 − 0.0769×체중(lb) − 0.3877×나이 + 6.3150×(남 1/여 0) − 3.2649×분 − 0.1565×심박` (초는 0.1분 단위 반올림)
- **1.5마일 달리기 VO₂max** (Cooper 1968): `483 ÷ 분 + 3.5`
- **SSMP** = 수정 전 통증 − 단계별 통증 중 최솟값
- **×BW** = 입력 중량(또는 `from` 목록의 최댓값) ÷ 체중, 소수 2자리

#### 좌우·이전 값 규칙

- `sides` 검사는 좌·우 중 **큰 값**을 규범 비교 기준(`basisSide`)으로 삼습니다. 단 **PFGS는 통증 없는 쪽**이 기준입니다.
- 이전 값은 좌·우 중 큰 값과 비교하며, `0`도 진짜 값으로 살립니다(음성·통증 0점).
- 변화(`change`) = 이번 값 − 이전 값. 좋아졌는지는 규범 `dir`(또는 `m.dir`)로 판정합니다.

### 4.5 4단계 — 결과 계산

#### 규범 조회 `findNorm(normId, sex, age, side)`

- `NORMS[normId].variants`를 순서대로 보며 `minAge ≤ age ≤ maxAge`인 변형을 찾습니다.
- `type: 'meanSD'`: 해당 성별·연령 구간의 `{mean, sd}`.
- `type: 'pct'`: 해당 성별·연령 구간의 `pts: [[백분위, 값], ...]`.
- `type: 'ageCurve'`: 성별·좌우별 나이 노드(`{age, lo, mid, hi}`)를 선형 보간해 `[[2.5, lo], [50, mid], [97.5, hi]]`를 만듭니다(현재 `heelraise`만).
- 규범이 없는 구간이면 `null` → 결과 카드에 "연령대 기준 없음".

#### 백분위 `normStat`

- `dir`은 값의 방향입니다. `dir = 1`이면 클수록 좋고, `dir = -1`(초·시간)이면 작을수록 좋습니다. 코드는 `s = dir × 값`으로 뒤집어 계산하므로, `dir=-1` 규범의 `pts` 값은 **음수로 저장**돼 있습니다.
- `meanSD`: `z = (s − dir×mean) / sd`, `pct = 100 × Φ(z)`(표준정규 누적분포).
- `pct`: `pts` 사이를 선형 보간, 양 끝은 인접 기울기로 외삽.
- 백분위는 **1~99로 제한**합니다.
- 중앙값은 `mean` 또는 50백분위 값입니다.

#### 5단계와 표기

| `bandIndex` | 백분위 | 라벨 |
|---|---|---|
| 0 | <10 | 하위 |
| 1 | 10~<25 | 중하 |
| 2 | 25~<75 | 중간 |
| 3 | 75~<90 | 상 |
| 4 | ≥90 | 최상 |

- `pctRankText`: 50% 이상 → `상위 OO%`(100−p 반올림, 1~99), 50% 미만 → `하위 OO%`(p 반올림, 1~99). **50% 미만을 '상위 96%'처럼 뒤집어 쓰지 않습니다.**

#### 결과 카드 순서 (v35)

1. 맨 위: 가설 검증(치료사용, 무통증 모드에서는 숨김) + 동작 조절 반응(치료사용).
2. 영역 요약(`areaHTML`) 또는 요약+변화.
3. **규범 비교가 되는 카드 먼저**, 그다음 "기록으로만 남겼어요" 안내 한 번, 그 아래 **기준표 없는 카드**.
4. 레포트 블록, 고객 설명문, 안전 문구.

#### 영역 요약

- 카테고리(`근력·지구력`·`균형·안정`·`유연성`·`심폐·민첩`)별로 규범 비교 항목의 백분위 **평균**을 내 등급을 붙입니다(`areaSummary`, `areaGrade`/`areaLevel`): `<25` 보완 필요 · `<50` 조금 부족 · `<75` 보통 · `<90` 좋음 · `≥90` 우수.
- 가장 높은 영역과 가장 낮은 영역의 차이가 3%p 미만이면 '고르게 비슷한 수준'으로, 아니면 강점·보완 포인트를 한 줄씩 적습니다. LSI 90% 미만 항목은 보완 문장에 덧붙입니다.
- '지난 평가 대비 변화'는 이전 값이 있고 실제로 좋아진 항목만, 검사당 1개·최대 3개를 골라 짧게 요약합니다(`changeSummary`).

#### PFGS(통증 없는 최대 악력) 특례

- 좌·우 악력과 통증 NRS를 함께 읽어 **건측**을 정합니다: 한쪽만 통증이 있으면 통증 없는 쪽, 양쪽 다 무통증이거나 양쪽 다 통증이면 악력이 큰 쪽.
- 건측 악력을 악력 규범(`grip_abs`)과 비교하고, 환측은 **건측 대비 LSI**와 통증 NRS로 한 흐름에 설명합니다.
- 기준으로 삼은 쪽에도 통증이 있으면 규범 비교는 "참고용"이라고 알립니다.
- 변화는 큰 쪽이 아니라 **규범 기준이 된 건측과 같은 쪽**의 이전 값과 비교합니다.

### 4.6 검사 91종 구성

| 구분 | 수 | 설명 |
|---|---|---|
| 전체 | 91 | `TESTS.length` |
| 규범 비교 | 24 | `refOnly` 아님. 실제 백분위는 그 나이·성별에 해당하는 규범 구간이 있을 때만 나옴(없으면 그 카드도 참고용처럼 보임) |
| 참고용 | 67 | `refOnly`. 백분위 없이 값·LSI·NRS·문헌 기준 한 줄만 |
| 부하 low / mid / high | 36 / 27 / 28 | `t.load` |
| 분류 근력·지구력 / 균형·안정 / 유연성 / 심폐·민첩 | 43 / 24 / 12 / 12 | `t.cat` |
| core | 6 | grip·sitreach·chair30·sts1·sls·walk1mile |
| ageFit 지정 | 19 | 60세 이상 5종, 50세 이상 1종, 성인 구간 13종(19~59세 11 + 19~64세 2) |
| 검사 변형 | 9 | 위 표 |
| 건병증·어깨 재활 | 8 | slds·hop·sls30·slgh·slhb·ssmp·pset·shotput |
| 부위별 임상 | 17 | 부위별 임상 9종(내전 스쿼즈·토마스·FADER-R/Add-R·무릎-벽 거리·엎드린 I-Y-T·PFGS·손목 ROM·경추 ROM·흉추 가동성/TOS) + SIJ 군집 + PAIVM + 압박 6종 |
| 무통증 체력·퍼포먼스 | 13 | 바벨 3대·케틀벨·버피·옆뛰기·멀리뛰기·YMCA 스텝 등 |
| 고가 장비 | 4 | HHD·포스플레이트·등속성·CPX (기본 꺼짐) |

- `ageFit` 지정: `chair30`·`sts5`·`step2`·`walk6`·`tug`·`eight` = 50세 또는 60세 이상 / `situp`·`pushup`·`run15`·`run20m`·`run10m`·`vjump`·`ttest`·`slsts`·`cod505`·`invrow`·`burpee3m` = 19~59세 / `sidestep20`·`broadjump` = 19~64세.
- 부하 등급은 91종 전부 지정돼 있어 배지·묶음·필터가 같은 값을 씁니다.

---

## 5. 규범 데이터 (`data.json` → `window.NORMS`)

### 5.1 구조

```jsonc
{
  "grip_abs": {
    "dir": 1,                     // 1: 클수록 좋음, -1: 작을수록 좋음(초·시간)
    "variants": [
      {
        "minAge": 19, "maxAge": 200,
        "type": "meanSD",         // meanSD | pct | ageCurve
        "bands": [
          { "sex": "M", "lo": 19, "hi": 24, "mean": 45.3, "sd": 7.29 }
        ]
      }
    ]
  }
}
```

- `type: "pct"`의 `bands` 항목은 `{sex, lo, hi, pts:[[p, 값], ...]}` 입니다.
- `type: "ageCurve"`의 변형은 `bands` 대신 `nodes: [{sex, age, side, lo, mid, hi}]`를 가집니다.
- 26개 규범 = 변형 30개: `meanSD` 11, `pct` 18, `ageCurve` 1.
- `dir: -1`은 6개 변형(시간형: sts5·run15·tug·eight·run10·ymcastep)이며, 저장된 값은 음수입니다.

### 5.2 규범 목록 26개

`grip_abs` `grip_rel` `situp` `sitreach` `run20m` `chair30` `walk6` `sts5` `sts1` `heelraise` `pushup_std` `pushup_knee` `run15` `walk1mile` `vjump` `sls_eo` `sls_ec` `tug` `step2` `eight` `run10` `ckcuest` `ymcastep` `broadjump` `sidestep20` `burpee3m`

### 5.3 출처·한계

- 검사별 출처는 `SOURCES` 26항목(대부분 규범 id와 같고, 푸시업은 `pushup` 하나로 표준/무릎을 함께, 1마일 걷기는 VO₂max 추정식 출처 `vo2max`를 따로 씀)과 `TEND_SOURCES` 8개·`CLIN_SOURCES` 9개에 문헌·표본·프로토콜·한계가 적혀 있고, 4단계 아래 "출처와 프로토콜" 접힘 영역에 나옵니다.
- `LIMITS` 14개 문장이 계산·한계를 설명합니다(평균±SD 정규근사, 등급 경계 백분위 환산, 프로토콜 혼용 금지, 한국 규범 우선, SIJ 확진 아님, LSI 90%는 참고 목표 등).
- **규범 수치는 원문 표에서 확인된 값만** 넣고, 확인되지 않은 검사는 `refOnly`로 두고 백분위를 만들지 않습니다. 새 규범을 넣을 때도 같은 원칙을 지켜야 합니다.

---

## 6. 데이터 스키마

### 6.1 localStorage 키

| 키 | 내용 | 비고 |
|---|---|---|
| `pne_v1` | 현재 작업 세션 상태(JSON). `S`에서 `member`·`memo`·`homet`·안내 문구·문진/증상 패널 펼침 상태를 뺀 것(검사 카드 펼침 `open`은 저장) | 새로고침해도 이어서 작업 |
| `pne_center` | 센터·담당자명(다음에도 유지) | 문자열 |
| `pne_clients_v1` | **회원 기록 원본**(아래 구조) | 기본은 기기에만, 시트 연결 시 본인 시트로만 |
| `pne_presets_v1` | 사용자 저장 세트 `[{name, tests:[id...]}]` | |
| `pne_usage_v1` | 이 기기 사용 통계(아래 구조) | 서버 전송 없음 |
| `pne_theme` | `'dark'` / `'light'` (값이 없으면 시스템 설정을 따름) | |
| `pne_gsheet_url` | Apps Script 웹앱 URL | |
| `pne_gsheet_auto` | 자동 업로드 `'1'`/`'0'`(기본 켜짐) | |
| `pne_gsheet_last` | 마지막 동기화 시각 `YYYY-MM-DD HH:MM` | |
| `pne_gsheet_del` | 삭제 tombstone 목록(최대 300) | 다른 기기에 삭제 전파 |

### 6.2 회원 기록 DB (`pne_clients_v1`)

```jsonc
{
  "version": 1,
  "clients": [
    {
      "name": "김OO",            // 공백 정리, 최대 40자
      "sex": "F",                // M | F
      "age": "45", "height": "162", "weight": "56",
      "updated": "2026-11-30",   // 마지막 기록 날짜
      "records": [
        {
          "date": "2026-11-30",           // 기록 id (하루 1건, 같은 날짜는 교체)
          "savedAt": "2026-11-30 14:20",
          "sex": "F", "age": "45", "height": "162", "weight": "56",
          "values": { "grip:abs:L": "28.4", "situp:n:": "22" },
          "clinic": { "...": "6.3 참조" },   // 값이 있을 때만
          "memo": "담당자 한마디",            // 있을 때만, 최대 1,200자
          "homet": "오늘의 관리·홈트",         // 있을 때만, 최대 400자
          "variant": { "pushup": "std" },     // 있을 때만
          "goal": "perf"                      // 무통증 모드 기록일 때만
        }
      ]
    }
  ]
}
```

- 회원은 이름(공백 정리·대소문자 무시)으로 찾습니다. 같은 이름이면 같은 회원, 같은 `date`면 그날 기록을 교체합니다.
- `values` 키는 `^[A-Za-z0-9_.-]+:[A-Za-z0-9_.-]+:(L|R)?$`만 받습니다.
- 재평가 시 이전 기록의 `values`를 `prevFromRecord()`로 다시 계산해 '이전' 칸에 채웁니다(계산 항목은 다시 계산, 입력 전용 칸은 제외).
- JSON 백업 형식: `{app:'physio-norm-eval', kind:'clients', version:1, exportedAt, clients:[...]}`. 가져오기는 이름·날짜 기준으로 병합합니다.

### 6.3 임상 문진 `clinic` (기록·시트에 함께 저장)

```jsonc
{
  "body": ["front_knee_R", "back_lumbar_C"],
  "pain": "nociceptive",          // '' | nociceptive | neuropathic | mixed
  "irrit": "mid",                 // '' | low | mid | high
  "hv": "partial",                // '' | match | partial | revise
  "cont": "intermit",             // '' | cont | intermit
  "timePat": ["morning", "walk"],
  "trend": "better",              // '' | better | same | worse
  "special": ["click"],
  "hyStatus": { "h1": "prog", "h2": "", "h3": "" },
  "neuro": { "sens": false, "motor": false, "reflex": false, "tension": false, "memo": "" },
  "pqrst": { "p": "", "q": "", "r": "", "s": "", "t": "" },
  "hypo": { "h1": "", "h2": "", "h3": "" },
  "plan": { "p1": "", "p2": "", "p3": "" },
  "sym": [
    { "move": "계단 내려가기", "strat": ["MWM(통증 없는 활주)"], "mwm": "후방 활주", "pre": "6", "post": "2" }
  ]
}
```

- 저장 전 `cleanClinic()`이 허용 값만 남기고, 내용이 하나도 없으면 `null`을 돌려 기록에서 뺍니다.
- 부위 id 이행: `back_upper` → `thorax`. 동작 이행: `MOVE_LEGACY`(앉기→앉고 일어서기 등). 과민성 이행: `moderate` → `mid`.

### 6.4 사용 통계 (`pne_usage_v1`)

```jsonc
{
  "version": 1, "since": "2026-11-28 10:00", "lastAt": "2026-11-30 15:10",
  "sessions": 12,
  "goal": { "pain": 10, "perf": 2 },
  "exports": { "png": 7, "gsheet": 1 },
  "feats": { "pqrst": 4, "hypo": 3, "sym": 5, "hiEnd": 0 },
  "tests": { "grip": 9, "sls": 6 }
}
```

- 타이핑마다 세지 않습니다. 내보내기(PNG·시트 저장)·기록 저장 때 **그 세션에 값이 들어간 검사·기능을 한 번만** 셉니다.
- `새 고객`·예시 채우기·재평가 불러오기는 세션만 새로 시작하고 누적 통계는 유지합니다. 초기화는 모달의 `통계 초기화`로만.

---

## 7. Google Sheets 동기화

### 7.1 시트 구조

| 열 | 값 |
|---|---|
| `clientName` | 회원 이름 |
| `recordId` | 기록 날짜 `YYYY-MM-DD` |
| `updatedAt` | 저장 시각 `YYYY-MM-DD HH:MM` |
| `jsonData` | 그 기록 객체 전체(6.2의 `records[]` 한 건)를 JSON 문자열로 |

- 시트 이름 `Clients`(없으면 자동 생성, 첫 줄 헤더 고정). 첫 줄이 형식과 다르면 덮어쓰지 않고 오류를 알립니다.
- `recordId`는 **날짜**입니다. 회원당 하루 1행입니다.

### 7.2 앱 ↔ 시트 프로토콜

- Apps Script 웹앱(`/exec`)에 `GET ?action=list`로 전체를 읽고, `POST`(Content-Type `text/plain;charset=utf-8`)로 `{action, ...}`을 보냅니다. 프리플라이트를 피하려는 의도입니다.
- 액션: `list`, `upsert`(`rows`), `delete`(`keys`, `at`), `ping`.
- `doPost`는 `LockService` 스크립트 잠금(20초 대기)으로 동시 쓰기를 막습니다.
- **충돌 규칙**: `updatedAt`을 `YYYYMMDDHHMM` 숫자로 비교해 **더 새 기록만** 남깁니다(오래된 행이 새 행을 덮지 않음).
- **삭제**: 행을 지우지 않고 `jsonData`를 `{"__deleted":true}`로 바꿔 tombstone으로 남깁니다. 다른 기기는 이 행을 보고 로컬에서도 지웁니다. 앱 쪽 tombstone은 `pne_gsheet_del`에 최대 300개.
- **자동 업로드**: 기록 저장 직후 `gsAutoPush()`가 백그라운드로 1행 upsert. 실패·오프라인이면 30초 뒤 `gsSync()` 재시도. 로컬 저장은 항상 먼저 성공해야 합니다.
- **수동 동기화**: `지금 동기화`가 `list` → 병합(내려받기·올리기·삭제 반영) → upsert/delete 순으로 수행합니다.
- URL이 없거나 오프라인이면 앱은 localStorage·JSON 백업만으로 그대로 동작합니다.

---

## 8. 회원용 출력

### 8.1 레포트 데이터 `reportData()`

```jsonc
{
  "title": "김OO 회원님",
  "center": "센터·담당자명",           // 없으면 레포트 머리말 기본값 '연령대 기준 평가'
  "memo": "담당자 한마디",
  "homet": "오늘의 관리·홈트 원문",
  "hometLines": ["항목1", "항목2"],     // 줄바꿈·두 칸 띄어쓰기·번호로 나눈 문단
  "date": "2026. 11. 30.",
  "people": "여성 · 만 45세 · 162cm · 56kg · BMI 21.3 · 정상",
  "summary": "오늘 12개 항목을 측정했고, 그중 9개를 동일 성별·연령대와 비교했어요. …",
  "area": { "rows": [{ "cat": "근력·지구력", "pct": 62, "level": 2, "grade": "…" }], "notes": [] },
  "change": { "text": "지난 평가 대비 …" },
  "clinic": { "on": true, "parts": "…", "pain": "…", "irrit": "…", "plans": ["…"], "sym": ["…"] },
  "total": 12, "compared": 9,
  "items": [
    {
      "title": "악력 · 절대악력", "value": "28.4", "unit": "kg",
      "stat": true, "band": "중간", "pct": 54.2,
      "sentence": "동일 연령대 평균 수준이에요",
      "sides": "왼쪽 26.0 kg · 오른쪽 28.4 kg",
      "lsi": "좌우 균형 92% · 목표(90%)를 넘었어요", "lsiOk": true,
      "change": "지난번 27.0 kg → 이번 28.4 kg (+1.4 kg)", "changeColor": "#14803f",
      "memo": "재현 부위: …", "ref": "참고 기준 …", "txtOnly": false
    }
  ]
}
```

- `memo`는 항목별 칸으로 적은 한마디를 문단으로 정리합니다. 두 항목 이상이면 `1. 2. 3.` 번호를 붙입니다(합계 1,200자까지 저장).
- `homet`은 번호·줄바꿈으로 문단을 나눕니다(`1) …`, `1. …`, `① …`).
- `clinic`은 **쉬운 말만** 담습니다: 불편 부위, 통증 느낌(`PAIN_EASY`), 현재 예민도(`IRR_EASY`), 동작 조절 반응(`symEasyLines`), 앞으로의 관리 방향. PQRST·가설·신경학적 선별·가설 검증은 들어가지 않습니다. 무통증 모드에서는 통증 느낌·예민도 줄 자체를 넣지 않습니다.

### 8.2 레포트 레이아웃 (`planReport`)

폭 **1080px**, 여백 56px, Canvas 2D로 직접 그립니다(외부 라이브러리 없음).

1. 머리말: 센터·담당자명(없으면 `연령대 기준 평가`) / 평가일
2. 회원 이름
3. 성별·나이·체격·BMI
4. 구분선 + 오늘 요약
5. 영역별 한눈에 요약(막대·등급), 그 안에 지난 평가 대비 변화
6. 오늘의 몸 상태(임상 요약)
7. 검사별 카드: 이름+5단계 배지 → 값 → 쉬운 말 → 백분위 5구간 막대 → 좌우 → LSI → 변화 → 글자 소견 → 참고 기준
8. 담당자 한마디(번호 문단)
9. 오늘의 관리·홈트 포인트
10. 맨 아래 안내 2줄 + 센터명

- 파일명: `몸상태레포트_{이름}_{YYYYMMDD}.png`. 이름이 없으면 `회원`.
- 화면 버튼은 `이미지로 저장 (PNG)`와 `미리보기` 두 개뿐입니다(복사·카톡·PDF 버튼 없음). 인쇄는 브라우저 인쇄로 가능하며 A4 CSS가 준비돼 있습니다.
- 출처·논문 표기와 출처 등급(확인됨/부분 확인) 배지는 회원용 레포트에 넣지 않습니다. 다만 5단계 위치 배지(하위~최상, 기준 없으면 `기록`)와 백분위 막대는 카드에 표시합니다. 회원용 문장은 `BAND_SENT`(설명문)/`REP_SENT`(레포트) 5단계 문장을 씁니다.

### 8.3 고객 설명문 `clientText()`

- 머리말 1문장(규범 비교·참고용 구성에 따라 다른 문장) + 임상 요약 + 검사별 `· 이름 값 — 5단계 문장 (좌우 균형/변화)` + 글자 소견 + 검사 의의(`CLIENT_WHY` 91종, 첫 측정에만) + 참고 기준(`REF_CRIT` 63종) + 맺음말 + 담당자 한마디 + 홈트 + 안전 문구 + 센터명.
- PFGS는 기준 쪽(건측)의 규범 위치(`상위/하위 OO%`) → 아픈 쪽의 건측 대비 비율·통증 → 이전 대비 변화 순으로 한 흐름에 씁니다. 양쪽 모두 통증이면 "힘을 덜 준 값"이라 연령대 비교는 참고로만 봐 달라고 알립니다.
- 참고용 항목 안내는 줄마다 반복하지 않고 머리말에서 한 번만 합니다(v32).

---

## 9. 다른 AI가 개선안을 낼 때

### 9.1 지켜야 하는 구조 제약

1. **단일 HTML·무의존성.** 외부 CDN·프레임워크·웹폰트·번들러를 추가하지 마세요. 오프라인(PWA)과 `file://` 실행이 유지돼야 합니다.
2. **서버 없음.** 새 기능도 localStorage 또는 기존 Apps Script 동기화 안에서 끝나야 합니다. 새 백엔드·계정·결제를 전제로 한 제안은 이 앱의 범위 밖입니다.
3. **`index.html`은 생성물.** 개선안은 (a) 화면에서 보이는 변화, (b) 해당 함수/블록 이름, (c) 바꾸기 전/후 코드, (d) 기존 기록·규범 호환 영향, (e) 확인 방법 순으로 적어 주세요. 그래야 제작자가 소스(`app.js`·`meta.js`·`style.css`·`data.json`)에 반영할 수 있습니다.
4. **상태는 `S` 하나.** 새 상태를 추가하면 `saveState`/`loadState`의 저장 대상 목록과 `normalizeClinicState` 같은 정리 함수에도 넣어야 합니다.
5. **이벤트는 위임 리스너.** 새 버튼은 `data-act` 분기(또는 기존 칩과 같은 속성 방식)에 추가하고, 접근성(`aria-pressed`, `role="group"`)을 기존 카드와 맞추세요.
6. **성능.** 파일이 이미 705KB이고 규범 JSON이 한 줄로 들어 있습니다. 렌더는 필요한 영역만 갱신하는 기존 방식을 따르고, 모든 입력마다 전체 재렌더를 만들지 마세요.

### 9.2 임상·문구 규칙

- 진단 단정 금지. "가설", "확인해 볼 단서", "참고 자료"로 말합니다.
- '또래' 금지 → '동일 연령대', '연령대 기준'.
- 고객용 출력에는 논문명·출처·등급 배지·백분위 표·PQRST·가설 검증·신경학적 선별을 넣지 않습니다.
- 회원용 문장은 쉬운 말이되, 근거 없는 위로·낙관 표현을 넣지 않습니다.
- 스톱워치·카운터·타이머 UI 금지. 측정 도구는 트레이너의 휴대폰을 씁니다.
- '쉬움 모드'·'초보 모드'처럼 기본 흐름을 건너뛰는 모드 금지.
- 건병증은 증상 수정 뒤 `등척성 → 구심성 → 원심성 → HSR → 플라이오메트릭` 순서로 부하를 올립니다(`TEND_LOAD_TEXT` 한 곳에서 관리).
- 관절 증상 수정은 정해진 방향이 아니라 **회원에게 통증이 없는 맞춤형 MWM 방향**을 찾아 기록합니다.
- 통증이 '높음'이면 고부하 검사를 접힌 목록으로 내리는 규칙을 유지합니다.
- 새 검사·문구를 넣을 때 `CLIENT_WHY`(고객용 한 문장), `guide.say`(고객용), `guide.watch`(치료사용), `REF_NOTES`/`REF_CRIT`를 함께 채워야 카드가 비지 않습니다.

### 9.3 새 검사를 추가할 때 체크리스트

1. `TESTS`에 항목 추가: 고유 `id`, `name`, `parts`, `cat`, `load`, `equip`, `guide{watch,say}`, `protocol[]`, `tip`, `measures[]`, 필요 시 `refOnly`·`ageFit`·`variant`·`tend`·`clin`·`perf`.
2. `MOVE_INFO`의 해당 동작 `tests`에 id 추가(검사 정의의 `moves`는 자동 재계산되므로 손으로 맞추지 않음).
3. `CLIENT_WHY[id]` 한 문장. 참고용이면 `REF_NOTES[id]`, 필요 시 `REF_CRIT[id]`.
4. 규범을 넣을 때만 `data.json`에 `NORMS` 항목 + `SOURCES` 출처 + 원문 표 확인. 확인 못 했으면 `refOnly: true`로 두고 백분위를 만들지 않음.
5. 부하 등급(`low`/`mid`/`high`)을 반드시 지정.
6. 기존 기록 호환: `id`·측정 키(`k`)·좌우 표기를 바꾸지 않습니다. 바꿔야 하면 `MOVE_LEGACY`·`IRR_LEGACY`·`BODY_ID_ALIAS`처럼 이행 매핑과 `clean*` 함수를 함께 추가합니다.

### 9.4 기존 기록·규범 호환

- `values` 키(`검사id:측정키:좌우`)와 `clinic` 필드명은 저장·시트·백업에 그대로 쓰입니다. 이름을 바꾸면 지난 기록이 사라집니다.
- `pne_v1`은 새로고침 복원용, `pne_clients_v1`은 회원 원본, 시트 `jsonData`는 기록 1건입니다. 세 곳의 record 모양이 같아야 합니다.
- 검사 수·규범 수를 바꾸면 README·화면 문구(예: "91종", "24종 + 67종")도 함께 갱신해야 합니다.

### 9.5 확인 방법 (수동 체크리스트)

1. `예시로 채우기`를 눌러 2·3·4단계가 모두 그려지는지.
2. 나이를 45 → 68로 바꿔 `chair30`·`tug` 같은 시니어 검사가 추천에 들어오고 `pushup`·`situp`이 빠지는지.
3. 과민성 '높음'에서 고부하 검사가 접힌 목록으로 가는지.
4. 같은 검사를 두 번 입력하지 않고, `오늘 우선 추천`과 아래 목록에 중복 카드가 없는지.
5. 값 입력 → 4단계 카드의 백분위·5단계·중앙값·LSI·변화가 갱신되는지.
6. `이미지로 저장 (PNG)`가 1080px 폭으로 저장되고, 회원 이름·한마디·홈트가 들어가며, 출처·가설 검증이 빠지는지.
7. 콘솔에서 `APP.recommend()`, `APP.evaluateAll()`, `NORMS`, `TESTS.length`로 수치 확인.

---

## 부록 A. 자주 쓰는 정의 위치

| 찾는 것 | 위치(블록) |
|---|---|
| 부위·동작·검사 정의 | `s-meta` — `PARTS`, `MOVES`, `MOVE_INFO`, `TESTS` |
| 규범 수치 | `s-norms` — `window.NORMS` |
| 추천 엔진 | `s-app` — `recommend`, `testScore`, `topPickList`, `visibleTests` |
| 결과 계산 | `s-app` — `evalMeasure`, `evalTest`, `findNorm`, `normStat`, `bandIndex`, `pctRankText` |
| 문진·가설 | `s-app` — `cleanClinic`, `clinicState`, `hypoRows`, `hyCheckHTML` |
| 증상 수정 | `s-app` — `symList`, `symDelta`, `symSummary` |
| 레포트 | `s-app` — `reportData`, `planReport`, `paintReport`, `renderReportCanvas` |
| 기록·시트 | `s-app` — `upsertClientRecord`, `gsMergeInto`, `gsSync`, `gsAutoPush` |
| 시트 백엔드 | `s-gsheet` — `google-apps-script.gs` 원문 |
| 디자인 토큰 | `<style>`의 `:root` 변수 |

## 부록 B. 현재 코드에 없는 것

- 서버·로그인·계정·결제
- 스톱워치·카운터·타이머 UI
- '쉬움 모드'·초보자 모드
- PDF 저장 버튼(브라우저 인쇄로는 가능)
- 레포트 복사·카톡 공유 버튼
- 고가 장비 4종의 기본 노출(스위치를 켜야 보임)
- 외부 AI 호출·자동 소견 생성
