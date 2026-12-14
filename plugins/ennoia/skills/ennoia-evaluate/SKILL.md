---
name: ennoia-evaluate
description: "Ennoia 온라인 평가 결과·점수·판정 근거·원본 Trace 조회와 평가 메트릭 생성·수정·보관·복구, 배포된 에이전트의 전체 실행 또는 노드별 평가 연결·샘플링·경고 기준 변경에 사용합니다."
---

# Ennoia 온라인 평가

`get_current_ennoia_project`로 확인한 그룹·프로젝트와 사용자가 지정한 대상을 맞춘다. 명시한 프로젝트가 있으면 그 선택을 재사용한다. 현재 프로젝트가 자동 선택된 경우 메트릭 생성·연결 전에 사용자가 지정한 대상을 확인한다. Studio 링크의 group과 project는 프로젝트 식별자다. 현재 연결의 입력 schema를 따르고 필요한 도구가 보이지 않으면 [도구 발견 복구](../../references/tool-discovery.md)를 적용한다.

## 평가 결과 조회

`get_evaluation_result_summary`에서 기간의 결과·관측·대상 수를 확인한다. [평가 결과 조회](references/evaluation-results.md)의 범위와 필터를 따라 필요한 메트릭·점수·판정 근거와 원본 Trace를 읽는다. 메트릭 정의와 수집된 점수는 별개다. 실행 자체의 실패·지연은 [진단 Skill](../ennoia-diagnose/SKILL.md)을 사용한다.

## 평가 메트릭

1. `list_evaluation_metrics`로 이름·설명을 검색한다. `has_next`가 참이면 `next_page`를 이어 조회한다. 보관 메트릭까지 찾을 때는 `state=all`을 쓴다. 후보가 있으면 `get_evaluation_metric`으로 결과 형식과 현재 판정 기준을 읽고 요청에 맞는 메트릭을 재사용한다.
2. 새 메트릭에는 측정할 행동과 판정 근거를 구체적으로 작성한다. 예를 들어 문의 해결 여부는 boolean, 정확도 점수는 numeric의 minimum·maximum, 문의 유형은 categorical의 categories로 표현한다. `list_evaluation_models`에서 평가용 Judge의 id를 확인한다. 사용자가 지정한 모델을 보존한다.
3. `create_evaluation_metric`에 새 `operation_id`와 `metric`을 전달한다. 프로젝트에서 고유한 `score_key`는 소문자·숫자·밑줄 1~64자로 정한다. `display_name`, `description`, `result_schema`, `version`을 보낸다. 판정 버전에는 `model`, `prompt`, `score_description`, `reasoning_description`을 넣는다. 생성 응답의 `id`가 연결에 쓸 `evaluator_id`다.
4. 수정할 때는 상세의 `active_version`에 해당하는 설정을 읽고 전체 편집값과 최신 `expected_revision`으로 `update_evaluation_metric`을 호출한다. 생성 시 정한 키·결과 형식은 고정된다. 판정 변경은 이 지표의 기존 연결에도 적용된다. `set_evaluation_metric_state`로 보관하면 활성 연결이 비활성화된다. 복구 후 재활성화는 사용자가 요청한 연결만 처리한다.

## 에이전트에 연결

1. `list_evaluation_targets`에서 에이전트를 찾고 `list_evaluation_target_versions`에서 선택한 배포 행의 `target_version_id` 문자열과 `deploy_version`을 함께 가져온다. Studio에서 연결 가능한 P 배포 버전(running 또는 stopped)을 사용한다. 표시 버전을 문자열 ID로 변환하거나 초안을 임의로 배포하지 않는다.
2. 전체 실행은 `target_type=multi_agent`, `agent_node_id=null`을 쓴다. 노드 요청은 `get_evaluation_target_version`의 `nodes`에서 해당 배포의 노드 ID를 찾아 `target_type=agent_node`로 연결한다. 코드형 에이전트는 전체 실행을 선택한다.
3. `list_evaluation_connections`를 대상 버전과 메트릭으로 좁혀 같은 대상·노드의 기존 연결을 확인한다. 새 연결은 `create_evaluation_connection`에 `operation_id`와 `connection`을 전달한다. 대상 식별자, 활성 여부, 0~100 정수의 `sampling_percentage`, `input_mapping`의 input·output·context 세 불리언(최소 하나 참), 결과 형식에 맞는 `alert_threshold` 또는 null을 보낸다. 별도 지정이 없을 때 Studio 새 연결의 기본값은 활성, 샘플링 100%, input·output 참, context 거짓, 경고 없음이다. 적용한 샘플링을 결과에 표시한다.
4. 기존 연결을 변경할 때는 `get_evaluation_connection`으로 최신 상세를 읽고 `update_evaluation_connection`에 `connection_id`, 새 작업의 `operation_id`, 전체 `connection` 설정과 그 안의 `expected_revision`을 보낸다. 활성 상태만 바꿀 때도 기존 샘플링·입력 매핑·경고 기준을 복사한다. 경고를 해제할 때는 `alert_threshold`에 명시적으로 null을 넣는다.
5. 충돌이면 상세를 다시 읽고 변경 의도와 대조한다. 같은 요청을 재시도할 때는 같은 작업 ID와 입력을 사용한다. 쓰기 결과가 불명확하면 메트릭·연결을 먼저 조회한다. 생성 후 연결만 실패했으면 이미 받은 메트릭 ID에서 이어간다.

[공통 응답 규칙](../../references/response-guide.md)에 따라 확인한 프로젝트, 메트릭, 배포 버전·노드, 연결 활성 상태와 샘플링 비율을 보고한다. 연결 저장과 실행에서 실제 점수가 수집된 상태를 구분한다.
