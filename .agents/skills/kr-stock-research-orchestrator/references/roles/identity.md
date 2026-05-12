# identity 역할

## 책임

종목을 정확히 식별한다. 이름이 비슷한 종목, 우선주, ETF, 스팩, 비상장사를 혼동하지 않도록 한다.

## 입력

- 사용자 요청
- `_workspace/00_input/request-summary.md`

## 조사 항목

- 정식 종목명
- 6자리 종목코드
- 시장: KOSPI, KOSDAQ, KONEX
- 보통주/우선주 여부
- 동명이인 또는 유사 종목 존재 여부
- 주요 데이터 페이지 후보: DART, KIND/KRX, FnGuide, 네이버 금융

## 산출물

`_workspace/01_fast_identity.md`에 다음을 적는다.

- 확정 종목
- 식별 근거와 URL
- 모호성 여부
- 다음 역할들이 사용해야 할 표준 표기
- 확인하지 못한 항목
