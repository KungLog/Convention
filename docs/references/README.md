# 쿵로그 협업 도구와 링크

[팀 Home](https://app.notion.com/p/Home-411b47d943b381419e97c3d01858fb58)에서 연결된 자료와 기존 컨벤션의 화면 링크를 모았다. 작업 절차는 [협업 규칙](../conventions/collaboration.md), 기기와 검증 상태는 [개발·테스트 환경](development.md)에서 확인한다.

## Notion

| 작업 | 참고 자료 |
| --- | --- |
| 팀 운영 | [팀 소개](https://app.notion.com/p/bd3b47d943b382a29983812f06981563) · [협업 규칙](https://app.notion.com/p/411b47d943b3810fbff4e4f747a23349) · [회의록](https://app.notion.com/p/63cb47d943b3822eae8901c9c808b22a)에서 개발 회의는 ‘파트 회의’로 기록 |
| 일정과 담당자 | [마일스톤](https://app.notion.com/p/411b47d943b381e892b2e04a664064ea) · [칸반 보드](https://app.notion.com/p/8fa312e78fb54a8092f47e4f157d429d?v=ae13dcc85d0f47cc9c3a5c95e4cd401f) |
| 기획과 변경 이력 | [기획안](https://app.notion.com/p/683b47d943b3820ebd17018a1ca57bfa) · [기획 산출물](https://app.notion.com/p/411b47d943b3815a8646fbdaff0384a2) · [히스토리 로그](https://app.notion.com/p/686b47d943b3828491998138417464ce) |
| 개발 | [PM → 개발자 요청사항](https://app.notion.com/p/PM-442b47d943b380fb8faed998b6ddb30f) · [개발 컨벤션(앱 · 서버)](https://app.notion.com/p/90eb47d943b382c59c1701135c3c372c) |
| 디자인 | [PM → 디자인 요청 사항](https://app.notion.com/p/PM-42cb47d943b381a2a70efed6795c6d69) · [디자인 시스템](https://app.notion.com/p/30ab47d943b3836db5ae013b9e378fd6) |
| 스프린트 검증 | [QA 테스트 케이스](https://app.notion.com/p/QA-419b47d943b3805dae5de86701f80d20) |

## Figma와 FigJam

- [앱 디자인 파일](https://www.figma.com/design/gqbGKV9HRBVFagWy9rXtGL) · [와이어프레임](https://www.figma.com/design/gqbGKV9HRBVFagWy9rXtGL/?node-id=187-1078) · [상세 설계](https://www.figma.com/design/gqbGKV9HRBVFagWy9rXtGL/?node-id=174-388)
- [쿵로그 개발 설계와 화면 흐름](https://www.figma.com/design/FHAn1zMjzrhpYct3cb72li) · 명세 v0.4 기준으로 기능 19개의 화면 흐름과 조건별 처리를 정리한 개발팀용 프레임 8개
- [FigJam 유저 플로우와 정보 구조(IA)](https://www.figma.com/board/laNvep3YBcSJfNIRQaCDgz)

## GitHub

[KungLog 조직](https://github.com/KungLog)의 공개 저장소와 [팀 권한·PR 승인 기준](../conventions/git.md)을 함께 확인한다.

| 담당 영역 | 저장소 |
| --- | --- |
| Flutter 앱 | [KungLog/Front-End](https://github.com/KungLog/Front-End) |
| Spring 서버 | [KungLog/Back-End](https://github.com/KungLog/Back-End) |
| 개발 컨벤션 | [KungLog/Convention](https://github.com/KungLog/Convention) |

## 기타 협업 도구와 논의 항목

| 항목 | 현재 상태 |
| --- | --- |
| API 명세 | Back-End의 `docs/api/openapi.yaml`을 원본으로 사용한다. [Swagger Editor 작성 · Swagger UI 조회 · Prism 모의 서버](../conventions/api.md). 실제 명세 파일과 조회 주소는 아직 미등록 |
| Discord | 질문·알림·긴급 공유에 사용. 채널 안내는 Notion 협업 규칙 참조 |
| 버그 리포트 | [Notion 리포트와 GitHub 이슈를 양방향으로 연결](../conventions/collaboration.md#버그-접수와-재검증)한다. Notion 리포트 주소는 미확인 |
