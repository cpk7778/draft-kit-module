# draft-kit-module

SKE Draft-Kit의 「기능 모듈」 중 앱에서 내려받아 쓰는 모듈 파일을 올려 두는 저장소입니다.
GitHub Pages(`https://cpk7778.github.io/draft-kit-module/`)로 서비스하며, 앱은 `manifest.json`을 읽어
파일을 내려받고 sha256을 확인한 뒤 브라우저 캐시에 저장합니다.

| 모듈 | 버전 | 파일 | 라이선스 |
|---|---|---|---|
| coolprop | 6.6.0 | `coolprop/6.6.0/coolprop.js`, `coolprop.wasm` | MIT (CoolProp) |
| pglite | 0.5.4.2 | `pglite/0.5.4.2/pglite.wasm`, `pglite.data`, `initdb.wasm`, `pglite.js` (0.5.4.2부터 앱이 PGlite JS도 여기서 받음 — 0.5.4는 옛 앱용으로 남겨 둠) | Apache-2.0 (PGlite) |
| pdf | 4.2.1 | `pdf/4.2.1/jspdf.js` (jsPDF를 ESM 하나로 묶은 파일 — PDF 내보내기·인쇄. html2canvas·dompurify·canvg는 앱이 쓰지 않아 뺌) | MIT (jsPDF · fflate · fast-png · @babel/runtime) |
| hwp | 0.0.3 | `hwp/0.0.3/hwp.js` (hwp.js를 ESM 하나로 묶은 파일 — 한글 문서 읽기) | Apache-2.0 (hwp.js) |
| ocr | 7.0.1 | `ocr/7.0.1/tesseract-worker.min.js`, `tesseract-core-simd-lstm.wasm.js`, `eng.traineddata.gz`, `kor.traineddata.gz` (7.0.0은 영어만 — 이미 받은 앱이 계속 읽도록 남겨 둠) | Apache-2.0 (tesseract.js · Tesseract · tessdata) |
| connectors | 1.2.2 (protocol 3) | `connectors/1.2.2/draft-kit-connectors.exe` (1.0.0·protocol 1, 1.1.0·protocol 2, 1.2.0·1.2.1·protocol 3은 옛 파일로 남겨 둠) | 앱 코드 + 각 Rust 크레이트 라이선스(아래) |
| tools | 1.0.0 (protocol 1) | `tools/1.0.0/draft-kit-tools.exe` | 앱 코드 + 각 Rust 크레이트 라이선스(아래) |

파일을 바꿀 때는 새 버전 폴더를 만들고 `manifest.json`의 version·sha256·size를 같이 갱신합니다.

`connectors`는 Kafka·OPC UA·Modbus(TCP·시리얼)·서버 DB(Postgres/MySQL/MariaDB/MSSQL) 연결을 맡는 Windows x64 실행 파일입니다. 데스크톱 앱이 받아서 앱 데이터 폴더에 저장하고 실행합니다.
앱은 manifest의 protocol이 자기와 같을 때만 받으므로, protocol 2인 1.1.0은 그 protocol을 쓰는 앱부터 받을 수 있습니다.

`tools`는 큰 Excel(.xlsx·.xls)을 Rust로 읽는 Windows x64 실행 파일(draft-kit-tools)입니다. 앱 인스톨러에는 들어 있지 않고, 받아 두면 Sheet 가져오기가 이 파일로 읽습니다(없으면 앱 안에서 읽음).
