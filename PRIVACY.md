# Sakshi 개인정보 처리방침

시행일: 2026-12-01

Sakshi(맥 메뉴 막대 앱)는 맥 화면과 앱 소리를 녹화합니다. Sakshi는 **개인정보를 수집하지 않고, 어떤 데이터도 기기 밖으로 보내지 않습니다.**

## 다루는 데이터와 저장 위치
| 데이터 | 쓰는 곳 | 저장 위치 | 밖으로 보냄 |
|---|---|---|---|
| 화면 영상 (「화면 및 시스템 오디오 기록」 권한) | 사용자가 녹화를 시작한 동안만, 고른 화면 · 창 · 영역 | 사용자가 정한 저장 위치(기본 동영상 › Sakshi)의 녹화 파일 | 아니요 |
| 앱 소리 (출력 장치로 나가는 소리, 같은 권한) | 녹화 파일의 소리 트랙. **마이크는 쓰지 않습니다** | 같은 녹화 파일 | 아니요 |
| 출력 장치 이름 · 열린 앱과 창 이름 | 녹음 장치 목록, 녹화할 창 고르기 | 저장하지 않음(고른 장치 이름만 앱 설정에) | 아니요 |
| 설정(단축키 · 소리 · 형식 · 저장 위치 · 화면) | 사용자가 정한 대로 동작 | 이 Mac의 앱 설정 | 아니요 |
| 로그(앱 · 업데이트 · 설정 변경 · 녹화) | 문제를 찾을 때. 녹화 내용 · 비밀 값은 남기지 않음(방식 · 크기 · 파일 경로 · 오류 같은 기록만) | 이 Mac의 앱 로그 폴더 | 아니요 (사용자가 「로그 내보내기…」로 직접 저장한 zip만, 사용자가 고른 곳에) |

- 분석 도구 · 광고 · 오류 보고 · 원격 설정이 없습니다. 데이터를 팔거나 다른 사람에게 주지 않습니다.
- App Store판은 네트워크에 연결하지 않습니다. 업데이트는 App Store가 합니다.
- 직접 내려받는 판(GitHub)은 새 버전을 확인할 때만 이 저장소의 `appcast.xml`을 읽습니다(GitHub 서버에 일반 웹 요청이 가며, 앱이 개인정보를 붙여 보내지 않습니다).
- 녹화 파일은 사용자의 것이며 Sakshi가 지우지 않습니다. 앱을 지우면 설정과 로그도 지울 수 있고, 설정 › 로그 › 「로그 초기화…」로 언제든 로그를 지울 수 있습니다.

문의: https://github.com/d2ntr5/sakshi-releases/issues

---

# Sakshi Privacy Policy

Effective: 2026-12-01

Sakshi (a Mac menu bar app) records your Mac's screen and app audio. **Sakshi collects no personal data and sends no data off your Mac.**

- With Screen & System Audio Recording permission, Sakshi captures the screen, window or area you choose, and the sound your apps play to an output device, only while you are recording. It never uses the microphone.
- Recordings are saved only to the folder you choose (Movies › Sakshi by default). Output device names and the names of open apps and windows are used only to let you choose what to record.
- Settings are stored only in the app's settings on this Mac. Logs stay in the app's log folder on this Mac and contain no recorded content or secrets; they leave the Mac only if you export them yourself with “Export Logs…”, to a place you choose.
- No analytics, advertising, error reporting or remote configuration. No data is sold or transferred.
- The App Store version makes no network connections; the App Store updates it. The version downloaded from GitHub reads this repository's `appcast.xml` only to check for new versions (a plain web request to GitHub; the app adds no personal data).

Contact: https://github.com/d2ntr5/sakshi-releases/issues
