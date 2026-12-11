# 본인 사용량과 실행 가능 여부

| 도구 | 조회 범위와 입력 |
| --- | --- |
| `get_my_usage` | 인증된 본인의 전 그룹 합산 사용량·개인 한도. 프로젝트·그룹 선택과 독립적이며 `request`와 `period`는 생략할 수 있다. |
| `get_my_group_usage` | `request.group_code`로 지정한 그룹에서 인증된 본인의 사용량과 1인당 한도. `period`는 선택이다. |
| `check_ennoia_execution_availability` | `request.group_code`로 지정한 그룹의 현재 실행 가능 여부. `assistant_hash`를 전달하면 해당 App의 프로젝트 예산을 포함하고, 생략하면 SuperApp의 그룹·사용자 기준을 조회한다. |

인증된 본인 기준이며 세 도구 모두 `user_id`를 받지 않는다. 그룹 확인이 필요하면 기존에 확인한 대상·코드를 활용하고, [도구 발견 복구](../../../references/tool-discovery.md) 후에도 도구가 없으면 현재 연결의 조회 제한을 알린다. 개인·그룹 1인당 한도는 그룹 전체 한도 및 [프로젝트 예산 진단](../SKILL.md#조사)과 구분한다.

두 사용량 조회의 `period`는 YYYY-MM이며 기본값은 KST 현재 월이다. 금액은 USD다. 과거 월에도 선택 월의 사용량에 **현재 정책**의 한도와 사용 유형이 반환된다(`budget_policy=current`). 이 비교로 당시 한도·실행 거절 여부·거절 날짜를 확정할 수 없다.

- `budget_mode=limited`의 0 한도는 실제 0이다. 정확히 한도에 도달하면 `remaining=0`, `limit_exceeded=true`다. `remaining`이 음수면 현재 한도 대비 초과액을 표시한다.
- `unlimited`는 무제한이며 숫자 잔여액이 없다. `unknown` 및 null 금액·판정은 미확인으로 보고한다.
- `allowed`는 조회 시점의 판정이다. `exceeded`는 서버가 반환한 그룹 전체(`GROUP`), 프로젝트(`PROJECT`), 그룹 내 본인(`GROUP_USER`), 전역 본인(`USER`) 축으로 설명한다. SuperApp 조회를 프로젝트 예산 확인으로 확대하지 않는다. Check 호출은 실행이나 한도 변경을 수행하지 않으며, 실제 전송 시 기존 실행 경로가 다시 판정한다.
