## 클라이언트

클라이언트에서는 main branch에 push or PR을 만든 경우 github action이 구동됩니다. Action에서는 앱 빌드, 유닛 테스트, UI테스트를 작동시킵니다. 

## 서버

[서버](https://github.com/jja08111/HansungNotificationServer)에서는 매일 오전 8시에 학교 홈페이지를 스크래핑하여 스크래퍼가 제대로 작동하는 지 체크합니다. 만약 스크래핑에 실패한 경우 이슈를 등록합니다.