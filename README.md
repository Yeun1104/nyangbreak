# 🐱 냥브레이크 (NyangBreak)

정해 둔 앱을 오래 쓰면 고양이가 그 앱 위에 나타나 잠깐 쉬게 만드는 안드로이드 앱입니다.
PC 확장 프로그램 Cat Gatekeeper를 폰 환경에 맞게 옮겼습니다.

> 숭실대학교 모바일프로그래밍 팀 프로젝트

## 주요 기능

| 기능 | 설명 |
|---|---|
| 앱별 사용 시간 감시 | 감시할 앱을 고르고 앱마다 제한 시간을 정하면, 그 앱을 쓴 시간을 1초 단위로 누적합니다 |
| 고양이 휴식 화면 | 누적 시간이 제한에 닿으면 그 앱 위에만 고양이가 나타나 휴식이 시작됩니다 |
| 눌러서 보내기 | 설정에서 켜 두면 고양이를 3초 꾹 눌러 휴식을 끝낼 수 있습니다 |
| 5분 전 알림 | 고양이가 오기 5분 전에 알림을 보냅니다 |
| 일시정지 | 일시정지 중에는 시간을 세지 않습니다. 휴식 중에는 일시정지할 수 없습니다 |
| 사용 기록 | 오늘 사용 시간, 요일별 사용 시간, 앱별 사용 시간, 고양이 등장 횟수를 보여줍니다 |
| 고양이 선택 | 태비, 주황, 턱시도 고양이 중에서 고릅니다 |

## 동작 규칙

1. 감시할 앱의 사용 시간을 **앱마다 따로 누적**합니다. 다른 앱에 다녀와도 이어집니다.
2. 누적 시간이 제한에 닿으면 **그 앱 위에만** 고양이가 나타나고 휴식이 시작됩니다.
3. 휴식 중 그 앱에서 나가면 고양이는 숨고, 휴식 시간 안에 다시 들어오면 다시 나타납니다.
4. 휴식 시간이 끝나거나 고양이를 눌러 보내면 그 앱의 누적 시간은 **0부터 다시** 셉니다.
5. 화면이 꺼진 시간, 일시정지 중인 시간, 휴식 중인 시간은 사용 시간으로 세지 않습니다.

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 / 화면 | Kotlin 2.2, Jetpack Compose, Navigation Compose |
| 지원 버전 | Android 8.0 이상 (minSdk 26) |
| 앱 사용 감지 | UsageStatsManager (앱 전환 기록) |
| 고양이 화면 | WindowManager 오버레이, 애니메이션 WebP |
| 백그라운드 감시 | Foreground Service |
| 데이터 저장 | Room (사용 기록), SharedPreferences (설정) |
| 화면 ↔ 데이터 연결 | ViewModel, StateFlow, Coroutines |
| 감시 유지 | WorkManager, BootReceiver |
| 테스트 | JUnit 4, AndroidX Test |

## 프로젝트 구조

```
app/src/main/java/com/example/nb_frontend/
├─ MainActivity.kt
├─ frontend/ui/                화면 (Compose)
│   ├─ splash/                 시작 화면
│   ├─ permission/             권한 안내
│   ├─ home/                   홈: 남은 시간, 오늘 사용 시간, 일시정지
│   ├─ history/                기록: 요일별·앱별 사용 시간
│   ├─ settings/               설정, 추적할 앱과 앱별 제한 시간
│   ├─ overlay/BreakScreen.kt  고양이 휴식 화면 (등장 → 반복 → 퇴장)
│   ├─ navigation/             화면 이동, ViewModel 연결
│   ├─ components/, theme/     공통 컴포넌트, 색·글꼴
└─ backend/
    ├─ NyangBreakApp.kt        앱 시작: 알림 채널, 예약 작업, 휴식 화면 등록
    ├─ viewmodel/              화면에 상태를 StateFlow로 전달
    ├─ data/db/                Room: AppLimit, UsageSession, BreakEvent
    ├─ data/repository/        DB 접근, 통계 합산, 설치된 앱 목록
    ├─ data/settings/          설정값
    ├─ service/                1초마다 도는 감시 서비스
    ├─ tracking/               지금 화면에 떠 있는 앱 판별
    ├─ block/                  상태 전이 엔진, 다른 앱 위에 창 띄우기
    ├─ work/                   재부팅 후 재시작, 서비스 확인, 오래된 기록 정리
    └─ util/                   권한 확인, 날짜 처리
```

