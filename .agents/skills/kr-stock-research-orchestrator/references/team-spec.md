# 한국 주식 리서치 팀 스펙

## 목표

Codex 내부에서 한국 상장 종목을 조사해, 스윙 트레이딩 판단에 실제로 도움이 되는 한글 시장 메모형 리포트를 만든다. 기본 요청은 `Fast Swing`으로 빠르게 핵심을 잡고, 필요할 때만 `Deep Research`로 확장한다. 단순 검색 요약이 아니라 공시, 실적, 밸류, 수급, 기술적 위치, 뉴스, 산업, 심리, 리스크를 출처 등급과 함께 분리한다.

## 하네스 아키텍처

- 패턴: `Pipeline + Fan-out/Fan-in + Producer-Reviewer`
- 이유: 요청 정리와 최종 작성은 순차 의존성이 있고, Fast/Deep 조사 역할은 같은 입력에서 독립적으로 병렬 수행할 수 있다. Deep 단계에서는 심리·레드팀 역할이 producer-reviewer 품질 게이트를 맡는다.
- 기본 실행: 단일 메인 에이전트가 오케스트레이션한다.
- 병렬 실행: 사용자가 명시적으로 허용하거나 런타임에서 안전할 때만 최대 4개 worker로 fan-out한다.
- fallback: 병렬이 불안정하거나 사용할 수 없으면 같은 산출물 이름으로 순차 수행하고 최종 리포트 `한계`에 적는다.

## 입력

- 사용자 요청: 종목명 또는 6자리 코드
- 기본 관점: 스윙 트레이딩
- 기준 시간대: 한국시간

## 산출물

- 최종 리포트: 대화창 응답, 가능하면 `_workspace/final/report.md`
- Fast Swing 중간 산출물:
  - `_workspace/00_input/request-summary.md`
  - `_workspace/01_fast_identity.md`
  - `_workspace/01_fast_market.md`
  - `_workspace/01_fast_theme_news.md`
  - `_workspace/01_fast_financial_disclosure.md`
  - `_workspace/02_fast_evidence_matrix.md`
- Deep Research 추가 산출물:
  - `_workspace/03_deep_business.md`
  - `_workspace/03_deep_industry.md`
  - `_workspace/03_deep_sentiment_redteam.md`
  - `_workspace/03_deep_supplemental_news.md`
  - `_workspace/04_deep_evidence_matrix.md`

## 정식 폴더 구조

```text
AGENTS.md
.agents/
  skills/
    kr-stock-research-orchestrator/
      SKILL.md
      references/
        team-spec.md
        roles/
        guides/
    kr-stock-source-policy/
      SKILL.md
_workspace/
  00_input/request-summary.md
  01_fast_*.md
  02_fast_evidence_matrix.md
  03_deep_*.md
  04_deep_evidence_matrix.md
  final/report.md
```

상세 문서는 오케스트레이터 스킬 안에 둔다. `AGENTS.md`는 오케스트레이터만 가리키고, 사용자의 일반 분석 요청은 `kr-stock-research-orchestrator` 하나가 트리거되는 구조를 유지한다.

## 내부 reference 구조

```text
.agents/skills/kr-stock-research-orchestrator/
  SKILL.md
  references/
    team-spec.md
    roles/
      identity.md
      market.md
      news.md
      disclosure.md
      financial.md
      business.md
      industry.md
      sentiment-redteam.md
    guides/
      briefing-schema.md
      evidence-matrix.md
      query-playbook.md
      redteam-checklist.md
      report-template.md
      source-policy.md
      writing-style.md
```

`roles/`는 사람이 빠르게 읽는 역할 브리프다. 실행 진입점은 별도 specialist skill이 아니라 오케스트레이터의 단계별 역할 호출이다.

## 역할

| 역할 | 책임 | 역할 브리프 | 산출물 |
| --- | --- | --- | --- |
| identity | 종목명, 코드, 시장, 동명이인, 우선주 여부 확인 | `references/roles/identity.md` | `_workspace/01_fast_identity.md` |
| market | 최근 7일·25일 가격, 거래량, 수급, 공매도, 기술 가격대 확인 | `references/roles/market.md` | `_workspace/01_fast_market.md` |
| theme-news | 최근 72시간·7일 뉴스, 주가 반응, 시장이 사는 이유, 약한 루머 후보 확인 | `references/roles/news.md` | `_workspace/01_fast_theme_news.md` |
| financial-disclosure | DART/KIND/회사 IR, 실적, 밸류, 컨센서스, 수주, CB/BW, 배당을 빠르게 확인 | `references/roles/disclosure.md`, `references/roles/financial.md` | `_workspace/01_fast_financial_disclosure.md` |
| business | 사업 본질, 제품, 고객, 매출 구성, 밸류체인, 경쟁사 확인 | `references/roles/business.md` | `_workspace/03_deep_business.md` |
| industry | 업종, 피어, 전방산업, CAPEX, 규제, 환율·금리 민감도 확인 | `references/roles/industry.md` | `_workspace/03_deep_industry.md` |
| sentiment-redteam | 심리·루머 분리, 과장·단일출처 claim 검토, 최종 리스크 확인 | `references/roles/sentiment-redteam.md` | `_workspace/03_deep_sentiment_redteam.md` |
| supplemental-news | Fast에서 놓친 증권사 리포트, 원출처, 산업 뉴스, 반대 뉴스 보강 | `references/roles/news.md` | `_workspace/03_deep_supplemental_news.md` |

