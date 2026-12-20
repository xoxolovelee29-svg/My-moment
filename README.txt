MY MOMENT - 시간순 일기장

파일 구성
- index.html: 앱 화면과 기능
- manifest.json: 홈 화면 설치 정보
- sw.js: 오프라인 캐시
- icon.svg: 앱 아이콘

GitHub Pages 게시 방법
1. GitHub에서 New repository를 눌러 my-moment 저장소 생성
2. 이 폴더 안의 파일 4개를 저장소 최상위(root)에 업로드
3. 저장소 Settings > Pages > Build and deployment > Deploy from a branch
4. Branch: main / Folder: /(root) 선택 후 Save
5. 잠시 기다린 뒤 표시되는 사이트 주소 접속
6. Android Chrome 메뉴 > 앱 설치 또는 홈 화면에 추가

주의: GitHub Pages 사이트는 인터넷에 공개됩니다. 앱에 입력한 일기 내용은 서버로 전송하지 않고 해당 기기 브라우저의 localStorage에 저장합니다. 브라우저 데이터 삭제 시 사라질 수 있으니 설정에서 정기적으로 백업하세요. 다른 기기와 자동 동기화되지는 않습니다.
