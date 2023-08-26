
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/882b16e8-3bbb-4705-89c3-58b8182a7a39)

![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/c1013f78-c404-4c11-972c-8f1af569bd53)
![image](https://github.com/CS-tudy/CStudy_BackEnd/assets/103854287/2206642d-3d2b-4800-89fa-af57cc6fe9af)

[문제점 및 이슈]

1. RuntimeException을 상속하여 예외 클래스를 만들어 ControllerAdvice에 적용하여 예외를 처리함.
2. 프로젝트를 진행하면서 예외 클래스가 너무 많아져 ControllerAdvice의 코드가 너무 많아저 가독성이 떨어짐.
3. 협업을 하면서 ControllerAdvice가 에러 코드를 반환.

[원인 분석]

1. 실제 프로젝트를 테스트 하면서 ControllerAdvice에 없는 부분이 많아 원하지 않는 예외 메세지를 반환.
2. 관련성 높은 클래스를 응집하지 않아 Package를 분리하여 구별을 하였음.
3. 에러 코드(400, 401, 500, …)를 프론트에 전달을 하지만 오류를 수정하는데 많은 리소스가 필요함
4. 너무 많은 예외를 ControllerAdvice에 처리하여 실수를 많이함.

[해결 방안]

1. 응집도에 맞게 추상 클래스를 만들어 패키지를 구분
2. Custom Exception을 만들어 프론트에게 전달을 한다.
3. 추상 클래스를 ControllerAdvice에 작성하여 예외 로직을 Domain 별로 관리하여 개수 감소, 가독성 증가