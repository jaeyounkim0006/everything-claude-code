---
name: NoBlock 키워드 분석 엔진 전환 완료
description: Selenium→HTTP 전환 완료 + 쿠파일럿 딥리서치 기반 17개 기능 구현 + ECC 적용
type: project
---

## 상태: 쿠파일럿 기능 적용 완료 (2026-03-23)

## 완료 요약
- 1~4단계: NoBlock HTTP 엔진 전환 완료
- 5전문가 태스크포스 업그레이드
- 딥리서치 4건 (seller_automation, market_competition, tech_infrastructure, coupilot)
- WebSocket 실시간 대시보드
- DB 영속화 (inventory/review/ab_test → SQLite)
- Wing 자동 로그인 (Chrome CDP)
- Docker 컨테이너화
- Everything Claude Code (ECC) 설치 적용

## 쿠파일럿 딥리서치 기반 신규 기능 (2026-03-23)

### Phase 1 (5개)
1. 윙 비율(Wing Ratio) — 1페이지 윙배송 비율 + 5단계 등급
2. 키워드 장바구니 — 저장/메모/일괄분석 (4 API)
3. 최소 ROAS — 역마진 방지 손익분기 ROAS
4. 검색량 3개월 예측 — Holt's 이중 지수평활법
5. 28일 조회수/전환율 — 상품별 뷰+전환율 추적

### Phase 2 (6개)
6. AI 소구점 분석 — Claude API + 키워드 빈도 fallback
7. 추천 키워드 — 모멘텀 점수 기반 상승 예측
8. 1688 이미지 검색 — 상품 이미지로 중국 도매 검색
9. Cart Trick 판매량 추적기 — 재고 델타 일일 판매량
10. 대시보드 UI — 장바구니, 윙비율 배지, 판매량 추적 페이지
11. 상승 키워드 API

### Phase 3 (6개)
12. 카테고리 4/5차 심층 분석 — 재귀 탐색, 진입 추천
13. 도매 상품 AI 추천 — KAMIS/도메꾹/1688 통합, 추천 점수
14. 키워드별 노출 순위 추적 — 통합/자연/광고 3종 추적
15. 광고 입찰가 추정 — CPC 추정, 권장 입찰가
16. 대시보드 고도화 — 떠오르는 키워드, 도매 모달, 순위 차트
17. Everything Claude Code — 447개 설정 파일 적용

## GitHub
- coupang-dominator: https://github.com/jaeyounkim0006/coupang-dominator
- everything-claude-code: https://github.com/jaeyounkim0006/everything-claude-code

## 다음 단계
1. 자동 가격 조정 (다이나믹 프라이싱)
2. CS AI 자동 응답 (Claude 연동)
3. 카카오톡 알림
4. 네이버 검색광고 API 절대검색량 연동
