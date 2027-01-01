# BE · Spring(Java)

- 백엔드는 Java를 기준으로 개발한다. 아래 패키지 구조와 프로젝트의 Java 포맷터를 따른다. 클래스는 `UpperCamelCase`, 메서드와 변수는 `lowerCamelCase`로 작성한다.
- Controller는 요청 검증과 HTTP 응답 변환, Service는 업무 규칙과 트랜잭션 경계, Repository는 데이터 접근을 담당한다. API 요청·응답 DTO와 영속성 엔티티를 분리한다.
- 서버에서 접근 권한과 대상 리소스의 소유 관계를 검증한다. 공통 예외 처리에서 명세의 상태 코드와 오류 코드로 변환한다.
- DB 변경 시 마이그레이션, 기존 데이터 처리, 배포 순서와 복구 방법을 PR에 적는다. 공유 환경에 적용한 마이그레이션은 새 파일로 보완한다.
- 변경한 업무 규칙과 HTTP 계약을 테스트한다. 권한이 필요한 기능은 다른 사용자의 데이터에 접근하는 실패 사례도 포함한다.

## Java 코드와 라이브러리

[백엔드 기술 스택](../architecture/backend-stack.md)의 Gradle Wrapper와 BOM을 사용한다. 요청·응답 DTO는 값이 바뀌지 않는 경우 Java `record`를 우선 검토하고 엔티티와 분리한다.

Lombok은 필요한 클래스에 `@Getter`, `@RequiredArgsConstructor`, `@Slf4j`를 선택해 적용한다. 생성 인자가 많아 가독성이 좋아질 때 `@Builder`를 사용한다. 엔티티에는 `@Data`와 일괄 `@Setter` 사용을 피하고, 상태 변경은 업무 의미가 드러나는 메서드에서 처리한다.

## 기능별 패키지와 3계층

먼저 기능별로 패키지를 나누고, 기능 안에서 표현(Controller), 업무(Service), 데이터 접근(Repository) 계층을 구분한다. 아래 경로는 각 백엔드 모듈 기준이다. `com.example.app`은 실제 기본 패키지명으로 대체한다.

```text
src/main/java/com/example/app/
├── global/
│   ├── config/
│   └── error/
├── profile/
│   ├── Docs/
│   ├── controller/ProfileController.java
│   ├── service/ProfileService.java
│   ├── repository/ProfileRepository.java
│   ├── domain/Profile.java
│   └── dto/
│       ├── request/UpdateProfileRequest.java
│       └── response/ProfileResponse.java
└── auth/
```

- 하나의 업무 목적에 속하는 조회·수정은 같은 기능 패키지에 둔다. 새 엔드포인트마다 최상위 패키지를 만들지 않는다. 클래스명에 기능과 역할을 드러낸다.
- 호출 방향은 `Controller → Service → Repository`다. Controller에서 Repository를 직접 호출하지 않는다. Service에서 HTTP 상태 코드나 헤더를 조립하지 않는다.
- `domain/`은 기능의 핵심 객체와 자체 규칙을, `dto/`는 외부 요청·응답 형식을 담는다. 둘은 세 계층에서 사용하는 데이터 타입이다. 요청 DTO를 그대로 영속화하거나 도메인 객체를 그대로 응답하지 않는다.
- 다른 기능의 데이터가 필요하면 그 기능이 제공하는 Service의 공개 메서드를 사용한다. 상대 기능의 Repository에 직접 접근하거나 Service 간 순환 의존을 만들지 않는다.
- `global/`에는 여러 기능에 공통인 설정과 예외 처리만 둔다. 프로필 전용 검증과 예외는 `profile/` 안에 둔다.
- 테스트는 `src/test/java/` 아래에 대상 패키지를 따라 배치한다. 예를 들어 업무 규칙은 `profile/service/ProfileServiceTest.java`, 응답 계약은 `profile/controller/ProfileControllerTest.java`에서 검증한다.

[쿵로그 기록 흐름과 참조 구현 기준](../architecture/README.md)을 확인한다. 패키지 예시는 [Spring Boot 코드 구조 가이드](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html)를 참고한 팀 설계다.

기능 루트의 Docs/는 [개발 의도와 구현 기록 양식](feature-docs.md)에 따라 관리한다.

## 쿵로그 구현과 검증

- [인증과 백업 정책](../policies/storage.md)에 맞춰 기록 메모를 포함하는 백업 DTO를 관리한다. 털어놓기 글, 마이크 원본, PDF와 신청인 정보는 백업 요청에 포함하지 않는다.
- 소유 계정은 인증 정보로 판단한다. 중복 전송, 순서가 바뀐 수정, 삭제 후 지연된 업로드, 다른 계정의 접근, 탈퇴 처리를 테스트한다. 실패 로그에 자유 입력 본문을 남기지 않는다.
- 백업 요청과 삭제 응답의 예시를 명세에 기록한다. MVP 최소 복원 조회는 인증된 계정의 미삭제 백업만 제공한다. 다른 계정·폐기 세션의 접근을 거부하고 DB 파일·키는 취급하지 않는다.

## 검증

[API First 절차](api.md)에 따라 OpenAPI 초안을 작성하고 FE와 합의한 뒤 Spring을 구현한다. Controller 테스트에서 상태 코드와 응답 본문을 명세에 대조한다. [환경 기록표](../architecture/README.md#환경-기록표)에 따라 JDK 21과 Gradle Wrapper를 사용한다.

| 환경 | 명령 |
| --- | --- |
| Spring · Gradle Wrapper | `.\gradlew.bat test` |
