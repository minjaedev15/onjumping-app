# 온점핑 (On점핑) 안드로이드 앱

`https://onjumping.vercel.app` 을 그대로 띄우는 안드로이드 웹뷰 앱입니다.
출석·공지·자동 출석은 웹앱이 처리하고, 이 앱은 그 화면을 폰에서 앱처럼 열어 줍니다.

| 항목 | 값 |
| --- | --- |
| 패키지 | `com.minjae.onjumping` |
| 대상 URL | `https://onjumping.vercel.app` |
| 최소 지원 | Android 7.0 (API 24) |
| 대상 SDK | 35 |
| 언어 | Kotlin + Gradle (Kotlin DSL) |
| 앱 이름 | 온점핑 |
| 버전 | 1.1 (versionCode 2) |

## APK 받기

> 웹앱이 PWA(홈 화면 설치)를 지원하므로, 폰에서는 브라우저의 **앱 다운로드 → 앱 설치하기 (PWA)** 로 설치하는 쪽이 더 간단합니다. 이 APK는 예전에 설치한 사용자를 위한 웹뷰 앱입니다.

- 최신 빌드: **https://github.com/minjaedev15/onjumping-app/releases/tag/latest-apk** → `app-debug.apk` 내려받아 설치
- Actions 실행 기록의 아티팩트(`onjumping-debug-apk`)에서도 받을 수 있습니다.

> 디버그 서명 APK입니다. 설치할 때 "출처를 알 수 없는 앱" 허용이 필요할 수 있습니다.

## 기능

- **웹뷰**: JavaScript, DOM Storage, 데이터베이스, 쿠키/세션 유지(`CookieManager` + `flush()`), 서드파티 쿠키 허용 → 로그인이 앱을 다시 열어도 유지됩니다.
- **세로 스크롤·입력**: 화면 회전 시 웹뷰를 다시 만들지 않고(`configChanges`) 상태를 `saveState`/`restoreState` 로 보존, 키보드는 `adjustResize`.
- **뒤로가기**: 웹뷰 히스토리를 먼저 따라가고(`canGoBack()`), 첫 화면에서는 "앱을 종료할까요?" 확인 후 종료.
- **당겨서 새로고침**: `SwipeRefreshLayout` + 브랜드 색 인디케이터, 상단 3dp 로딩 진행바.
- **오프라인/오류 화면**: 메인 프레임 로드 실패 시 안내 화면과 `다시 시도` 버튼.
- **파일 선택기**: 공지 이미지 `<input type="file" accept="image/*">` 를 누르면 `WebChromeClient.onShowFileChooser` 가 안드로이드 사진/파일 선택기를 열어, 웹뷰에서도 사진을 올릴 수 있습니다(`allowContentAccess` 허용).
- **외부 링크**: `tel:`, `mailto:`, 카카오톡 등 http(s) 가 아닌 링크는 해당 앱으로 넘기고, 다운로드 링크는 기본 브라우저로 엽니다.
- **디자인**: 상태바·내비게이션바 `#5865F2`, 배경 `#F3F5F9`, 타이틀바 없는 풀스크린. 앱 아이콘은 브랜드 색 + 체크 표시(적응형 아이콘 포함).
- 민감 정보(비밀번호·토큰·키)는 코드에 넣지 않았습니다. 로그인은 웹앱 화면에서 직접 합니다.

## 구조

```
app/src/main/
├── java/com/minjae/onjumping/MainActivity.kt   # 웹뷰 설정·뒤로가기·오류 화면
├── AndroidManifest.xml
└── res/
    ├── layout/activity_main.xml                # SwipeRefresh + WebView + 진행바 + 오류 화면
    ├── values/ (colors, strings, themes)
    ├── drawable/ic_launcher_foreground.xml, ic_offline.xml
    └── mipmap-*/                               # 런처 아이콘 (PNG + 적응형)
.github/workflows/build-apk.yml                 # 푸시 시 APK 자동 빌드·릴리스 업로드
docs/icon-512.png                               # 512px 앱 아이콘 원본
```

## 직접 빌드

JDK 17 과 Android SDK(compileSdk 35)가 필요합니다.

```bash
./gradlew assembleDebug
# 결과: app/build/outputs/apk/debug/app-debug.apk
```

Android Studio 로 열 때는 이 폴더를 프로젝트 루트로 열면 됩니다.

## 주소 바꾸기

`MainActivity.kt` 의 `startUrl` 한 곳만 바꾸면 됩니다.

## 릴리스 서명(선택)

지금은 GitHub Actions 가 디버그 APK를 만들어 `latest-apk` 릴리스에 올립니다.
정식 서명 APK가 필요하면 `app/build.gradle.kts` 에 `signingConfigs` 를 추가하고
키스토어와 비밀번호는 GitHub Secrets(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`)로 넣어 워크플로에서 복원하세요.
