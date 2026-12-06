# 도쿄 여행 일정 프로젝트 (2026.12.20–24)

병철·성은의 4박 5일 도쿄 여행 일정. 모든 답변은 한국어로.

- 공개 페이지: https://jbc6265.github.io/2026_Tokyo/ (저장소 Public, `main` 브랜치 루트를 GitHub Pages로 배포, push하면 자동 반영)
- 구글 시트: ID `1d8iWFRC7rHdliS1mHhO4vICMVsDFEmEtGFiq7NIrOSo` (성은 공유용 링크. 새 파일로 다시 올리지 말 것)

## 작업 환경이 두 곳이다

1. **Mac 로컬 폴더** `~/Documents/TokyoTrip` (git 저장소 아님) — 원본 데이터와 생성 스크립트가 있는 곳
   - 이 저장소는 그 안의 `2026_Tokyo/` 하위 폴더로 클론되어 있다.
2. **이 저장소** `jbc6265/2026_Tokyo` — `index.html`(공개본)과 이 문서만 있다. 클라우드 세션은 여기만 볼 수 있다.

`index.html`은 Mac의 `sync.py`가 원본에서 **다시 생성해 덮어쓴다.** 그래서 이 저장소에서 `index.html`을 직접 고쳤다면, 같은 내용을 Mac 원본(`build_trip.py`의 `DAYS`, `make_html.py`의 `TRIP`·TEMPLATE)에도 옮겨야 다음 `sync.py` 실행 때 사라지지 않는다. 클라우드 세션에서 `index.html`을 고친 경우 PR 설명에 "Mac 원본에도 반영 필요"를 적는다.

## 원본 데이터 (Mac 로컬, 여기만 고친다)

- 일정(Day1~5 항목): `build_trip.py`의 `DAYS` — 항목 `(시간, 구분, 장소, 구글맵검색어, lat, lng, 포인트, 다음이동, 팁)`
- 항공·숙소·쇼핑 팁: `make_html.py`의 `TRIP`
- 쇼핑/맛집&카페 탭은 `구분` 값으로 자동 분류 (쇼핑 / 맛집·스시·공연 / 카페①·카페②·카페)
- 입국 준비 탭·비밀번호 QR·테마 토글은 `make_html.py` TEMPLATE에 포함됨 (2026-12-06 원격에서 가져옴)

`index.html` 안에서는 같은 데이터가 `const DAYS=[...]`(한 줄 JSON), `const TRIP={...}`, 탭 정의 `V.xxx`(순서는 `ORDER`/`GROUPS`)로 들어 있다.

## 일정을 추가·변경하면 모두 반영

1. 원본(`build_trip.py` / `make_html.py`) 수정
2. `python3 sync.py` 실행 → 자동으로
   - 엑셀 `병철이와_성은이의_2026년_도쿄여행_일정표.xlsx` + `도쿄_동선지도.png` + `구글맵_KML/`
   - 로컬 HTML `tokyo_route_map.html` (예약번호 포함)
   - 원격 HTML `2026_Tokyo/index.html` (예약번호 제거본) → git 커밋·push (`main`)
   - `sheet_payload.json` 생성
3. 구글 시트 반영 (Google Sheets 커넥터, 로컬 스크립트로 불가)
   - `sheet_payload.json`의 바뀐 시트마다: `batch_clear_values`(clear 범위) → `update_formulas`(range, rows)
   - '동선지도' 이미지 시트와 '후보지' 탭은 대상 아님
   - 값 반영 뒤 반드시 `format_requests`를 `update_spreadsheet`(batchUpdate)로 실행 → 행 추가·삭제로 어긋난 음영(구분 색)·테두리를 엑셀 기준으로 다시 맞춤
   - 행 수가 늘면 값 쓰기 전에 `insert_dimension`으로 행을 먼저 추가 (sheetId는 `sync.py`의 `SHEET_IDS`)
4. 로컬 HTML을 아티팩트 https://claude.ai/artifact/JoJXAPdZLjzS1B5yoWk8dV 에 다시 게시 (같은 file_path)
5. **구글 캘린더는 '가족' 캘린더에만** 맞춘다 (일정 제목 `[D3·야경] ...` 형식, update/create).
   - 개인(기본) 캘린더에는 여행 일정을 넣지 않는다. 2026-12-06에 개인 캘린더의 중복 일정 68개를 지우고 가족 캘린더만 남겼다.
   - 가족 캘린더는 성은도 편집한다 (예: 12/21 `call (미나 페르호넨 · SPIRAL 5F)` 추가, 이후 시간 조정). 고치기 전에 최신 상태를 먼저 읽는다.

엑셀이 열려 있으면(`~$` 잠금 파일) 저장이 실패할 수 있으니 닫아 달라고 안내한다.

## 후보지 (가보고 싶은 곳)

- 구글 시트 **`후보지` 탭에만** 기록한다. 사용자가 반영하라고 할 때까지 원본·페이지·Day 탭·캘린더에는 넣지 않는다.
- 칸: 후보지 · 구분 · 위치 · 영업시간 · 추천 일정 · 동선 메모 · 예약·대기 · 상태(검토중/반영/보류/제외) · 지도. 출처는 셀 메모로 남긴다.
- 새 후보를 넣기 전에 기존 후보·확정 일정과 중복인지 확인한다. 추천 일정은 휴무일과 그날 동선을 기준으로 적는다.
- 반영이 확정되면 상태를 '반영'으로 바꾸고 위 "모두 반영" 순서대로 맞춘다.

## 주의

- 공개 HTML·GitHub에는 항공 예약번호(PNR)·숙소 예약번호를 넣지 않는다 (`make_html.py --public`이 제거).
- 입국심사 QR은 비밀번호로 암호화된 데이터(`#qrdata`, AES-GCM + PBKDF2)만 들어 있다. QR 원본 이미지·비밀번호·여권 정보는 저장소에 올리지 않는다.
- 개인 이메일·캘린더 ID 같은 개인정보는 파일·커밋·PR에 넣지 않는다.
- `.ics` 파일은 구버전 — 캘린더에 이미 등록됨, 다시 가져오면 중복.
- 클라우드 세션 작업: 작업 브랜치에 커밋 → `main`으로 PR → 사용자가 합치라고 하면 병합. 수정 후 브라우저(Playwright)로 해당 탭을 열어 오류가 없는지 확인한다.
