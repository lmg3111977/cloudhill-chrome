# 배포 순서

이 저장소는 구름언덕 마을의 Windows 배포 파일과 사용 설명서를 제공합니다. 내려받을 때는 [최신 릴리스](https://github.com/lmg3111977/cloudhill-chrome/releases/latest)의 파일을 사용하세요.

## 배포 전에 확인하는 내용

1. **구성 확인** · 라이브 새 탭과 Windows 설치 도우미를 구분합니다. 1.6.0은 전환 기능을 새 탭에 포함합니다. EXE는 스토어 링크만 엽니다. Chrome 웹 스토어 심사와 GitHub 릴리스는 따로 진행됩니다.
2. **설치 검사** · 새 탭 ZIP을 임시 폴더에 풉니다. 개인 프로필 대신 새 Chrome 프로필에서 주간 테마 보관, 달빛 등록, 적용, 취소, 재적용을 검사합니다.
3. **사용 안내 갱신** · 실제 배포판의 화면과 원본 픽셀 그림으로 설치 단계와 설정 효과를 설명합니다. 저장소 첫 화면과 GitHub Pages의 설명을 함께 갱신합니다.
4. **릴리스 준비** · 설치 EXE, 새 탭 ZIP과 SHA256SUMS.txt를 GitHub Releases 초안에 올리고 각 해시를 대조합니다.
5. **게시 확인** · 릴리스를 공개하고 로그인 없이 파일을 내려받아 해시를 다시 확인합니다. GitHub Pages의 그림과 다운로드 주소도 확인합니다.

## 다운로드 무결성 확인

다운로드 폴더에서 PowerShell을 열고 받은 파일에 해당하는 줄을 실행합니다.

```powershell
Get-FileHash .\Cloudhill-Setup.exe -Algorithm SHA256
Get-FileHash .\Cloudhill-Live.zip -Algorithm SHA256
```

결과가 같은 릴리스의 SHA256SUMS.txt와 다르면 실행하지 마세요. 체크섬은 파일의 일치 여부를 확인합니다. Windows 게시자 서명은 별도이며 이번 도우미에는 서명이 없습니다.

[설치부터 삭제까지 돌아가기](https://lmg3111977.github.io/cloudhill-chrome/)
