---
name: kr-stock-research-orchestrator
description: 한국 상장 종목을 Codex 내부에서 Fast Swing 또는 Deep Research 모드로 조사하고, 증거 매트릭스와 검토를 거쳐 스윙 트레이딩용 한글 리포트를 작성할 때 사용한다.
---

# 한국 주식 리서치 오케스트레이터

## 사용할 때

사용자가 한국 주식 종목 분석, 스윙 리포트, 최근 모멘텀, 실적·수급·밸류 분석을 요청하면 이 스킬을 사용한다. 예: `한미반도체 분석`, `티이엠씨 분석해줘`, `005930 스윙 리포트`.

## 입력

- 종목명 또는 6자리 종목코드
- 기본 관점: 스윙 트레이딩
- 기준시각: 한국시간

## 모드 선택

- `Fast Swing`: 기본값. 사용자가 `티이엠씨 분석`, `한미반도체 조사`처럼 일반 분석을 요청하면 사용한다. 목표 시간은 3~4분이며 핵심 역할 4개만 병렬 실행한다.
- `Deep Research`: 사용자가 `깊게`, `풀 리서치`, `퍼플렉시티보다 자세히`, `논문/산업까지`, `출처 검증까지`처럼 확장 조사를 요구하거나 Fast 결과에서 중대한 수치 충돌·단일출처 thesis가 발견되면 사용한다. 4개씩 2배치로 실행한다.

## 실행 절차

1. `references/team-spec.md`를 읽고 역할·배치·handoff를 확인한다.
2. `references/guides/source-policy.md`와 `references/guides/query-playbook.md`를 읽고 검색 범위를 잡는다.
3. `_workspace/00_input/request-summary.md`에 요청 요약을 남긴다.
4. `Fast Swing` 기본 배치를 실행한다: `identity`, `market`, `theme-news`, `financial-disclosure`. 병렬 실행이 허용되면 최대 4개 worker로 fan-out하고, 아니면 같은 산출물 이름으로 순차 수행한다.
5. Fast 결과를 `_workspace/02_fast_evidence_matrix.md`로 병합하고, `_workspace/final/report.md`를 작성한다.
6. 다음 조건 중 하나가 있으면 `Deep Research`로 승격한다: 종목 식별 혼선, 공식 수치와 데이터 플랫폼 수치 충돌, 단일출처가 핵심 thesis를 차지함, 산업/피어 확인 없이는 결론이 약함, 사용자가 명시적으로 깊은 조사를 요청함.
7. Deep 승격 시 기존 Fast 산출물을 재사용하고 추가 역할 4개를 실행한다: `business`, `industry`, `sentiment-redteam`, `supplemental-news`.
8. 모든 결과를 `_workspace/04_deep_evidence_matrix.md`로 병합하고, `redteam-checklist.md`와 `writing-style.md`를 적용해 최종 리포트를 갱신한다.

## 내부 역할

- 역할은 별도 트리거 스킬로 노출하지 않는다. 분석 요청은 이 오케스트레이터 하나가 잡는다.
- 역할별 상세 브리프는 `references/roles/*.md`에 둔다.
- 템플릿, 출처 정책, 검증표, 문체 가이드는 `references/guides/*.md`에 둔다.
- 출처 라벨링이 별도로 필요할 때만 `.agents/skills/kr-stock-source-policy/SKILL.md`를 함께 사용한다.

## 출력

- 대화창에 최종 한글 리포트를 직접 제공한다.
- 가능하면 `_workspace/final/report.md`에도 같은 내용을 보존한다.
- 병렬 에이전트를 사용할 수 없으면 순차 fallback으로 진행하고 리포트의 한계에 명시한다.
- Fast로 끝낸 경우에는 `Fast Swing Research`, Deep까지 수행한 경우에는 `Deep Research`로 커버리지를 표시한다.

## 검증

- Fast 참고문헌은 최소 6개, 출처군은 최소 3개 이상이어야 한다.
- Deep 참고문헌은 최소 10개, 출처군은 최소 4개 이상이어야 한다.
- 단일출처 thesis는 Executive Summary의 핵심 근거가 될 수 없다.
- 블로그·유튜브·토론방은 사실 근거가 아니라 `[심리]` 또는 `[루머]`로만 사용한다.
- 매수·매도 지시문을 쓰지 않는다.
- 현재 실행 산출물은 `team-spec.md`의 파일명 정책을 따른다. `batch1`, `batch2`, `synthesis`, `04_evidence_matrix.md` 같은 과거 파일명은 새 실행에서 쓰지 않는다.
