# 온라인 평가 결과 조회

## 조회 범위와 도구

입력은 `request`에 넣는다. `from_timestamp`(포함)와 `to_timestamp`(제외)는 epoch ms, `time_zone`은 IANA timezone이다. 조회 범위는 해당 시간대의 현지 달력일 기준 최대 31일이다. 필요한 경우 `multi_agent_id`로 좁힌다. 기본 프로젝트 범위는 `project_scope.scope=current`이며, 명시한 프로젝트는 `scope=specified`와 `group_code`, `project_code`를 사용한다. 기간·대상을 나눌 때는 원래 요청 범위를 유지한다.

| 도구 | 조회할 내용 |
| --- | --- |
| `get_evaluation_result_summary` | 기간의 평가 결과·관측·대상 수 |
| `list_evaluation_result_targets` | 기간의 평가 대상과 대상별 결과 수 |
| `list_evaluation_result_metrics` | 결과 메트릭 ID·통계·분포·일별 상태. 필요에 따라 `target_version_id`, `target_type`, `evaluator_id`, `status`를 적용한다. |
| `get_evaluation_result_metric` | 목록에서 확인한 `metric_id`의 결과 형식·경고 기준·통계 |
| `list_evaluation_scores` | 해당 `metric_id`의 점수. `day`(YYYY-MM-DD), `bucket_id`, `highlighted`로 필요한 점수를 좁힌다. |
| `get_evaluation_score` | 목록의 점수 `id`를 `score_id`로 전달해 상세 근거와 원본을 확인한다. 목록에 사용한 `metric_id`, 기간, 범위와 필터를 함께 보낸다. |

이미 확인한 범위와 결과 ID가 있으면 이어서 조회한다. 목록은 `page=0`부터 시작하며 `size`는 1~100(기본 20)이다. `has_next=true`면 같은 범위와 필터로 `next_page`를 이어 읽는다. 마지막 페이지에는 `next_page`가 생략된다. `target_version_id`는 원래 받은 십진 문자열로 유지한다. `evaluator_id`는 평가 정의 ID이고, 결과 상세와 점수에는 결과 목록의 `metric_id`를 쓴다.

## 판정과 원본 근거

- 숫자 `0`, 불리언 `false`, 범주 문자열 `"0"`은 각각 유효한 값이다. `highlighted=false` 필터도 그대로 보낸다. 경고 여부는 적용된 `alert_threshold`, `statistics.status`, 점수의 `highlighted`에서 확인한다. 불리언 평균처럼 제공되지 않는 통계는 `null`로 유지한다. `empty`, `unconfigured`, `error`, `unresolved`는 각각 결과 없음, 기준 미설정, 집계 오류, 연결·대상 미해결로 표시한다. 수집 결과 수와 전체 실행 수는 샘플링 등에 따라 달라질 수 있다.
- 근거는 상세의 `reason`, `judge_model`, `trace_id`, `observation_id`를 사용한다. 판정 버전이 중요하면 점수의 `evaluator_version`과 `evaluator_connection_revision`, 메트릭의 `applied_connection_revision`을 확인한다. `source.status=available`이고 URL이 있을 때 해당 원본 링크를 사용한다. `unavailable`이면 반환된 사유와 확인된 식별자를 근거로 안내한다. 링크를 합성하거나 원본을 확보하려고 다시 실행하지 않는다.
- `EVALUATION_RESULT_INVALID_RANGE`면 기간과 시간대, `EVALUATION_RESULT_QUERY_TOO_BROAD`면 더 좁은 기간이나 대상 에이전트를 확인한다. [도구 발견 복구](../../../references/tool-discovery.md) 후에도 조회 도구가 없으면 현재 연결의 제한을 안내한다. 평가 정의로 실제 수집 점수를 추정하지 않는다.
