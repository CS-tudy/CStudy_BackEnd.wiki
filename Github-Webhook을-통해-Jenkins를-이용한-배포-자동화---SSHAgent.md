## 블로그 정리
https://pos04167.tistory.com/195

[문제점 및 이슈]

1. 코드가 수정되면 반복적인 작업을 수행한다.
2. .gitignore을 통하여 등록되지 않는 application.yml을 전달할 수 없음

[원인 분석]

1. 코드를 리펙토링 하여 수동으로 설치의 불편함을 가지며 Github의 변경된 사항을 감지할 수 없고 Build 할 수 없다.
2. .gitignore을 통하여 등록되지 않는 application.yml 과 IDE 환경 변수로 저장한 특정 값을 변경을 할 수 없음.

[해결 방안]

1. 젠킨스 파이프라인을 통하여 PipeLine을 작성하여 Stage 단위로 반복적인 작업을 제거할 수 있다.
2. 코드의 리펙토링을 하면 젠킨스와 Git Webhook을 통하여 변경을 감지하여 Build를 한다.
3. application.yml 파일을 젠킨스의 Git 플러그인 또는 젠킨스 환경 변수에 등록하여 접근할 수 있다.