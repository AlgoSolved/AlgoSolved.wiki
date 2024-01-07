# FrontEnd 문서

## 환경설정
- 포멧은 내부에 정의된 prettierc 를 따릅니다.
- 환경 변수는 .env 파일로 관리됩니다. 빌드 시점에 해당 파일을 복사해서 빌드가 가능합니다.


## Error 처리

Error 처리로는 axios, api, render 3가지 단계가 존재합니다.

axios의 경우, 서버로 요청을 보냈을 때 네트워크 이슈 등으로 연결이 제대로 안된 경우 interceptor를 통해 클라이언트에 알려줍니다.