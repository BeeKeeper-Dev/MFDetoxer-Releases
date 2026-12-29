# MFDetoxer — Official Windows Releases

> **Safe, local-first, rule-based automatic file organizer for Windows 10 & 11 (x64).**  
> **안전한 로컬 전용 자동 파일 정리 프로그램 공식 배포 저장소입니다.**

이 저장소는 **MFDetoxer**의 공식 설치 파일(`Setup.exe`), 무설치 휴대용 패키지(`Portable.zip`), SHA-256 체크섬 및 앱 내 수동 업데이트 확인 채널을 제공하기 위한 **배포 전용 공개 저장소**입니다.

---

## 다운로드 (Download)

👉 **[최신 릴리즈 페이지 바로가기 (Latest Release)](https://github.com/BeeKeeper-Dev/MFDetoxer-Releases/releases/latest)**

- **설치형 (`MFDetoxer-Setup-vX.Y.Z-win-x64.exe`, 권장)**: 관리자 권한(UAC) 없이 일반 사용자 계정에 깔끔하게 설치되며 시작 메뉴 바로가기를 제공합니다. 업그레이드 시 기존 설정·규칙·작업 이력이 그대로 유지됩니다.
- **무설치형 (`MFDetoxer-vX.Y.Z-win-x64-portable.zip`)**: 압축을 풀고 `MFDetoxer.exe`를 바로 실행할 수 있습니다. (`.NET` 런타임 내장)

## 주요 특징 (Highlights)
- **100% 로컬 동작 (Local-First)**: 계정 로그인, 클라우드 업로드, 상시 외부 통신이 전혀 없습니다. *(업데이트 확인은 설정에서 버튼을 직접 눌렀을 때만 이 저장소의 최신 릴리즈를 조회합니다.)*
- **안전 제일 설계**: 덮어쓰기 금지(`AutoRename` 기본), Dry Run 사전 미리보기, SQLite WAL 작업 이력 & 안전 Undo, 다운로드 중/잠금/OneDrive 온라인 파일 보호.
- **강력한 노코드 규칙 엔진**: `AND / OR / NOT` 복합 조건, 정규식(`Regex`), 지연/예약 실행 트리거, 1-클릭 추천 프리셋, 규칙 테스트, JSON 규칙 백업·공유.
- **만료 파일 & 디스크 정리 어드바이저**: 감시 폴더 기준 만료·대용량 파일을 휴지통으로 안전하게 정리.
- **4개국어 실시간 전환**: 한국어 · English · 日本語 · 简体中文 지원.

## Windows SmartScreen 안내 & SHA-256 무결성 검증
개인 개발자가 서명 인증서 없이 빌드한 무료 배포본이므로 최초 1회 Windows SmartScreen 파란색 창이 뜰 수 있습니다. **`추가 정보(More info)` → `실행(Run anyway)`**을 눌러 실행하세요.

PowerShell에서 다운로드한 파일의 SHA-256 해시를 `.sha256` 파일과 비교해 무결성을 확인할 수 있습니다:
```powershell
Get-FileHash .\MFDetoxer-Setup-*.exe -Algorithm SHA256
```