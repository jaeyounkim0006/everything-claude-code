---
name: 쿠팡 도미네이터 프로젝트 현황
description: 쿠팡 농수산물 드롭쉬핑 자동화 시스템 개발 진행 상태 및 기술 컨텍스트
type: project
---

## 프로젝트 위치
- 레포: `C:\Users\Kjy01\coupang-dominator`
- GitHub: `https://github.com/jaeyounkim0006/coupang-dominator.git`
- 대시보드: `http://127.0.0.1:5000`
- Chrome CDP: `http://127.0.0.1:9333` (port 9333 고정)
- Python: 3.14.3 (venv)

## 2026-03-20 작업 내역

### 세션 1: 초기 세팅 + 기능 구현

#### 환경 세팅
- GitHub에서 프로젝트 클론
- Python venv + requirements 설치 (Flask, Playwright, Selenium, websockets, nest_asyncio)
- Chrome CDP 설정, Playwright Chromium 설치
- MCP 서버 3개 설치 (Context7, Playwright, Filesystem)

#### 아이템스카우트 분석 → 기능 반영
- 경쟁강도 비율, 키워드 규모 분류, 광고 종합지표, 시즌성 점수
- opportunity_score 공식 통일, DB 스키마 5개 컬럼 추가

#### 유튜브 리서치 → 실전 데이터 반영
- 도매사이트 목록, 위탁 마진 기준, CS 템플릿 4종, 제철 캘린더

#### 셀러홈즈 수준 UI + 배치 분석 + mock 제거 + 버그 수정 + Selenium 전환

### 세션 2: 26개 딥리서치 + 전면 업그레이드 (커밋 a6f339a)

#### 딥리서치 (26개 전문가 에이전트 병렬, 400+ 웹검색, 100+ 페이지 크롤링)
1. 아이템스카우트 — 작동원리, 데이터소스, 기능, API
2. 쿠파일럿 — Cart Trick, 재고델타, Chrome 확장, 판매량 추적
3. 셀러라이프/셀록홈즈 — 포화도 3종, 배송분포, 카테고리분석
4. 판매량 추정 알고리즘 — Cart Trick, BSR, 리뷰속도, ML
5. 쿠팡 SEO/가격/썸네일 — 랭킹팩터, CTR, 전환율
6. 쿠팡 광고(CPC) 전략 — 입찰 시스템, ROAS, 골든타임
7. 드롭쉬핑 마진/도매 소싱 — 수수료, KAMIS, 도매꾹
8. 셀러 도구 전체 비교 — 6개 도구 상세 비교
9. 쿠팡 API/자동화 — Open API, HMAC, 대량등록
10. 네이버 DataLab API — 절대검색량, 트렌드, Python 코드
11. 농수산물 이커머스 특화 — 시장 5.9조, 시즌, 마진율
12. 스크래핑 안티봇 우회 — Nodriver, Akamai, 프록시
13. 데이터 파이프라인 아키텍처 — 시스템 설계, 캐싱
14. 키워드 알고리즘 공식 — HHI, KEI, CCI, 클러스터링
15. 사업자/세금/절세 — 간이/일반, 면세, 의제매입세액공제
16. 상품 등록/상세페이지 최적화 — 100자, 금지어, 이미지 규격
17. 리뷰/CS/고객관리 — 리뷰 전략, 페널티, 반품 유료화
18. 연관 키워드 확장 검색 — SGP 알고리즘 조작 발견
19. 셀러 커뮤니티 실전 노하우 — 후기, 실패담
20. 공식 사이트 직접 크롤링 — 3사 기능 비교
21. 전문가 블로그 직접 읽기 — 12개 주제
22. 쿠팡 공식 문서 수집 — API 엔드포인트
23. 도매 소싱 자동화 + KAMIS API 코드
24. 가격 모니터링/다이나믹 프라이싱
25. 알림/모니터링 시스템 — 텔레그램/카카오
26. 대시보드 UI/UX 디자인 패턴

**리서치 결과**: 45개 파일 35,215줄 (`research/` 폴더)
**종합 리포트**: `research/COMPREHENSIVE_DEEP_RESEARCH_REPORT.md` (731줄)

#### 검토 (소넷 3개 에이전트)
- 시니어 리뷰어: 코드 vs 리서치 갭 분석, 반영 순서 추천
- 데이터 분석 전문가: 수수료/공식/상수 정확도 검증 → 5건 즉시 수정 발견
- UI/UX 전문가: 대시보드 개선점 검토

