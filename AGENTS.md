# 한국 주식 리서치 하네스

## 무엇

이 저장소는 Codex 안에서 한국 상장 종목을 깊게 조사해 스윙 트레이딩에 쓸 수 있는 리서치 리포트를 만드는 하네스다. 사용자가 `한미반도체 분석`, `티이엠씨 분석`, `005930 스윙 리포트`처럼 요청하면 `.agents/skills/kr-stock-research-orchestrator/SKILL.md`를 사용한다.

## 왜

목표는 Perplexity식 단순 요약보다 넓고 검증 가능한 리서치다. 기본 요청은 3~4분 안에 끝나는 `Fast Swing`으로 처리하고, 사용자가 깊은 조사를 원하거나 핵심 쟁점이 남으면 `Deep Research`로 확장한다.

## 어떻게

- 상세 절차와 모드 선택 기준은 `.agents/skills/kr-stock-research-orchestrator/references/team-spec.md`를 따른다.
- 외부 검색 API, `my_chart`, Perplexity, Brave/Tavily/Naver API, 백엔드 서비스를 호출하지 않는다.
- 최신 데이터는 Codex의 웹 검색으로 확인하고, 모든 핵심 수치와 이벤트에 출처를 붙인다.
- 최종 리포트는 한글로 작성하되, AI식 문체가 아니라 읽히는 시장 메모 문체를 사용한다.
- 동시 병렬 에이전트는 최대 4개다. 기본 `Fast Swing`은 4개 핵심 역할만 실행하고, `Deep Research`는 4개씩 2배치로 확장한다.
