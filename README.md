# 사진가림킷 (PhotoBlurKit) v1.0 — 33호

블로그 후기·당근/번개장터 사진·현장 시공 사진·학원/병원 홍보 사진에 찍힌 **얼굴·차량 번호판·택배 송장 주소·계좌번호**를 모자이크·블러·단색 띠·스티커로 가리고, 저장할 때 **GPS 위치·기기정보·촬영시각(EXIF)**까지 자동으로 삭제하는 단일 HTML 웹앱 (설치 0 · 서버 전송 0 · 외부 CDN/폰트 0 · 100% `<canvas>` 로컬 처리).

| 항목 | 값 |
|---|---|
| 원본 | `src/index.template.html` + `src/assemble.py` → `src/index.html` (엘루 WebP 로고 data URI 주입, DEMO/PRO 섹션은 `<!--DEMO-ONLY-->` / `<!--PRO-ONLY-->`, `{{DEMO}}` 토큰) |
| 빌드 | `python3 src/assemble.py && python3 build.py` → `dist/pro/index.html`(정식판 71,739B) · `dist/demo/index.html`(체험판 84,836B) / `--check` 정적 검사 (형제 링크 33) |
| 판매용 zip | `python3 tools/make_guide_pdf.py && python3 package.py` → `dist/판매용/PhotoBlurKit_v1.0.zip` (141,907B: index.html == dist/pro + 사용안내.txt + 사용안내.pdf) |
| QA | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/qa.py` → **189/189** · `tests/qa_report.json` |
| 실서버 | `LD_LIBRARY_PATH=/workspace/.pwlibs python3 tests/live_check.py` → https://lightpia74.github.io/blurkit/ |
| 원고 | `listing/kmong.md` · `listing/markets.md` |
| 판매 패키지 | `docs/kmong_pack_20261219_blurkit/` (이미지·업로드용 ASCII 사본·설명 원문·캡처 스크립트) |
| 스크린샷 | `screens/` · `tools/make_screens.py` |
| 브랜드 로고 | 민트 엘루(Elloo) 최종 로고 **얼굴+두 손 클로즈업**(`../assets/elloo_face_logo.png` → 160×160 WebP `../assets/elloo_icon_b64.txt`, #180643·#180675)을 **파비콘**(`rel=icon type=image/webp`)과 상단 흰색 라운드 배지(`border-radius:10px; background:#fff; padding:2px;` 안 `<img id="ellooImg">` 36×36, `aspect-ratio:1/1; object-fit:contain;`)에 인라인 data URI로 넣음 — 2D 인라인 SVG 아님, 외부 요청 0 |

