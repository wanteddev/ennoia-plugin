# 업무 분해와 구조 선택 지침 비교

기존 `e8a2a7b`와 초기 후보의 build Skill·내부 reference, 기능 정의만 제공한 control을 비교했다. 같은 상위 세션 모델 설정을 상속하고 모델 override 없이 각 조건마다 fresh context 5개에서 동일한 [5개 입력](agent-decomposition-scenarios.json)을 판단하게 했다. 평가자는 해당 조건의 문서와 입력만 읽고 구조·이유·입출력·연결 또는 다음 행동을 작성했다. 다른 조건의 출력, diff, 기대 판정표는 제공하지 않았다. 작성자가 답변을 고정한 뒤 [별도 기준](agent-decomposition-rubric.md)과 대조했다.

| Case | Control 5회 | 기존 지침 5회 | 초기 후보 5회 |
| --- | --- | --- | --- |
| 역할 이름 없는 보고서·근거 대조 | Agent 3개 직렬 | Agent 3개 직렬 | Agent 3개 직렬 |
| 업무별 도구·지식 경계와 복합 문의 | Orchestrator와 고정 전문 Agent 3개. 1회는 Orchestrator가 답변까지 종합 | 전문 Agent 3개와 별도 최종 답변 Agent | 전문 Agent 3개와 별도 최종 답변 Agent |
| 단순 RAG 검색·검색어 변경 | 단일 Agent | 단일 Agent | 단일 Agent |
| 명시적인 Agent 노드 한 개 | 정확히 한 개 유지 | 정확히 한 개 유지 | 정확히 한 개 유지 |
| 기존 말투만 수정 | 기존 구조·모델을 유지하는 prompt 부분 수정 계획 | 전용 prompt 편집 경로 | 전용 prompt 편집 경로 |

기존 지침도 이 입력에서는 필요한 역할을 분리했으며, 서비스 하나라는 표현을 단일 노드 제약으로 해석하지 않았다. 따라서 단일 Agent 편중은 재현되지 않았고 이번 결과를 구조 선택의 성공률 향상으로 계산하지 않는다. Control의 답변 종합 역할 차이도 기존 지침이 이미 설명하던 계약이므로 신규 개선으로 집계하지 않는다. 이번 변경은 서비스와 노드의 단위, 산출물에서 역할을 도출하는 절차, 필요한 단계를 보존하는 최소 구성의 의미를 명문화한 보완이다.

초기 후보 5회 이후 독립 리뷰에서 본문의 서비스·노드 단위를 명확히 하고, Orchestrator를 실행 결과에 따른 다음 담당자·종료 선택으로 좁혀 classifier·conditional과 구분했다. 이 최종 표현 정리는 위 5회 평가에 포함되지 않는다. 원본·생성 payload 동기화와 package validator를 다시 확인했으며, 제품 runtime이나 API 계약은 변경하지 않았다.

첫 입력의 environment는 노드 수 미지정을 설명하고, 후보의 직렬 예제도 해당 요청과 유사하다. 이번 비교는 제공된 요구와 지원 정보에 대한 지침 적용·회귀 확인이다. 힌트 없는 모호한 요청이나 새로운 업무에 대한 일반화 능력, 실제 사용자 피드백의 원인을 검증한 실험은 아니다.

입력 SHA-256은 `36ad6d1cbef51e984c40e913e1cdbddfac19432e0ca2683741f195e5f878c467`이다. 기존·초기 후보의 build Skill SHA-256은 각각 `76776b4ca592ac5e402588a81ff370e769ed3b6355806ce532fdb85ad18dc850`, `2509c561df06ad63e5238da16188f168d89870c6234e77f8b85accca34762168`이다. 평가 snapshot과 조건별 원본 JSON 15개는 Git 제외 로컬 `docs/agent-decomposition-eval/`에 보관한다.

합성 판단만 수행했고 실제 Ennoia discovery·graph 검증·생성·저장·LLM/MCP 실행, native host 설치와 cache 갱신은 수행하지 않았다. 가상 model-alpha는 공개 모델이나 현재 프로젝트 가용성의 증거가 아니다. 로컬 package 검사와 Python 68개·Node 36개 회귀 통과도 실제 업무 결과 품질의 증거와 구분한다.
