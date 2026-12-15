# 생산량·생산비중 추이 계산기 PWA

GitHub Pages로 배포하면 HTTPS 환경에서 브라우저의 설치 메뉴를 통해 PWA로 설치할 수 있습니다.

## 배포

1. 이 폴더의 파일을 GitHub 저장소 루트에 업로드합니다.
2. 저장소의 **Settings → Pages**에서 배포 소스를 `Deploy from a branch`로 설정합니다.
3. 브랜치는 `main`, 폴더는 `/ (root)`로 선택합니다.
4. 발급된 HTTPS 주소를 Chrome 또는 Edge에서 열고 주소창의 설치 아이콘을 선택합니다.

브라우저 보안 정책상 `file://`로 직접 여는 경우에는 서비스 워커와 설치 기능이 작동하지 않습니다. GitHub Pages 또는 localhost처럼 HTTPS/개발용 보안 컨텍스트에서 사용해야 합니다.
