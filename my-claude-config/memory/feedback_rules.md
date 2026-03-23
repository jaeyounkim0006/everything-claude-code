---
name: 작업 피드백 규칙
description: 사용자가 지시한 작업 방식 및 금지사항
type: feedback
---

- mock/가짜 데이터 절대 금지. 실데이터 없으면 빈칸 표시.
  **Why:** mock 데이터가 실제 분석 결과처럼 보여서 오해를 줌
  **How to apply:** _mock_analyze 호출 금지, Math.random() 금지, 시뮬레이션 라벨 금지

- 크롤링은 내가 하는 게 아니라 도미네이터가 하도록 구현
  **Why:** 대시보드 버튼으로 모든 기능이 작동해야 함
  **How to apply:** CLI에서 수동 스크립트 실행 대신 API 엔드포인트 + UI 버튼으로 구현

- 병렬 최대 속도로 작업
  **Why:** 시간 절약
  **How to apply:** Agent 병렬 투입, 독립 작업은 동시 실행

- 모든 권한 부여됨 — 수정/변경/실행 물어보지 말고 진행
  **Why:** 확인 질문으로 시간 낭비 방지
  **How to apply:** 바로 실행, 결과만 보고

- 마진계산기에 박스 무게 넣지 말 것
  **Why:** 불필요한 필드
  **How to apply:** box_weight_kg, weight_deduction_kg 관련 코드 제거

- 결과물 만들 때 가용 가능한 모든 스킬/도구 적극 활용
  **Why:** 최대 품질과 효율을 위해
  **How to apply:** Agent 병렬 투입, WebSearch, WebFetch, Explore 등 모든 도구를 적극 사용하여 완성도 높은 결과 산출

- 상황에 맞게 모델을 자동 선택할 것
  **Why:** 비용/속도 효율과 정확도 균형
  **How to apply:** 간단한 작업(파일 읽기, 검색, 소규모 수정) → subagent에 model:"haiku" 또는 "sonnet" 사용. 복잡한 작업(설계, 대규모 코딩, 심층 분석) → "opus" 사용. 메인 대화는 기본 opus 유지하되, Agent 호출 시 task 난이도에 맞춰 model 파라미터 조절.
