# 월급날 초간단 가계부 (GitHub Pages + Google Apps Script)

월급날 고정지출 정산, 저축 출금 관리, 월별 수입·지출 이력 그래프를 제공하고 Google Apps Script를 통해 내 Google Drive(`payday_budget_data.json`)에 자동 저장하는 개인용 웹앱입니다.

## 1. Google Apps Script 배포 (약 3분)
1. Google Drive에서 **새로 만들기 → 더보기 → Google Apps Script**를 엽니다.
2. 편집기에 있는 기본 코드를 지우고 이 폴더의 `Code.gs` 내용을 그대로 붙여넣습니다.
3. 2번째 줄의 `SECRET_PIN = '1234'`를 본인이 쓸 비밀번호로 바꾼 뒤 저장(Ctrl+S)합니다.
4. 우측 상단 **배포 → 새 배포**를 클릭합니다.
   - 유형 선택: **웹 앱**
   - 다음 사용자 권한으로 실행: **나**
   - 액세스 권한이 있는 사용자: **모든 사용자**
5. **배포**를 누르고 권한 승인 화면이 나오면 `고급 → 안전하지 않은 페이지로 이동`을 눌러 본인 드라이브 접근을 허용합니다.
6. 발급된 **웹 앱 URL**(`https://script.google.com/macros/s/.../exec`)을 복사합니다.

## 2. GitHub Pages 배포 (약 2분)
1. GitHub에서 새 저장소(예: `my-budget`)를 만듭니다 (Public 권장).
2. `index.html`, `manifest.json`, `icon.svg` 파일을 저장소 최상단에 올립니다. (`Code.gs`는 올리지 않아도 됩니다.)
   - *팁:* `index.html` 상단의 `PRESET_APPS_SCRIPT_URL`과 `PRESET_APPS_SCRIPT_PIN`에 미리 값을 넣어두면 새 기기에서 열 때마다 입력하지 않아도 바로 연결됩니다.
3. 저장소 **Settings → Pages**에서 Branch를 `main`, 폴더를 `/ (root)`로 선택 후 **Save**를 누릅니다.

## 3. 앱 연결 및 스마트폰 설치
- 생성된 GitHub Pages 주소(`https://내아이디.github.io/my-budget/`)를 열고 우측 상단 **Drive** 버튼 → 웹 앱 URL과 PIN 입력 → **연결하고 드라이브 동기화 시작** 클릭
- 스마트폰 홈 화면 설치: 아이폰(Safari) **공유 → 홈 화면에 추가**, 안드로이드(Chrome) **메뉴 → 앱 설치**
