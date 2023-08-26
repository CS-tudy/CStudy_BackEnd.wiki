
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/94c74831-ee40-4b16-88e1-9c0567c18a5e)


[문제점 및 이슈]

1. FE & BE 테스트를 진행하면서 공통된 오류를 공유하는데 문제가 발생
2. AWS EC2에 접속해 log 파일을 보는 방식이 번거로워서 에러 사항을 확인하고 공유하기 어려움

[원인 분석]

1. Logging 방식에 대하여 중요성을 모름
2. 로깅 설정을 하지 않음

[해결 방안]
1. Slack Webhook API를 활용하여 에러 로그를 쉽게 확인이 가능하다.
2. Logbck 설정을 Rolling File Appender로 구성하여 일자별로 생성되게 설정함.