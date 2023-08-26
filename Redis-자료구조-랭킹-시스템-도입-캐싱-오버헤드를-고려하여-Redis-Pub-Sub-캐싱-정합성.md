## 블로그 정리
https://velog.io/@geon_km/Redis-Sorted-Set-%EB%9E%AD%ED%82%B9-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%BA%90%EC%8B%B1-%EC%98%A4%EB%B2%84%ED%97%A4%EB%93%9C%EB%A5%BC-%EA%B3%A0%EB%A0%A4%ED%95%9C-Redis-PubSub

[문제점 및 이슈]

1. CS;tudy는 다른 사람들과 경쟁을 통해 CS 학습의 재미와 동기부여를 주는 애플리케이션입니다. 다른 사람과 경쟁을 확인하고 더 높은 동기부여를 하기 위하여 랭킹 시스템을 도입
2. 랭킹에 대한 정보를 RDBMS로 하게 된다면 상대적으로 더 많은 리소스가 소비되기 때문에, 메모리 영역에서의 미들웨이인  **In-memory Database를 사용**하기로 결정했습니다.
3. 분산 환경에서 AWS ElastiCache에 동기적으로 캐싱 정합성을 맞추면 성능에 문제가 발생한다고 예상

[원인 분석]

1. 대표적인 기술로 Redis와 Memcached가 있는데, 각각의 기술에 대한 특징과 Development Side를 고려
2. 랭킹 시스템을 구현하기 위해서는 DB에 값을 저장하고 구현보다 Redis의 다양한 자료구조의 필요성을 느낌
3. 랭킹 정보를 Cache Aside 전략을 이용하여 캐싱을 하였을 때 문제를 풀때 마다 DB와 캐싱의 데이터의 정합성을 위하여 동기화를 진행을 해야되나 @Cacheevict를 사용하면 캐싱 오버헤드를 고민을 해야됨.

[해결 방안]

1. Redis의 다양한 자료구조 (Sorted Set)를 지원해주고 있으며 트랜잭션을 이용해 데이터의 정합성을 높일 수 있는 관점에서 Redis가 적합하다고 생각하여 선택을 하였습니다.
2. 분산환경에서 기존의 @Cacheevict 방식으로 캐싱 오버헤드를 Redis Pub/Sub 비동기 방식으로 Redis 캐싱 데이터 정합성을 맞춤