#### 반영 (소넷 8개 에이전트 병렬)

**알고리즘 업그레이드:**
- HHI(허핀달-허쉬만 지수) + CR3(상위3 집중률) 함수 추가
- 포화도 3종 분석 (매출/판매량/리뷰) 함수 추가
- 기회지수 가중치 쿠파일럿 기준 조정 (0.35/0.25/0.15/0.15/0.10)
- 경쟁강도 5등급 + 윙비율 5등급 라벨링 (constants)
- CVR 가정값 30%→8% 정상화 (매출 과대 추정 수정)
- api_server.py 인라인 하드코딩 → constants 참조로 통일

**수수료/마진 수정:**
- 도서/음반 10.8%→4%, 스포츠/레저 10.8%→10.9%
- 농축수산 AGRICULTURAL_COST_DEFAULTS 10.8%→10.6%
- 결제수수료 이중 차감 버그 수정 (PAYMENT_FEE_RATE=0, 마진 19.2%→22.1%)
- 반품/폐기 손실 예비비 4% + 광고 VAT 1.1 상수 추가
- KW_EXCLUDE_ROAS_THRESHOLD 50→100

**신규 API 연동:**
- `core/kamis_client.py` — KAMIS 농산물 도매가 API (SQLite 1시간 캐시)
- `core/naver_search_api.py` — 네이버 검색광고 API (HMAC SHA256)
- 엔드포인트: /api/wholesale/price, /api/wholesale/trend, /api/search-volume

**API 서버 개선:**
- /api/tax/estimate — 부가세 + 종소세 추정 (간이/일반/면세)
- /api/settlement/simulate — 정산 시뮬레이션 (주정산/월정산/빠른정산)
- /api/keywords/analyze 응답에 포화도 3종 + 배송방식 분포 추가
- /api/margin-calc 로켓그로스 6단계 + 서비스이용료 일할 + 과세유형

**스크래퍼 강화:**
- CDP 스텔스 주입 (navigator.webdriver 등 7항목)
- UA 로테이션 (2026 최신 5개), 가우시안 랜덤 딜레이 (2~5초)
- IP 차단 감지 + 자동 에스컬레이션 복구 (30초→60초→5분)
- AdaptiveRateLimiter + SQLite 캐시 (30분 TTL)

**대시보드 UI (+532줄):**
- 포화도 카드 3종 (프로그레스 바, 70%+빨강/30~70%노랑/30%-초록)
- 배송방식 분포 가로 막대 차트
- 경쟁강도 등급 뱃지 (쿠파일럿 기준 5색)
- 세금/정산 시뮬레이터 (WING 페이지 내 탭)
- 농수산물 제철 캘린더 40개 품목 마진율 정보

**기타 수정:**
- 과일류 피크월 [6~10] → [1~3,6~12] (딸기/감귤 시즌 추가)
- 비시즌 기본 점수 30→20
- 네이버→쿠팡 변환 계수 추가 (식품 0.32, 생활 0.37 등)
- 포화도 판정 기준 (SATURATION_HIGH=0.70, MID=0.30)

## 현재 이슈
- **쿠팡 IP 차단**: Akamai CDN 봇 감지 → 안티봇 스텔스 적용했으나 여전히 차단 가능
- **Flask + Selenium subprocess 블로킹**: subprocess.run이 Flask 메인 스레드 블록 → Quart/FastAPI 전환 필요
- **Chrome CDP 수동 시작 필요**: `chrome.exe --remote-debugging-port=9333` 수동 실행해야 함

## 향후 개선 방향 (리서치 기반 우선순위)
1. **[높음]** 재고 델타(Cart Trick) 판매량 추적 시스템 구현
2. **[높음]** 네이버 검색광고 API 키 발급 후 실제 검색량 연동
3. **[높음]** KAMIS/네이버 API 키 .env 설정
4. **[높음]** Flask → Quart(ASGI) 전환 (subprocess 블로킹 해결)
5. **[높음]** Nodriver 기반 스크래퍼 전환 (Selenium 대체)
6. **[중간]** 쿠팡 Open API 상품 등록 자동화 (대시보드 연동)
7. **[중간]** 경쟁가 모니터링 + 자동 가격 조정
8. **[중간]** 텔레그램/카카오 알림 시스템 실제 연결
9. **[낮음]** 977개 키워드 실데이터 배치 분석
10. **[낮음]** 도매사이트 자동 발주 시스템
