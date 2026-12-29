# 쿵로그 Flutter 기술 스택

[ADR-008](../decisions/ADR-008-flutter-stack.md)에서 승인한 v1.6 기준이다. 아래 버전은 최초 구현에 적용할 값이다. 전체 의존성 해결, 네이티브 빌드와 실기기 검증은 아직 진행하지 않았다.

## 개발 환경

| 구분 | 기준 | 확인 방법 |
| --- | --- | --- |
| 공통 | Flutter 3.50.4 Stable · 번들 Dart 3.14.4 | [SDK 아카이브](https://docs.flutter.dev/install/archive)와 `flutter --version`, `dart --version` 대조 |
| Android | 최소 API 24(Android 7.0), compileSdk 36, targetSdk 36 | [Flutter 3.50.4 템플릿](https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_tools/lib/src/android/gradle_utils.dart)과 생성된 설정 비교 |
| Android 빌드 | JDK 21 · Gradle Wrapper 9.5.0 · AGP 9.3.1 · Kotlin Gradle Plugin 템플릿 값 2.4.20 | Flutter 기본 구성을 유지한다. 서버의 Gradle 9.9.4와 독립적으로 관리한다. |
| iOS | 최소 15.0 · Mac에서 Xcode 26 이상 권장 | [지원 범위](https://docs.flutter.dev/reference/supported-platforms)와 실제 macOS·Xcode·단말 조합을 확인한다. |
| iOS 패키지 | Swift Package Manager 기본, 필요 시 CocoaPods 1.16.2 이상 권장 | [Flutter의 혼합 구성 안내](https://docs.flutter.dev/packages-and-plugins/swift-package-manager/for-app-developers)에 따라 SQLCipher의 CocoaPods 연동을 확인한다. |

## 패키지와 사용 범위

기능을 시작할 때 필요한 직접 의존성부터 아래 버전으로 추가한다. SDK의 `flutter`와 `flutter_localizations`를 사용하고 `flutter_test`와 `integration_test`는 개발 의존성으로 둔다. 초기에는 코드 생성 없이 [기능별 MVVM과 Repository](../conventions/frontend.md)를 적용한다.

| 패키지 | 초기 버전 | 쿵로그 적용 |
| --- | --- | --- |
| [flutter_riverpod](https://pub.dev/packages/flutter_riverpod/versions/3.5.0) | 3.5.0 | 수동 Provider로 의존성과 상태를 관리한다. 측정 세션은 화면 갱신과 분리한다. |
| [go_router](https://pub.dev/packages/go_router/versions/18.2.1) | 18.2.1 | 로그인·약관·온보딩 단계에 맞게 이동한다. 오프라인 로그인 유지 상태를 구분한다. |
| [dio](https://pub.dev/packages/dio/versions/5.11.1) | 5.11.1 | ApiService에서 인증 헤더, 갱신 요청 중복 방지와 공통 오류 변환을 처리한다. 백업 재시도는 멱등성 정책을 따른다. |
| [sqflite_sqlcipher](https://pub.dev/packages/sqflite_sqlcipher/versions/3.4.1) | 3.4.1 | 계정마다 독립된 암호화 SQLite DB를 연다. iOS에서 일반 sqflite의 간접 의존성을 확인한다. |
| [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage/versions/11.2.0) | 11.2.0 | 리프레시 토큰과 DB 키를 분리해 보호한다. 키를 읽지 못하면 기존 DB를 보존한다. |
| [kakao_flutter_sdk_user](https://pub.dev/packages/kakao_flutter_sdk_user/versions/2.1.0) | 2.1.0 | Android와 iOS에서 카카오 로그인을 시작한다. Spring이 인증 결과를 검증한다. |
| [sign_in_with_apple](https://pub.dev/packages/sign_in_with_apple/versions/8.2.0) | 8.2.0 | 쿵로그는 iOS에서만 Apple 로그인 진입점을 제공한다. |
| [record](https://pub.dev/packages/record/versions/7.2.0) | 7.2.0 | 조건부. 마이크 권한 확인과 PCM 스트림 수집에 사용하고 녹음 파일을 만들지 않는다. |
| [audio_session](https://pub.dev/packages/audio_session/versions/0.2.4) | 0.2.4 | 조건부. 오디오 세션 설정과 중단 이벤트를 측정 세션에 전달한다. |
| [wakelock_plus](https://pub.dev/packages/wakelock_plus/versions/1.8.2) | 1.8.2 | 조건부. 측정 중 화면 자동 꺼짐을 막고 정상·중단·오류 종료 시 해제한다. |
| [pdf](https://pub.dev/packages/pdf/versions/3.14.0) | 3.14.0 | 기기에서 한글과 여러 페이지가 포함된 발생일지 한 파일을 생성한다. |
| [printing](https://pub.dev/packages/printing/versions/6.0.0) | 6.0.0 | 같은 PDF를 미리보기·인쇄·공유에 사용한다. |
| [intl](https://pub.dev/packages/intl/versions/0.20.3) | 0.20.3 | 기록 시각과 수치를 표시한다. 표시용 반올림을 판정 전에 적용하지 않는다. |
| [uuid](https://pub.dev/packages/uuid/versions/4.7.0) | 4.7.0 | 오프라인에서 기록 ID를 발급한다. 같은 기록을 재전송할 때 기존 ID를 유지한다. |
| [path_provider](https://pub.dev/packages/path_provider/versions/2.1.7) | 2.1.7 | 기기 내부 DB와 임시 출력 파일에 필요한 경로를 구한다. |
| [flutter_svg](https://pub.dev/packages/flutter_svg/versions/2.6.0) | 2.6.0 | 디자인에서 전달받은 SVG 에셋을 표시한다. |
| [mocktail](https://pub.dev/packages/mocktail/versions/1.0.5) | 1.0.5 | 개발 전용. Repository와 외부 서비스의 테스트 대역을 만든다. |
| [flutter_lints](https://pub.dev/packages/flutter_lints/versions/6.0.0) | 6.0.0 | 개발 전용. 정적 분석 규칙을 적용한다. |

### 버전 변경과 재현

- 앱 저장소에서 `pubspec.yaml`에 직접 의존성 버전을 명시한다. `flutter pub get`으로 해결한 `pubspec.lock`도 함께 관리한다. `flutter pub deps`로 간접 의존성과 네이티브 플러그인 버전을 확인한다.
- 충돌이 생기면 원인 패키지와 양쪽 플랫폼 영향을 기록한다. 새 의존성과 버전 변경은 [공통 규칙 03·15](../conventions/common.md)에 따라 검토하고 설정·잠금 파일·CI와 환경 기록을 함께 갱신한다.
- 측정용 세 패키지는 [측정 PoC](../poc/noise-measurement.md)의 양쪽 플랫폼 결과를 검토한 뒤 채택 여부를 확정한다. 패키지 선택만으로 실제 음압 정확도를 인정하지 않는다.

## Android와 iOS 검증

1. `flutter doctor -v`로 각 개발 장비의 도구를 확인한다. 앱에서 의존성 해결 후 [포맷·분석·테스트](../conventions/frontend.md#검증)를 실행한다. Android는 `flutter build apk --debug`, Mac에서는 `flutter build ios --no-codesign`으로 빌드하고 서명한 앱의 실기기 실행을 별도 확인한다.
2. **DB와 키** — Android는 [AndroidOptions](https://pub.dev/documentation/flutter_secure_storage/11.2.0/flutter_secure_storage/AndroidOptions/AndroidOptions.html)의 `resetOnError: false`를 명시한다. iOS는 기기 전용 `KeychainAccessibility.unlocked_this_device`를 사용한다. 잠금·키 접근 오류에서 자동 초기화가 없고 계정별 DB가 격리되는지 [키 관리 기준](../conventions/security.md)에 따라 검증한다.
3. **네이티브 연동** — Android에서는 16KB 페이지 환경에서 DB 생성과 재실행을 시험한다. iOS에서는 FMDB와 FMDB/SQLCipher 중복 연결을 확인한다. 양쪽에서 올바른 키로 저장·재조회하고 다른 키로 읽을 수 없는지 확인한다.
4. **인증과 통신** — [플랫폼별 로그인](../decisions/ADR-006-authentication.md)과 [기기 전환](../decisions/ADR-007-device-storage.md)의 확인·취소를 검증한다. [Prism과 실제 서버](../conventions/api.md) 결과를 분리하고 네트워크가 끊겨도 기기 저장을 계속할 수 있는지 확인한다.
5. **출력** — 한글 글꼴, 페이지 경계, 미리보기와 실제 내보낸 파일을 [발생일지 정책](../policies/incident-log.md)과 비교한다. 팀 이슈에는 기기·OS·빌드와 결과를 기록하고 실제 사용자 데이터는 제외한다.
