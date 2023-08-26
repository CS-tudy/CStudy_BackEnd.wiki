## 블로그 정리
https://velog.io/@geon_km/AWS-EC2-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%EC%83%9D%EC%84%B1-%EB%B0%8F-%EA%B3%A0%EC%A0%95-IP%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%B0%B0%ED%8F%AC-Feat.-docker-compose


[문제점 및 이슈]

1. AWS에 배포를 하면서 기본 MySQL, Redis, MongoDB에 대한 수동의 설치

[원인 분석]

1. AWS의 DB를 사용하면 편하고 확장성이 좋지만 서버의 비용이 비싸기 때문에 설치하여 사용함
2. 서버에 설치하면서 수동으로 명령어를 입력을 해야된다.

[해결 방안]

1. Docker-compose를 통해 .env 파일에 프로퍼티를 저장하고 배포
2. Docker 의존성의 순서를 설정하여 db먼저 설치를 하고 jar 실행하게 만듬