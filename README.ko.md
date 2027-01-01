# 말글 macOS (Malgeul for macOS)

[English README](README.md)

Mac 어디에서든 말하면 글로 바뀝니다 — 전사는 클라우드가 아니라 **본인 서버**가 합니다.

말글 macOS는 메뉴바에 상주하는 받아쓰기 클라이언트입니다. 전역 단축키를 누르거나 메뉴바 마이크를 클릭해 말하면, 전사된 텍스트가 커서 위치에 붙여 넣어집니다. 전사는 본인 컴퓨터에서 도는 말글 서버가 맡고, 접속은 본인의 [Tailscale](https://tailscale.com) 개인 네트워크를 통합니다. 개발자 서버도, 계정도, 분석 도구도 없습니다.

## 말글 구성

| 구성 요소 | 저장소 |
| --- | --- |
| 서버 | [malgeul-server](https://github.com/organist1004/malgeul-server) |
| Android 앱 | [malgeul](https://github.com/organist1004/malgeul) |
| iOS · iPadOS 앱 | [malgeul-ios](https://github.com/organist1004/malgeul-ios) |
| **macOS 앱 (이 저장소)** | [malgeul-macos](https://github.com/organist1004/malgeul-macos) |

## 다운로드

**[말글 v1.0.0 (Build 19) — Releases](https://github.com/organist1004/malgeul-macos/releases/tag/v1.0.0-macos)**

- Developer ID 서명과 Apple 공증을 마쳤습니다.
- 파일: `Malgeul_v1.0.0_macOS.zip` · SHA-256 `f202b8040d9bf76ab23b2d984cfdfc46db9beabccc54b85a2f13e9b25181d04b`
- 압축을 풀고 `Malgeul.app`을 응용 프로그램 폴더로 옮기세요.

## 필요 환경

- Apple Silicon Mac, macOS 14 이상
- 받아쓰기 동안 켜져 있는 [말글 서버](https://github.com/organist1004/malgeul-server) (이 Mac에서 함께 돌려도 됩니다) — 앱 혼자서는 전사하지 못합니다
- 이 Mac과 서버 컴퓨터 양쪽에 Tailscale 설치 + 같은 계정 로그인

## 동작 방식

1. 어디서든 전역 단축키(기본값 **Control+Shift+Space**)를 누르거나 메뉴바 마이크를 클릭합니다. 녹음이 시작되면 작은 플로팅 패널이 표시됩니다.
2. 말한 뒤 단축키를 다시 누르거나 패널을 클릭하면 녹음이 끝나고 전송됩니다.
3. 녹음은 Tailscale 네트워크를 통해 본인 서버로 전송되고, 서버가 그 자리에서 전사합니다.
4. 텍스트가 커서 위치에 붙여 넣어집니다 (손쉬운 사용 권한이 있을 때. 없으면 클립보드에 복사돼 직접 붙여 넣을 수 있습니다).

## 주요 기능

- 원스톱 받아쓰기: 녹음 → 전사 → 붙여넣기가 입력 중이던 앱을 떠나지 않고 끝납니다
- 서버와 공유되는 내 단어 — 어느 기기에서 등록해도 모든 기기에 적용됩니다
- 앱 안에 남는 전사 기록
- 진단 로그는 백그라운드에만 보관 — 보낼 때만 공유 시트·텔레그램 로그봇·이메일 중 골라 전송합니다
- 앱 내 릴리스 공지
- 시스템 언어를 따르는 영어·한국어 UI

## 소스 구성

- `Sources/` — 앱 소스 (Swift, AppKit)
- `Resources/` — 아이콘 세트, entitlements, 영어·한국어 문자열
- `build_app.command` — 소스에서 `Malgeul.app`을 조립합니다
- `README_설치안내.txt` — 설치 안내

직접 빌드해 배포하려면 본인의 Developer ID 인증서로 서명하고 공증을 거치세요.

## 개인정보

- 음성은 입력한 서버 주소로만, 본인 Tailscale 네트워크 안에서만 전송됩니다.
- 계정 없음, 분석 도구 없음, 외부 전사 서비스 없음.
- 전사 기록은 이 Mac에만 남습니다.

## 라이선스

MIT · Donationware. 말글은 무료로 쓸 수 있고 후원은 자발적입니다.
