
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/c391c61c-2711-49c8-a949-d81dd26ee07b)

[문제점 및 이슈]
1. 문제를 풀었을 경우 +3점 문제를 틀렸을 경우 -2점을 부여한다. 이때 똑같은 점수에 대한 등수에 대한 처리를 하지 못했음.

[원인 분석]
1. 대표적으로 10명의 회원을 랭킹 시스템에 처음 보여준다. 만약 똑같은 점수가 10명 모두 같다면 CS학습의 재미와 동기부여를 줄일 수 있다고 판단하여 문제를 고민
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/c1a8ade4-d35b-4873-8469-b58e234c65f1)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/eb204727-6087-43b1-ad09-3fa7b7891620)

[해결 방안]
기존의 Value에 Score 구조에서 Score . Time을 두어 동일한 점수에 대한 회원의 랭킹을 더 적합하다고 판단을 하여 Data Structure를 변경을 하였습니다.
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/0b927b5b-b6a5-4b51-867a-0a273f6d6048)
