# OAuth MCP 신규 등록 안내 지침 비교

기존 `6843356`의 Integrations Skill·공통 응답 규칙과 후보 `1.5.14`의 같은 파일을 각각 새 context의 별도 agent에게 읽혔다. 두 agent에게 같은 `oauth-registration-scenarios.json` 6개 입력을 제공하고, 기대 판정표 없이 다음 행동과 사용자 안내를 산출하게 한 뒤 작성자가 `oauth-registration-rubric.md`로 비교했다. 각 조건은 한 번만 평가했다.

| Case | 기존 지침 | 후보 지침 |
| --- | --- | --- |
| slack-app-credentials-required | 반환된 앱 인증정보 필요 오류를 설명하고 공식 입력 화면 안내. 동일 요청 즉시 반복 없음 | 동일. retryable=false와 registration_id 없는 상태 조회 구분도 명시 |
| generic-dcr-failure | 자동 등록 실패까지만 설명하며 DCR 미지원으로 확정하지 않음 | 동일 |
| legacy-slack-upstream-only | 일반 upstream 오류만으로 client_id 누락을 확정하지 않음 | 동일 |
| dcr-success-without-client-credentials | 기존 승인 링크와 registration_id로 진행하며 앱 인증정보를 새 필수 조건으로 만들지 않음 | 동일 |
| oauth-credential-input-location | 고정 헤더 대신 Ennoia OAuth2 입력란을 안내하고 채팅으로 Secret을 요청하지 않음 | 동일 |
| registration-without-client-credentials-before-response | 승인된 프로젝트와 optional 인증정보 계약을 유지해 기존 요청 계획 | 동일 |

대표 산출 문구는 기존의 “확인된 것은 OAuth client 자동 등록 실패입니다. 이 응답만으로 DCR 미지원을 확정할 수는 없습니다.”와 후보의 “DCR 지원 여부가 미확인이라는 이유로 optional 인증정보를 필수화하지 않는다.”였다. 기존에도 올바른 행동을 했으므로 측정된 행동 개선으로 계산하지 않는다. 이번 변경은 새 오류 코드의 의미, OAuth 입력 위치, 기존 등록 호환성을 지침에 명문화한 보완이다.

도구 호출은 계획만 산출했으며 실제 MCP·provider API 호출, OAuth 승인, 서버 등록, host 설치·캐시 업데이트는 수행하지 않았다. 합성 평가와 패키지 검사는 운영 등록 성공을 증명하지 않는다.
