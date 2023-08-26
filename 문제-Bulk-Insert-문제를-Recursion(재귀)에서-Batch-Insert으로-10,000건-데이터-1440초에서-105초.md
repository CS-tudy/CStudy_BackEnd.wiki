
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/eac10cf4-dddc-46c9-aa1d-440011d36501)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/3b496270-3a33-4368-bae2-4793a8b4339a)


## 블로그 정리
https://velog.io/@geon_km/JPA-Batch-Insert%EB%A5%BC-%ED%86%B5%ED%95%98%EC%97%AC-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0-MySQL-JdbcTemplate

[문제점 및 이슈]

1. 기존의 문제 생성은 문제, 카테고리, 문제 번호 테이블에 데이터를 넣는다.
2. 이때 대량의 문제를 Bulk Insert를 JPA 재귀를 통하여 Insert를 하면 10,000건을 기준으로 1440초가 발생하여 성능적으로 큰 문제가 발생함
3. 성능을 향상을 시키기 위해 Batch Insert로 변경을 하였으나 정상적인 Bulk Insert가 되지 않음

[원인 분석]

1. 기존의 재귀 Bulk Insert를 하게되면 하나의 트랜잭션에 Insert를 1개를 하기 때문에 10,000번의 동작을 하게 된다.
2. JPA의 키 전략 Identify를 Batch Insert를 하게되면 Flush의 트랜잭션 Write Behind와 충돌하여 Bulk Insert가 정상적으로 동작하지 않는다.
3. 키 전략을 Auto, Sequence로 바꾸면 새로운 문제가 발생 Auto로 변경하면 DB Connection을 2개 이상으로 사용하여 Hickri CP DeadLock의 문제점 발생, Sequence로 바꾸면 특정 DB에만 사용이 가능하다.

[해결 방안]

1. 기존의 10,000번의 트랜잭션이 Insert가 되는 방식을 Batch Size로 하나의 트랜잭션에 Bulk Insert가 가능하게 변경한다.
2. JPA 키 전략을 사용하면 기존의 사이드 이펙트가 발생할 가능성이 높기 때문에 JdbcTemplate으로 우회하여 생성한다.