# MsDesk
MsDesk - PC and Android Remote Control

## Android 테스트 버전
Windows용과 같은 네이비·블루 카드형 Android 런처입니다. 원격제어 엔진은 공식 RustDesk (별도 설치)이며, MsDesk 자체는 화면을 캡처하거나 원격 입력을 주입하지 않습니다. 기기 ID는 직접 등록합니다. 접속 요청 승인, Android 접근성 및 화면 공유 권한은 기기 소유자가 직접 허용해야 합니다.

- [GitHub Actions](https://github.com/csm560200-mscsm5537/MsDesk/actions)
- [테스트 릴리스 목록](https://github.com/csm560200-mscsm5537/MsDesk/releases)
- [RustDesk 공식 Android 사용법](https://rustdesk.com/docs/ko/client/android/)

테스트 APK는 debug 서명이며 정식 서명 및 실기기 검증 전입니다. CI 빌드 성공 및 릴리스 생성 전에는 다운로드 파일이 없습니다. 기존 설치본과 서명이 달라 업데이트 설치가 되지 않을 수 있습니다. 공식 RustDesk의 이름과 내부 UI는 변경하지 않습니다.
