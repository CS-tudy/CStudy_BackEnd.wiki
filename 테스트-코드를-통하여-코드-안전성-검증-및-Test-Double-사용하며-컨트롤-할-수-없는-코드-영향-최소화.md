## 블로그 정리
- https://velog.io/@geon_km/Spring-boot-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%BD%94%EB%93%9C-%EC%9E%91%EC%84%B1-Test-Double-%EC%82%AC%EC%9A%A9%EC%97%90-%EB%94%B0%EB%A5%B8-%EC%BB%A8%ED%8A%B8%EB%A1%A4-%ED%95%A0-%EC%88%98-%EC%97%86%EB%8A%94-%EC%BD%94%EB%93%9C-%EC%B5%9C%EC%86%8C%ED%99%94

- https://pos04167.tistory.com/190

- https://pos04167.tistory.com/158

[ 결론 ] 
1. Service를 Mock으로 테스트를 하면 Repository를 변경하면 여러 개의 오류가 반환한다. ( 강하게 의존을 한다.)
2. 이 문제를 해결하기 위해서는 DAO 즉 Repository의 테스트 코드를 검증하고 Service를 Classic 방식을 통해 테스트를 한다.
3. Controller의 테스트는 HTTP 요청, 검증에서 책임, 주요 관심사를 분리하여 요청,검증을 분리


[문제점 및 이슈]

1. Layer에 따른 테스트 테스트의 속도 일관성을 생각하면 Mockist와 실제 의존하는 서비스를 직접 테스트 하는 Classicist의 결정에 어려움이 있음.
2. Service Layer 메서드 내부에서 LocalDateTime.now()이 호출되는 경우 호출 시점에 따라 테스트 결과가 달라짐.
3. 리펙토링을 하며 의존하는 부분에 사이드 이펙트를 감지하기 힘들어 서버 에러 발생

[원인 분석]

1. 모든 Layer에 Mock을 통해 빠른 테스트와 일관성을 보장을 할 수 있지만 Mock 오버헤드로 오히려 비즈니스 로직을 처리하는 시간보다 Mocking을 하는데 시간이 더 발생할 수 있다고 생각
2. JWT와 경기에 대한 시간을 테스트를 하였을 때 시간에 따라 결과가 변경이 되어 테스트의 일관성을 보장할 수 없음
3. 테스트 코드의 부족으로 사이드 이펙트를 감지할 수 있는 부분이 적음.

[해결 방안]

1. 일반적인 Service Layer에 Classicist 방식으로 실제 비즈니스 로직을 테스트를 하며 , Controller 부분에 Mock을 통하여 테스트를 하여 코드의 안전성 검증
2. LocalDateTime.now()를 Controller에서 호출하고 Service에는 변수로 넘겨주는 방식으로 변경.