화면은 ViewModel만 통해 데이터를 받고, 감시 서비스가 1초마다 **현재 앱 판별 → 상태 전이 → 고양이 창 표시**를 실행합니다.
고양이 화면의 내용은 프론트가 `BreakScreenRegistry.register`로 등록하고, 백엔드는 그 화면을 다른 앱 위에 띄우기만 합니다.

## 데이터 모델

| 모델 | 의미 | 주요 값 |
|---|---|---|
| AppLimit | 감시할 앱과 제한 | 패키지명, 앱 이름, 제한 시간(분), 현재 누적 시간, 사용 여부 |
| UsageSession | 감시 앱을 한 번 열고 나갈 때까지의 사용 기록 | 시작·종료 시각, 사용 시간, 날짜 |
| BreakEvent | 고양이 휴식 기록 | 시작·종료 시각, 종료 이유(시간 끝 / 눌러서 보냄), 날짜 |

## 실행 방법

1. Android Studio에서 이 레포를 열고 Gradle Sync를 실행합니다.
2. 에뮬레이터는 **Play Store가 있는 기기 이미지**로 만들고, 테스트할 앱(예: YouTube)을 준비합니다.
3. 앱을 실행하고 권한 안내에 따라 아래 권한을 켭니다.
   - 사용 정보 접근 (설정 → 특별한 앱 접근 → 사용 정보 접근)
   - 다른 앱 위에 표시
   - 알림
4. 설정 → 추적할 앱에서 감시할 앱을 켜고 제한 시간을 고릅니다.
5. 그 앱을 제한 시간만큼 쓰면 고양이가 나타납니다.

빠르게 확인하려면 설정에서 연속사용 시간을 **1분**, 쉬는 시간을 **30초**로 두고 "추적 중인 모든 앱에 적용"을 누르세요.
5분 전 알림은 제한이 5분보다 길어야 울리므로 **6분**으로 확인합니다.

## 테스트

| 테스트 | 위치 | 실행 |
|---|---|---|
| 상태 전이 단위 테스트 (18개) | `app/src/test/.../backend/block/GatekeeperEngineTest.kt` | 파일 옆 ▶ 실행, 에뮬레이터 불필요 |
| 설치된 앱 목록 테스트 (7개) | `app/src/androidTest/.../backend/data/repository/InstalledAppsRepositoryTest.kt` | 에뮬레이터를 켠 상태에서 ▶ 실행 |

동작 로그는 Logcat에서 `MonitorService`, `ForegroundAppDetector` 태그로 볼 수 있습니다.

## 한계

- 사용자가 권한을 끄거나 앱을 강제 종료하면 감시할 수 없습니다.
- 일부 제조사 폰은 배터리 최적화로 감시 서비스를 종료할 수 있습니다.
- 고양이 애니메이션 파일이 커서 앱 용량이 큽니다.

## 협업 규칙

- 브랜치: `main`(배포) / `develop`(통합) / `feature/이름-기능`(개인 작업)
- 기능마다 `develop`으로 PR을 올리고 리뷰 후 머지합니다.
- `google-services.json` 같은 키 파일과 개인 IDE 설정(`.idea/`)은 올리지 않습니다.

## 팀

| 역할 | 담당 | GitHub |
|---|---|---|
| 프론트엔드 | 화면 디자인·구현, ViewModel 연결, 고양이 휴식 화면 | [@ilysb-kyb](https://github.com/ilysb-kyb) |
| 백엔드 | 상태 전이, 감시 서비스, 오버레이, Room DB, 통계, ViewModel | [@Yeun1104](https://github.com/Yeun1104) |
| 백엔드 보조 · 문서 | 설치된 앱 목록, PoC 검증, 보고서·발표 | [@junsoochoi](https://github.com/junsoochoi) |
