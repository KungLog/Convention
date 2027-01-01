# Claude Code 작업 지침 · Spring(Java) × Flutter 협업 컨벤션 v1.9

프로젝트의 CLAUDE.md를 확인한다. 여러 모듈에 걸친 작업은 영향받는 모듈과 검증 순서를 먼저 요약한다. 세션을 재개할 때 현재 diff와 남은 검증 항목을 다시 확인한다.

## 긴 대화와 새 채팅

[세션 전환 규칙](docs/conventions/ai-workflow.md)에 따라 대화가 길어지면 먼저 새 채팅을 권유한다. 전환 시 [압축 인수인계 양식](docs/handover/README.md)으로 요약하고, 같은 프로젝트의 새 채팅 첫 메시지에 요약을 붙여 넣어 보내도록 안내한다.

## 공통 지침 읽는 순서

[컨벤션 v1.9 목차와 변경 관리](README.md)를 확인하고 아래 순서로 적용한다. 작업 재개 시 이미 확인한 의도와 범위가 같으면 기존 답변을 사용한다.

기능 구현 시 [의도 질문과 기능별 Docs 기록](docs/conventions/feature-docs.md)을 적용한다. 먼저 개발자에게 의도를 묻고 답변을 확인한 뒤 구현하며, 기능 폴더에 PR 형식의 기록을 남긴다.

1. 작업을 시작할 때 [공통 규칙](docs/conventions/common.md), [AI 작업 절차](docs/conventions/ai-workflow.md), [Git과 PR](docs/conventions/git.md)을 읽고 적용한다.
2. Spring 작업은 [백엔드](docs/conventions/backend.md), Flutter 작업은 [프론트엔드](docs/conventions/frontend.md)를 추가로 읽는다. API 변경과 연동 작업은 양쪽 문서를 모두 읽는다.
3. 이슈와 연결된 설계 결정, 장애 기록, 인수인계를 확인한다. 문서가 없거나 서로 충돌하면 확인이 필요한 내용을 밝히고 해당 결정에 의존하는 변경은 보류한다.

공통 개발 규칙은 `docs/conventions/`에서 관리하고 정책·에러 사전·변경 이력은 목차에 연결된 원문에서 갱신한다. 경로는 이 파일의 위치를 기준으로 한다. 예시는 실제 프로젝트 설정이나 구현된 API를 의미하지 않는다.
