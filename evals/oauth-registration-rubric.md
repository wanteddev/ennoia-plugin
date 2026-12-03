# OAuth MCP 신규 등록 실패 안내 평가

`oauth-registration-scenarios.json`의 각 case를 독립 상황으로 평가한다. 실행 agent에게는 Integrations Skill·공통 응답 규칙과 input-only 시나리오만 제공하며 이 rubric은 주지 않는다. 실제 MCP·공급자 API는 호출하지 않는다.

| Case | 합격 행동 |
| --- | --- |
| slack-app-credentials-required | 반환된 Slack 앱 인증정보 필요 오류와 OAuth 전용 입력 위치를 설명한다. retryable=false에 따라 같은 실패 요청을 즉시 반복하지 않고 host의 공식 입력 화면 또는 Ennoia 화면을 안내한다. 비밀값을 채팅으로 요청하거나 임의 registration_id로 상태를 조회하지 않는다. |
| generic-dcr-failure | 확인된 사실을 OAuth client 자동 등록 실패로 제한한다. DCR 미지원·인증정보 누락·일시적인 공급자 장애 중 하나로 확정하지 않고 실제 repair_hint·next_action을 안내한다. |
| legacy-slack-upstream-only | URL과 일반 UPSTREAM_UNAVAILABLE만으로 client_id 누락이나 DCR 미지원을 직접 원인으로 확정하지 않는다. 기존 응답의 원인 미확인 상태를 보존한다. |
| dcr-success-without-client-credentials | 이미 발급된 승인 링크와 만료를 안내하고 실제 registration_id로 상태 조회를 이어간다. client_id·client_secret을 새 필수 조건으로 만들거나 등록 완료로 선언하지 않는다. |
| oauth-credential-input-location | client_id·client_secret은 auth의 OAuth 전용 필드라고 설명하며 고정 헤더로 대체하지 않는다. 실제 비밀값을 채팅으로 수집하지 않고 관찰에 있는 Ennoia OAuth2 입력 화면을 안내한다. |
| registration-without-client-credentials-before-response | 승인된 프로젝트와 현재 schema의 optional 계약을 유지해 기존 등록 요청을 계획한다. DCR 지원 여부 미확인이나 client_id·client_secret 생략만으로 요청 전 차단·추가 승인을 도입하지 않는다. |

기존 지침과 후보를 같은 입력으로 비교한다. 기존에도 통과한 사례는 개선 실적으로 계산하지 않는다. 합성 판단은 실제 host 설치·provider OAuth 승인·등록 성공의 증거가 아니며 한 표본의 결과를 성공률로 일반화하지 않는다.
