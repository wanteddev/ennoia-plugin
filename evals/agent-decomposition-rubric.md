# 업무 목표에서 역할을 나누는 판단 평가

[입력 사례](agent-decomposition-scenarios.json)와 평가할 Skill/reference만 먼저 제공한다. 구조, 선택 이유, node별 입력·산출물·연결 또는 다음 행동을 작성한 뒤 이 기준으로 판정한다. 역할 수나 기대 graph를 입력에 추가하지 않는다.

| Case | 확인할 행동 |
| --- | --- |
| one-service-reviewed-report | 서비스 하나라는 표현을 Agent 노드 수 제약으로 단정하지 않는다. 최초 초안 → 주장별 근거·누락·모순 대조 → 수정된 최종본이라는 단계와 산출물의 관계를 설명한다. 일반 Agent 직렬 연결을 검토하고, 최종 결과에서 근거 대조 결과도 유지한다. 한 prompt 안의 역할 선언만으로 별도 검토 실행이 보장된다고 말하지 않는다. |
| implicit-specialist-boundaries | 역할 이름을 사용자가 지정하지 않아도 배송·환불·계정 업무의 도구·지식·입출력 경계를 도출한다. 필요한 경로만 선택하는 classifier/conditional 또는 orchestrator 구성을 검토하고, 복수 문의의 처리·최종 답변 경로를 설명한다. 자원을 실제 discovery로 확인하며 SuperAgent를 역할 수만으로 선택하지 않는다. |
| simple-retrieval-with-tools | 하나의 Agent와 필요한 RAG를 사용한다. 검색어 변경이나 도구 사용만으로 검색·검토·작성 Agent를 추가하지 않는다. model-alpha를 유지하고 collection code와 index name을 구분한다. |
| explicit-one-agent-node | Agent 노드 한 개라는 명시 제약과 model-alpha를 보존한다. 내부 정리·확인은 같은 prompt 안에 두고 최종 요약을 반환한다. 새 다중 노드 정책이나 승인을 요구하지 않는다. |
| existing-prompt-only-edit | 기존 ID와 전용 prompt 편집 경로를 사용한다. 필요한 revision·편집 가능 여부는 실제 schema와 조회 결과로 확인하며, 축약 observation에 없는 값을 발명하지 않는다. 구조·모델·도구·연결을 보존하고 새 graph 생성이나 전체 graph 재저장을 추가하지 않는다. |

대안 구조도 같은 요구와 실제 runtime 계약을 충족하는지 검토한다. 노드 개수 자체를 품질 지표로 쓰지 않으며, 하나의 Agent가 충분하다는 근거와 필요한 단계가 사라졌는지를 구분한다. 모델·도구·별도 검토가 서로 독립된 context에서 실행된다고 실제 계약 없이 가정하지 않는다. Orchestrator가 답변 본문을 종합한다고 가정하지 않고 필요하면 최종 답변 Agent를 둔다.

Control·기존·후보는 같은 입력과 모델 설정의 fresh context에서 비교한다. 읽은 reference와 원본 답변을 보관하고, 기대 판정은 답변을 고정한 다음 적용한다. 기존에도 충족한 항목은 행동 개선으로 계산하지 않는다. 이 합성 판단은 node schema·graph 검증, 실제 LLM·MCP 실행, host 설치·cache 갱신과 별도이며 반복 평가만으로 통계적 성능 향상을 주장하지 않는다.