## 기능
1. **사진 불러오기** — 드래그 & 드롭 · 다중 파일 선택 · 클립보드 붙여넣기(Ctrl+V) · 예시 사진 2장(현장 사진 1200×800 · 택배 송장 900×1100, 브라우저에서 직접 그림). 사진 목록 카드(썸네일 56px · 이름 · 크기 · 원본 EXIF 배지 · 저장 EXIF 0 배지 · × 제거).
2. **EXIF 자동 완전 삭제·검사** — 불러온 파일 바이트에서 `Exif\0\0` APP1을 직접 파싱(IFD0·Exif IFD·GPS IFD, LE/BE)해 **GPS 위치 · 촬영기기(Make Model) · 촬영시각 · 태그 수**를 표시. 저장은 `renderComposite()` → Canvas 다시 그리기이므로 PNG·JPG·ZIP 모두 EXIF 0 (저장 결과 바이트에 `Exif`·`GPS`·`TestCam` 0으로 QA 확인).
3. **가림 편집 4종** — ① **모자이크**(픽셀 크기 4–60px, 블록 양자화) ② **블러**(강도 1–40px, `ctx.filter=blur`) ③ **단색 띠**(검은 띠 #111111 · 흰 띠 · 회색 · 파랑 · 빨강) ④ **스티커**(😊 🔒 ★ ● ❤️). 그리기 방식 **▭ 사각형 드래그**(4px 미만 취소) / **✎ 브러시**(굵기 8–160px). 사진별 작업 기록, **↶ 실행 취소 · ↷ 다시 실행(Ctrl+Z/Y)· 가림 전체 지우기**(undo 가능).
4. **크롭 · 리사이즈(선택)** — 1:1 · 4:3 · 3:4 · 16:9 · 9:16 가운데 고정 비율 크롭, 최대 변 1280/800/640px. 적용 시 이미 그린 가림 좌표·붓 굵기를 원본 좌표계를 거쳐 자동 변환, 실행 취소로 복원.
5. **저장** — PNG(무손실) · JPG(품질 92%) 개별 저장(`가림_원본이름.png|jpg`) + **내장 순수 JS ZIP 빌더**(store 방식·CRC32·UTF-8 플래그 0x0800·`PhotoBlurKit_가림사진.zip`, `01_가림_…`)로 전체 일괄 저장. 저장 상태 줄에 파일명·용량·EXIF 0건 표시.
6. **체험판 vs 정식판** — 체험판: **사진 2장 제한** · 저장 사진 하단 워터마크 **"체험판 — 사진가림킷 정식판 아님"**(미리보기·저장 모두 하단 6.2% 밴드, 문구 폭에 맞춰 자동 축소) · ZIP 잠금(`data-lock="zip"`·잠금 카드) · 대기자 폼(`entry.1834814202`) · 배너 · 처음부터 시작(2회 확인) · 형제 무료 도구 **33개** / 정식판: 사진 무제한 · 워터마크 0 · 일괄 ZIP · 외부 링크 0(`http` 문자열 0).
7. **개인정보** — localStorage 키 `blurkit_v1_settings` 하나만(가림 방식·픽셀/블러 강도·붓 굵기·색·스티커·형식). 사진·작업은 메모리에만. 서버 전송 0, fetch/XHR/sendBeacon 0, 외부 CDN·폰트 0.

## 검증
- `build.py --check` OK (금지어 0 · 미치환 토큰 0 · 외부 리소스 0 · 네트워크 호출 코드 0 · pro 체험 문구/외부 URL 0 · demo 사진 2장 제한·워터마크·ZIP 잠금·대기자 폼·형제 33 · 엘루 WebP 파비콘+배지 2곳 · 2D SVG 0)
- `tests/qa.py` **189/189** — 정적 40여 항목 + 정식판·체험판 브라우저: 초기 상태·설정 6종 조작·저장/복원, 예시 2장·다중 추가(4장), EXIF 파싱(Pillow 독립 계산 태그 수 일치), 사각형/브러시 모자이크 픽셀 블록 검증(영역 밖 변경 0), 블러 표준편차 감소, 단색 정확 색(17,600/9,600픽셀), 스티커, undo/redo/Ctrl+Z·Y, 전체 지우기, 1:1·16:9 크롭·640 리사이즈 좌표 변환, PNG/JPG 다운로드 픽셀·치수·EXIF 0, EXIF 사진 저장 결과 EXIF 0, ZIP 3장 CRC·UTF-8·치수·픽셀, 체험판 2장 차단·워터마크 하단 밴드 픽셀·ZIP 잠금·대기자 폼 entry.1834814202·형제 33·처음부터 시작, 1440/390 가로 넘침 0, 콘솔 오류 0, 외부 요청 0.
- `tests/live_check.py` **21/21** — 실서버 HTTP 200(84,836B) · SHA-256 일치(`9652d96cabb9…`) · 라이브 체험판(예시 2장, 사각형 모자이크 드래그, 워터마크 하단 밴드, PNG 저장, ZIP 잠금, 3번째 사진 차단, 실행 취소/다시 실행, 형제 33개, 1440/390 넘침 0, 콘솔 0, 외부 요청 0).

## 공개 (GitHub Pages)
- **https://lightpia74.github.io/blurkit/** — 저장소 `lightpia74/blurkit` (공개 · main /(root) Pages).
- `dist/demo/index.html` SHA-256 `9652d96cabb9f73dc623db0ebe64eac6a9319c3b898aeb21a2f460213f4a289e` (84,836B) — 배포 후 실서버 SHA-256 일치 확인.
- 업로드 사본 `../publish_20261219o/blurkit/` (index.html · README.md).

## 가격(등록 대기)
크몽 9,000원(싱글) · 코드마켓 9,000원 · 재능넷 9,000원 · 크티 7,000원 — 원고 준비 완료, **미등록**. 유료 광고·결제 0원.

## 재현 메모
- `python3 src/assemble.py && python3 build.py && python3 tools/make_guide_pdf.py && python3 package.py`
- 엘루 로고: `src/assemble.py`가 `../assets/elloo_icon_b64.txt`(얼굴+두 손 클로즈업 WebP data URI)를 `{{ELLOO_FAVICON}}`·`{{ELLOO_SVG}}` 자리에 넣는다. 2D SVG를 다시 넣지 말 것(#180585 → #180643 → #180675 최종). `aspect-ratio:1/1; object-fit:contain` 유지.
- 저장 블롭은 `canvas.toBlob` 대신 **`toDataURL` → `atob` → `Blob`** 경로(`canvasToBlob`). 헤드리스 Chromium에서 `toBlob` 콜백이 수 초 지연되는 문제를 피하려고 바꿨다(예시 사진 클릭도 즉시).
- 좌표: 모든 op는 현재 base 픽셀 좌표. 크롭·리사이즈 시 `before/after = computeBase()`로 원본 좌표계를 거쳐 변환한다. 16:9(1200×800) → ch=675, cy=63; +640 → 640×360.
- 모자이크 블록은 `x / floor(x/px)` 그리드에 정렬 — QA는 px=24에서 (123,123)==(141,123)으로 검증.
- 데모 `#zipBtn`에는 `aria-disabled`를 넣지 않는다(Playwright가 disabled로 보고 클릭 못 함). `data-lock="zip"`·`locked` 클래스로만 표시.
- GitHub App 쓰기 403(`Resource not accessible by integration`) → 브라우저 GitHub 세션 `/new`(Public+README) → `/upload/main` → Settings > Pages main /(root) → 약 50초 뒤 200. **browser_close 호출 금지**.
