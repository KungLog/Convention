# FE · Flutter

[SDK와 패키지 버전표](../architecture/flutter-stack.md) · [선정 근거](../decisions/ADR-008-flutter-stack.md) · [측정 PoC 설계안](../poc/noise-measurement.md)

- Dart 파일은 `lower_snake_case.dart`, 타입은 `UpperCamelCase`, 변수와 함수는 `lowerCamelCase`로 작성한다.
- 위젯은 표시와 입력을 담당한다. 상태 전환과 네트워크 호출은 아래 ViewModel과 데이터 계층으로 분리한다. `build()`에서 매번 요청을 시작하지 않는다.
- 로딩, 성공, 빈 결과, 실패 상태를 구분한다. 쓰기 요청은 중복 실행을 방지하고 실패 시 화면 상태를 복구한다.
- 합의한 JSON 예시로 역직렬화와 상태 전환을 테스트한다. 화면 변경 시 주요 사용자 동작을 위젯 테스트로 확인하고 재현 절차를 남긴다.

## 기능별 폴더와 MVVM

기능 우선 구조(Feature-First)를 사용한다. 기능마다 화면 계층(`presentation/`)과 데이터 계층(`data/`)을 분리하고, 화면 계층은 MVVM의 View와 ViewModel로 나눈다. 경로는 Flutter 앱 루트 기준이다.

```text
lib/
├── main.dart
├── app/
│   ├── app.dart
│   ├── router/
│   └── theme/
├── core/
│   ├── network/
│   └── error/
├── shared/
│   └── widgets/
└── features/
    ├── profile/
    │   ├── Docs/
    │   ├── data/
    │   │   ├── models/profile.dart
    │   │   ├── services/profile_api_service.dart
    │   │   └── repositories/profile_repository.dart
    │   └── presentation/
    │       ├── screens/profile_screen.dart
    │       ├── widgets/profile_form.dart
    │       └── viewmodels/profile_view_model.dart
    └── auth/
```

### 파일을 나누는 기준

- **Screen(View)**은 화면을 조립하고 상태를 구독한다. 저장 버튼은 ViewModel의 메서드를 호출한다. 화면에서 HTTP 요청이나 JSON 변환을 직접 수행하지 않는다.
- **Widget**은 별도 역할이 있는 폼, 카드, 목록 항목 또는 반복되는 UI를 분리할 때 만든다. 짧은 일회성 레이아웃은 화면 안에 둔다. 예를 들어 `ProfileForm`은 입력값과 저장 콜백을 받아 사용한다.
- **ViewModel**은 화면 상태와 사용자 동작을 관리한다. Repository를 호출하고 결과를 상태에 반영한다. 위젯과 `BuildContext`를 보관하지 않는다.
- **Repository**는 앱에서 사용할 모델을 반환하고 데이터 출처와 캐시 정책을 관리한다. **ApiService**는 Spring API와의 HTTP 통신과 응답 해석을 담당한다. 데이터 계층에서 화면 계층을 참조하지 않는다.
- 한 기능에서만 쓰는 위젯은 그 기능의 `presentation/widgets/`에 둔다. 서로 다른 기능에서 같은 책임과 모양으로 재사용하면 `shared/widgets/`로 옮긴다. 공통 위젯은 기능 전용 ViewModel에 의존하지 않고 값과 콜백을 받는다.
- `app/`은 앱 조립·라우팅·테마, `core/`는 공통 통신·오류 처리에 사용한다. 다른 기능의 화면 내부 구현을 가져다 쓰지 않는다.
- 여러 ViewModel에서 업무 규칙이 반복되거나 복잡해지면 해당 기능에 한해 `domain/usecases/` 분리를 검토한다. 도입 절차는 [공통 규칙 02](common.md)를 따른다.

### Riverpod 사용 기준

상태 관리와 의존성 주입에는 `flutter_riverpod`을 사용한다. 초기에는 코드 생성 없이 직접 선언한다. 같은 역할에 다른 상태 관리 패키지나 기존 방식의 `StateNotifierProvider`, `ChangeNotifierProvider`를 새로 도입하지 않는다.

| 필요한 동작 | 선택 | 예시 |
| --- | --- | --- |
| 위젯 내부에서만 잠깐 유지 | `setState` | 비밀번호 표시 여부 |
| 객체를 생성하고 다른 객체에 제공 | `Provider` | ApiService, Repository |
| 읽기 전용 비동기 조회 | `FutureProvider` | 공지 상세 조회 |
| 동기 상태 변경 | `NotifierProvider` + `Notifier` | 여러 위젯이 공유하는 필터 |
| 비동기 조회와 변경 | `AsyncNotifierProvider` + `AsyncNotifier` | 프로필 조회와 수정 |
| 실시간 데이터 구독 | `StreamProvider` | 새 메시지 수신 |

