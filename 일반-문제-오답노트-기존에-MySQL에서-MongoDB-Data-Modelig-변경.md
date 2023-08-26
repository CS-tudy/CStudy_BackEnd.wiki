
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/47de6016-885e-4082-b11f-f9fe9573728e)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/26bb87a1-e475-45b1-8891-961710f19694)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/16f32ae3-e7bd-4f39-a9ad-4f6c8ba7c341)


## 블로그 정리

- https://velog.io/@geon_km/MongoDB-%EC%B2%AB-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%8F%84%EC%9E%85%EA%B8%B0

- https://velog.io/@geon_km/MongoDB-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%8F%84%EC%9E%85


[문제점 및 이슈]

1. 프로젝트에서 가장 많은 데이터가 있는 member_question 테이블의 대량의 데이터 처리 시 기존의 모델링으로 이점을 가져갈 수 없음.
2. 기존의 방식으로 오답노트를 만들면 성공, 실패 문제를 조회를 할 때 1. 회원 동등 비교 2. 성공 실패 유무 확인을 하며 정답을 확인을 할 때 question 테이블을 조인해서 정답을 조회를 해야된다.
3. 새로운 로직을 추가할 때 데이블 구조의 많은 변경이 필요함

[원인 분석]

1. 가장 많은 데이터의 볼륨을 가지는 테이블이며 추가적인 데이터가 필요할 때 필연적으로 구조를 변경하거나 Join을 많이 처리를 해야된다.
2. 새로운 로직 및 리펙토링을 하면서 가장 데이터가 많고 중요한 member_question 테이블의 변경이 자주 발생함.

[해결 방안]

1. 기존의 MySQL에서 MongoDB로 유연한 스키마를 통해 하나의 회원을 조회하면 성공, 실패 문제를 배열로 바로 조회가 가능하게 변경
2. MongoDB의 모델링을 통하여 다양한 문제를 배열로 저장하며 문제에 대한 내용을 OneToMany 관계를 맺어 빠르게 조회가 가능