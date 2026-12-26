# HotProjects 배포 저장소

Claude 데스크톱 앱(Code)의 대화를 **그룹 → 프로젝트 → 대화**로 묶어 보여 주는 Windows 프로그램 **HotProjects**의 설치·업데이트 파일만 올리는 저장소입니다. 소스 코드는 공개하지 않습니다.

- Claude 창의 왼쪽에 붙어 함께 움직이고, 대화마다 작업 중·답변 필요·주의·완료를 알려 줍니다.
- 대화를 누르면 분할 보기로 옆 칸에 열립니다. 이미 떠 있는 대화면 그 칸으로 옮겨 가고, 떠 있는 대화는 짙은 노란색으로 보입니다.
- 순수 C17 / Win32로 만들었고 화면은 한국어입니다. Windows 10/11 x64용이며 Windows 11에서 확인했습니다.
- 개인이 만든 비공식 프로그램으로, Anthropic과 관련이 없습니다. Claude 앱이 업데이트되면 일부 기능이 멈출 수 있습니다.

## 설치

1. [최신 릴리스](https://github.com/sjdmlgla/HotProjects-releases/releases/latest)에서 `Setup_HotProjects.exe`를 내려받습니다.
2. 실행하면 `C:\HotUtility\HotProjects`(바꿀 수 있음)에 설치합니다. 관리자 권한은 필요하지 않습니다.
3. 제거는 Windows 설정 → 앱 → 설치된 앱 → HotProjects에서 합니다.

코드 서명을 하지 않은 파일이라 Windows가 "PC를 보호했습니다"라는 창을 띄울 수 있습니다. 아래의 검증값을 확인한 뒤 [추가 정보] → [실행]을 고르십시오.

## 업데이트

새 `Setup_HotProjects.exe`를 내려받아 실행하면 이미 설치된 것을 새 버전으로 바꿉니다. 그룹과 설정은 그대로 둡니다. HotProjects는 인터넷에 접속하지 않으므로 새 버전이 나온 것을 스스로 알려 주지는 않습니다.

## 검증값 확인

```
certutil -hashfile Setup_HotProjects.exe SHA256
```

결과가 릴리스의 `Setup_HotProjects.exe.sha256` 내용과 같아야 합니다.
