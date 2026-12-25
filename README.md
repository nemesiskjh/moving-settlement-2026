# web-pub

외부 공유용 웹 산출물(HTML, PDF, 웹 앱 등)을 게시하고 접속 링크(GitHub Pages / Cloud Run)를 관리하는 저장소입니다.

- **Repository**: https://github.com/nemesiskjh/web-pub
- **GitHub Pages Base URL**: `https://nemesiskjh.github.io/web-pub/`
- **비공개 링크 정책**: 검색 엔진 인덱싱 방지를 위해 `robots.txt`(`Disallow: /`)를 유지하며, 루트 `index.html`을 두지 않고 각 산출물마다 고유한 파일명(예: `<slug>.html`) 또는 전용 하위 폴더(`<slug>/<slug>.html`)로 게시합니다.

## 게시된 산출물 목록

| 산출물 | 게시일 | GitHub Pages | Cloud Run | 비고 |
| --- | --- | --- | --- | --- |
| 방배동 → 신길동 이사 정산서 (2026.11.20) | 2026-12-20 | [HTML](https://nemesiskjh.github.io/web-pub/moving-settlement-2026.html) · [PDF](https://nemesiskjh.github.io/web-pub/settlement.pdf) | [HTML](https://moving-settlement-2026-914736333154.asia-east1.run.app) · [PDF](https://moving-settlement-2026-914736333154.asia-east1.run.app/settlement.pdf) | A4 출력용 HTML/PDF (`moving-settlement-2026.html`, `settlement.pdf`) |
| 제주 올레 8·9·10코스 지도 & 숙소 비교 가이드 (2027.02.13~15) | 2026-12-25 | [HTML](https://nemesiskjh.github.io/web-pub/jeju-olle-stays.html) | [HTML](https://jeju-olle-stays-914736333154.asia-east1.run.app) | 인터랙티브 지도·숙소 비교 가이드 (`jeju-olle-stays.html`, GitHub Pages는 Leaflet/OSM·Cloud Run은 Google Maps) |
| 아파트 실거래가·공시가격 & 서울·경기 3D 지도 대시보드 | 2026-12-25 | [웹앱](https://nemesiskjh.github.io/web-pub/apt-dashboard/) | - | 실거래가(최대 10년)·공시가격(최대 20년)·보유세 모의계산·서울·경기 67개 구/시 3D 지도 (`apt-dashboard/`) |
| 건강보험 피부양자 유지 및 금융소득 절세 가이드 (2026년 기준) | 2026-12-25 | [HTML](https://nemesiskjh.github.io/web-pub/nhis-dependent-guide-2026.html) · [PDF](https://nemesiskjh.github.io/web-pub/nhis-dependent-guide-2026.pdf) | - | A4 출력·공유용 HTML/PDF (`nhis-dependent-guide-2026.html`, `nhis-dependent-guide-2026.pdf`) |
| 건강보험 피부양자 자격 유지 및 금융자산 절세 전략 보고서 (2026년 기준) | 2026-12-25 | [HTML](https://nemesiskjh.github.io/web-pub/nhis-dependent-2026.html) · [PDF](https://nemesiskjh.github.io/web-pub/nhis-dependent-2026.pdf) | [HTML](https://nhis-dependent-2026-914736333154.asia-east1.run.app) · [PDF](https://nhis-dependent-2026-914736333154.asia-east1.run.app/nhis-dependent-2026.pdf) | A4 출력용 HTML/PDF (`nhis-dependent-2026.html`, `nhis-dependent-2026.pdf`) |
| 새마을금고 전국 경영공시·신용도·모바일 우대금리 대시보드 (2026.06 결산) | 2026-12-25 | [HTML](https://nemesiskjh.github.io/web-pub/kfcc-disclosure-2026.html) | [HTML](https://kfcc-disclosure-2026-914736333154.asia-east1.run.app) | 전국 1,262개 금고 경영공시·신용도 + MG더뱅킹 모바일 우대금리 통합 조회 (`kfcc-disclosure-2026.html`, 2026.12.22 기준) |
| 배우자 현금 1억 추가 증여 vs 무이자 보유 정밀 분석 보고서 (2026.12) | 2026-12-25 | [HTML](https://nemesiskjh.github.io/web-pub/spouse-gift-vs-hold-2026.html) · [다운로드](https://raw.githubusercontent.com/nemesiskjh/web-pub/main/spouse-gift-vs-hold-2026.html) | [HTML](https://spouse-gift-vs-hold-2026-914736333154.asia-east1.run.app) · [다운로드](https://spouse-gift-vs-hold-2026-914736333154.asia-east1.run.app/download) | 반응형 인터랙티브 계산 리포트 (`spouse-gift-vs-hold-2026.html`) |