- Provider는 제공하는 타입과 같은 파일에 선언한다. 예를 들어 `profileViewModelProvider`와 `ProfileViewModel`은 `profile_view_model.dart`에 둔다. 단순 조회는 `presentation/viewmodels/`의 조회용 Provider만으로 처리할 수 있다.
- 화면은 `ref.watch`로 상태를 구독하고, 버튼 이벤트에서는 `ref.read(profileViewModelProvider.notifier).save(...)`처럼 동작을 요청한다. ViewModel과 별도의 Notifier에 동일한 상태를 중복 보관하지 않는다.
- 비동기 결과는 `AsyncValue`로 표현한다. 최초 로딩과 저장 중을 구분하고, 저장 실패 시 기존 데이터와 사용자의 입력을 유지한다. 빈 목록은 성공한 결과로 처리한다.
- 기능을 설계할 때 상태가 화면을 떠난 후에도 필요한지 명시한다. 앱 재실행 후 복원이 필요하면 저장 위치와 복원 시점을 별도로 정한다.
- 테스트는 `test/features/profile/`처럼 `lib/` 구조를 따른다. ViewModel 테스트는 Repository를 가짜 구현으로 교체하고, 위젯 테스트는 화면 표시와 사용자 입력을 확인한다.

[쿵로그 기록 흐름과 참조 구현 기준](../architecture/README.md) · [Flutter 아키텍처 가이드](https://docs.flutter.dev/app-architecture/guide) · [Riverpod Provider 문서](https://riverpod.dev/docs/concepts2/providers)

## 12 · 공통 UI와 디자인 시스템

- 화면 구현 전에 기존 테마, 공통 위젯과 디자인 명세를 확인한다. 색상, 글꼴, 간격, 모서리 반경은 기존 공통 값과 스타일을 사용한다.
- 같은 역할의 버튼, 입력창, 로딩·빈 화면·오류 표시는 공통 컴포넌트를 우선 사용한다. 새 공통 스타일이 필요하면 적용 화면과 기존 화면에 미치는 영향을 공유하고 합의한다.
- 공통 위젯 수정 시 해당 위젯을 사용하는 다른 화면도 확인한다. PR에 변경 전후 화면과 검증한 상태를 남긴다.

기능 루트의 Docs/는 [개발 의도와 구현 기록 양식](feature-docs.md)에 따라 관리한다.

## 쿵로그 구현과 검증

- [기능별 화면 목록](../policies/screens.md)의 해당 ID와 Figma 차이를 기능 Docs에 적는다. 동일한 화면의 상태 변화는 기존 위젯을 활용한다.
- 마이크·타이머·Stream은 측정 세션 하나가 관리하고 중단·종료 및 화면 해제 시 정리한다. 시작 실패, 중복 콜백, 전화와 앱 전환을 검증한다. 백그라운드 수집이나 원본 녹음을 추가하지 않는다.
- [측정과 판정](../policies/measurement.md)은 가짜 입력으로 시간·판정 경계를 테스트하고, 실제 기기에서 측정 가능성과 중단 동작을 먼저 검증한다. 기기·OS·비교 조건·편차·한계를 기록한다.
- [기기 저장과 백업](../policies/storage.md)은 로그인 후 오프라인 재실행, 저장 실패, 백업 끄기 취소·확정, 재연결과 계정 전환을 확인한다. [PDF](../policies/incident-log.md)는 여러 쪽 미리보기와 출력 일치 여부를 검증한다.

## 검증

[API First 절차](api.md)에 따라 구현 전 OpenAPI 예시를 검토한다. Prism에서 확인한 JSON 변환과 화면 상태를 실제 Spring 서버에서도 다시 검증한다.

| 환경 | 명령 |
| --- | --- |
| Flutter | `dart format --output=none --set-exit-if-changed lib test` → `flutter analyze` → `flutter test` |

## v1.9 · 결과 표시와 복원 상태

[참고 판정](../policies/measurement.md)은 상대 방식과 음압 방식을 구분하고 참고 안내를 표시한다. [최소 복원](../policies/storage.md)은 같은 계정의 빈 DB에만 제공한다. 백업 없음·실패·완료를 구분하며 재시도해도 중복으로 저장하지 않는다.