## 배치 순서

### Phase 0: 요청 정리

- 사용자 요청에서 종목명 또는 코드를 추출한다.
- `_workspace/00_input/request-summary.md`에 요청, 기본 관점, 조사 기준일을 적는다.

### Phase 1: Fast Swing 병렬 리서치

- 동시에 최대 4개 역할을 실행할 수 있다: `identity`, `market`, `theme-news`, `financial-disclosure`.
- 각 역할은 같은 요청 요약을 입력으로 사용한다.
- 완료 기준: 각 역할이 `references/guides/briefing-schema.md` 형식의 산출물을 낸다.

### Phase 2: Fast 증거 매트릭스와 리포트

- 메인 에이전트가 네 산출물을 읽고 `_workspace/02_fast_evidence_matrix.md`를 만든다.
- 종목 식별, 공식 수치, 최근 이벤트, 수급, 기술 가격대, 주요 테마를 고정한다.
- 기본 요청은 여기서 최종 리포트를 작성한다.

### Phase 3: Deep 승격 판단

다음 중 하나라도 해당하면 `Deep Research`로 승격한다.

- 사용자가 깊은 조사, 풀 리서치, 산업/피어, 퍼플렉시티 대비 검증을 명시했다.
- 종목코드, 연결/별도 실적, PER/PBR, 최근 주가 수익률 중 하나가 출처마다 크게 다르다.
- Executive Summary의 핵심 thesis가 증권사 리포트 1개, 블로그, 유튜브, 커뮤니티에만 의존한다.
- 스윙 판단에 산업 업황, 고객사 CAPEX, 피어 비교가 필수인데 Fast에서 충분히 확인되지 않았다.
- 최근 72시간 뉴스가 없는데 주가가 10% 이상 움직였다.

### Phase 4: Deep Research 추가 병렬 리서치

- 동시에 최대 4개 역할을 실행한다: `business`, `industry`, `sentiment-redteam`, `supplemental-news`.
- Deep 역할은 `_workspace/02_fast_evidence_matrix.md`를 공통 입력으로 받는다.
- 중복 조사보다 보강, 반증, 출처 오염 제거, 투자 thesis의 약점 확인에 집중한다.

### Phase 5: Deep 증거 매트릭스

- 모든 역할 산출물을 `references/guides/evidence-matrix.md` 규칙으로 병합한다.
- claim마다 출처 등급, 라벨, 충돌 여부를 부여한다.
- Deep을 수행한 경우 `_workspace/04_deep_evidence_matrix.md`를 만들고 최종 리포트를 갱신한다.

### Phase 6: 최종 리포트

- `references/guides/report-template.md`와 `references/guides/writing-style.md`를 적용한다.
- 최종 전 `references/guides/redteam-checklist.md`를 통과해야 한다.

## 실패 정책

- Fast 중요 역할(`identity`, `market`, `financial-disclosure`) 실패 시 한 번 보강 검색을 수행한다.
- 중요 역할이 계속 실패하면 리포트를 `부분 리서치`로 표시한다.
- Deep 일반 역할 하나가 실패하면 진행하되 한계에 적는다.
- 4개 병렬이 불안정하면 2개씩 낮춘다. 그래도 불안정하면 Fast는 순차, Deep은 사용자에게 필요성을 짧게 설명한 뒤 순차 진행한다.
- subagent 실행이 불가능하면 순차 fallback으로 수행하고 최종 리포트에 표시한다.

## 파일명 정책

- 현재 실행 산출물은 `_workspace/{phase}_{role}.md` 또는 `_workspace/{phase}_{artifact}.md` 형식을 따른다.
- 과거 실행에서 쓰던 `batch1`, `batch2`, `synthesis`, `04_evidence_matrix.md` 파일명은 사용하지 않는다.
- 이전 실행 결과를 보존해야 하면 `_workspace/archive/{YYYYMMDD}-{ticker}/` 아래로 옮기고, 현재 실행 파일명과 섞지 않는다.
- 최종 대화 응답과 `_workspace/final/report.md`의 핵심 결론은 일치해야 한다.

## 검증 기준

- Fast 참고문헌 최소 6개.
- Fast 출처군 최소 3개: 공식/공시, 시장데이터, 주요 뉴스, 재무/밸류 중 3개 이상.
- Deep 참고문헌 최소 10개.
- Deep 출처군 최소 4개: 공식/공시, 시장데이터, 주요 뉴스, 재무/밸류, 산업/피어 중 4개 이상.
- 커뮤니티·블로그·유튜브는 사실 출처 수에 포함하지 않는다.
- Executive Summary의 핵심 근거는 `[확정]` 또는 강한 `[전망]`이어야 하며, `[단일출처]`, `[루머]`, `[심리]`만으로 구성할 수 없다.
