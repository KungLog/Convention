# Git과 코드 리뷰

## 조직과 저장소 권한

Front-End, Back-End, Convention은 모두 공개한다. 파트는 주 담당과 리뷰 책임을 구분한다. FE와 BE 개발자는 상대 파트 저장소에서도 작업 브랜치에 푸시하고 PR을 열 수 있다.

| 역할 | 조직 | Front-End | Back-End | Convention |
| --- | --- | --- | --- | --- |
| 개발 팀장 FE-01 | Owner | Admin | Admin | Admin |
| FE-02 | Member | Write | Write | Read |
| BE 파트장 BE-01 | Member | Write | Maintain | Write |
| BE-02·03 | Member | Write | Write | Read |

- `@KungLog/developers`에 개발자 전원을 배정하고 두 개발 저장소의 Write 권한을 부여한다. BE 파트장에게는 Back-End Maintain과 Convention Write를 별도로 부여한다.
- `@KungLog/frontend`는 FE 2명, `@KungLog/backend`는 BE 3명으로 구성한다. [GitHub CODEOWNERS 요건](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)에 맞춰 각 팀을 조직 내에서 보이게 하고 담당 저장소에 Write를 직접 부여한다. 초대 대기자는 수락 후 팀 소속과 실제 권한을 확인한다.

## 보호 브랜치와 승인

| 저장소 | develop | main | 필수 리뷰 담당 |
| --- | --- | --- | --- |
| Front-End | 1명 | 2명 | frontend 중 1명 이상 |
| Back-End | 1명 | 2명 | backend 중 1명 이상 |
| Convention | 1명 | 1명 | 개발 팀장과 BE 파트장 중 작성자 외 1명 |

- 두 브랜치 모두 관리자 예외 없이 PR로만 변경한다. 직접 푸시·강제 푸시·브랜치 삭제를 금지한다. 개별 작업 브랜치에는 푸시할 수 있다.
- 대상 브랜치의 `.github/CODEOWNERS`에서 전체 경로(`*`)의 담당자를 지정한다. 작성자는 자신의 PR을 승인할 수 없다. 담당 파트 승인은 총 승인 인원에 포함한다. 파트장 개인의 승인은 필수가 아니다.
- 예를 들어 BE가 Front-End를 수정하면 FE 1명 승인이 필요하다. Front-End의 `main` 병합에는 이 승인을 포함해 서로 다른 2명의 승인이 필요하다. Convention은 쓰기 권한자가 2명이므로 두 브랜치에 모두 1명 기준을 적용한다.

## 브랜치와 커밋

- 최신 `develop`에서 이슈별 브랜치를 만든다. 작업 브랜치 → `develop` PR로 통합하고 `develop` → `main` PR로 배포 또는 확정 문서를 반영한다.
- 브랜치 형식은 `<type>/<영역>-<이슈번호>-<영문-요약>`이다. 예시는 `feat/fe-42-remove-favorite`이다.
- 커밋 형식은 `<type>(<영역>): <한국어 요약> (#이슈번호)`이다. 예시는 `fix(be): 즐겨찾기 해제 시 소유자 검증 추가 (#42)`이다.
- 영역은 `be`, `fe`, `shared` 중 하나를 쓴다. 한 커밋에는 함께 되돌릴 수 있는 변경만 담는다.
- 다른 사람의 작업을 덮어쓰거나 공유 브랜치의 이력을 강제로 변경하지 않는다. 충돌 시 양쪽 변경 의도를 확인하고 해결 후 관련 테스트를 다시 실행한다.

| 유형 | 용도 |
| --- | --- |
| feat | 기능 추가 |
| fix | 결함 수정 |
| refactor | 동작을 유지하는 구조 변경 |
| test | 테스트 추가·수정 |
| docs | 문서 변경 |
| style | 동작과 무관한 서식 변경 |
| chore | 빌드, 의존성, CI 등 개발 환경 변경 |

## PR과 코드 리뷰

- PR은 독립적으로 검토하고 되돌릴 수 있는 범위로 나눈다. 제목은 커밋 형식을 따른다. 작성자는 아래 양식을 채우고 직접 diff를 검토한 후 리뷰를 요청한다.

```md
## 관련 이슈와 명세
- 이슈 / API 명세 / 상대 파트 PR 링크
- 기능 변경 시 해당 기능의 Docs 문서 경로와 개발 목적 한 줄

## 변경 사항
- 변경 전후 동작과 변경 이유
- API·DB·환경 변수 영향, 배포 순서와 복구 방법 (해당 시)

## 검증
- 실행한 명령과 결과
- 재현 절차, 기대 결과와 실제 결과
- 화면 변경 전후 캡처 또는 API 요청·응답 예시
- 미검증 항목과 이유
```

- 리뷰 의견은 `[필수]`, `[제안]`, `[질문]`으로 구분하고 근거를 적는다. 작성자는 필수 의견마다 수정 내용이나 합의한 결론을 남긴다. 제안은 병합을 막지 않는다.
- 위 표의 대상 브랜치별 승인 조건을 충족하고 [변경 범위별 필수 검사](ci-cd.md)가 통과하며 필수 의견이 해결되면 병합한다. API 계약 변경은 상대 파트 담당자의 확인도 기록한다.
- 병합 후 담당자는 [기능 완료 조건](testing.md)을 확인하고 관련 이슈를 갱신한다. 공통 이슈는 실제 서버와 앱을 연결해 성공·실패 시나리오를 확인하고 결과와 테스트 환경을 기록한 뒤 닫는다.
