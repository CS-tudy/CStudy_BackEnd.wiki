
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/dd58444c-0c4f-4b18-8dad-8e0699baac62)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/44342159-77de-458b-912b-2174c7cf41d8)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/3c6818e5-bfb7-49ad-9253-3c460e6fa3d4)

## 블로그 정리
https://velog.io/@geon_km/MySQL-Explain-%EC%9D%B8%EB%8D%B1%EC%8A%A4-%EC%B6%94%EA%B0%80-%EB%B0%8F-QueryDSL-%EC%BF%BC%EB%A6%AC-%ED%8A%9C%EB%8B%9D

[문제점 및 이슈]

1. 10, 000건의 데이터를 기준으로 기본 Select의 속도를 Postman으로 20~25ms 발생을 하며 QueryDSL을 통하여 다양한 조건을 추가하여 조건에 대한 검색을 하면 160ms로 성능적으로 문제가 발생함.
2. 이후 많은 데이터가 추가되면 더 많은 성능 저하가 발생할 수 있다고 생각함.

[원인 분석]

1. MySQL Explain을 통해 실행계획을 통해 Type, Possible Keys, Extra를 분석하여 성능적 이점을 가져가고 있지 않는 Full Scan을 3개의 테이블이 진행을 하고 있음.
2. 10,000건의 데이터를 기준으로 인덱스가 없으면 특정 조건에 만족하는 데이터를 찾기 위하여 Full Scan을 통하여 조회한다.

[해결 방안]

1. 정렬된 데이터를 Write하는 인덱스는Wrtie의 성능적인 손해를 가지고 Read에 성능적인 이점을 가진다. 정렬된 데이터를 저장하기 때문에 Full Scan에 비해 성능적으로 이점을 가져갈 수 있다.
2. 커버링 인덱스를 진행하기 위하여 인덱스 추가 및 기존의 카테고리 타이틀 서브쿼리를 동등 조건으로 변경
3. 기존의 서브쿼리 동등 조건으로 변경, 카테고리, 문제 인덱스 추가