### AOP 권한
```java
@Slf4j
@Aspect
@Component
public class RequestAuthCheckAop {

    private final RequestRepository requestRepository;

    public RequestAuthCheckAop(RequestRepository requestRepository) {
        this.requestRepository = requestRepository;
    }


    @Around("@annotation(authCheckAnnotation)")
    public Object requestAuthCheckAop(ProceedingJoinPoint joinPoint, AuthCheckAnnotation authCheckAnnotation) throws Throwable {
        Object[] args = joinPoint.getArgs();

        if (args.length > 1 && args[1] instanceof LoginUserDto) {
            long id;
            if (args[0] instanceof Long) {
                id = (Long) args[0];
                log.info("Long Id :{}", id);
            } else if (args[0] instanceof UpdateRequestRequestDto) {
                id = ((UpdateRequestRequestDto) args[0]).getId();
                log.info("UpdateTodoRequestDto:{}", id);
            } else {
                throw new IllegalArgumentException("잘못된 메소드 인자입니다.");
            }

            LoginUserDto loginUserDto = (LoginUserDto) args[1];
            log.info("LoginUserDto:{}", loginUserDto.getMemberId());

            if (requestRepository.findByIdAndMemberId(id, loginUserDto.getMemberId()).isEmpty()) {
                log.info("권한 체크 error 발생");
                throw new NotMatchRequestAuth(id);
            }
        }
        return joinPoint.proceed();
    }
}
```

## 블로그 정리
https://velog.io/@geon_km/Argument-Resolver%EB%A5%BC-%EC%A0%81%EC%9A%A9%ED%95%98%EC%97%AC-%ED%9A%A1%EB%8B%A8-%EA%B4%80%EC%8B%AC%EC%82%AC-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0feat.-AOP

[문제점 및 이슈]

1. Spring Security의 Context Holder에 저장된 회원의 정보를 필요할 때 Controller에 중복적인 코드가 발생
2. Controller에서 Context Holder에 접근하여 회원의 정보를 가져오는 코드가 협업을 하면서 가독성이 떨어짐
3. 게시글을 변경, 삭제하는 작업에서 권한을 체크하는 로직이 필요하며 서비스 마다 중복적인 관심사 발생

[원인 분석]

1. Spring Security의 Context Holder를 통해 회원 정보를 사용할 때, 이를 Controller에서 가져오는 코드가 중복으로 발생합니다. 이로 인해 코드 중복과 가독성 저하가 발생합니다.
2. 비즈니스 로직의 횡단 관심사를 분리하지 못했음

[해결 방안]

1. HandlerMethodArgumentResolver 적용: HandlerMethodArgumentResolver를 사용하여 Spring MVC의 핸들러 메서드에서 사용되는 파라미터를 전처리하고, 컨트롤러 메서드로 전달하기 위한 커스텀한 로직을 구현할 수 있습니다. 이를 활용하여 Spring Security의 Context Holder에서 회원 정보를 가져오는 로직을 한 곳에서 처리하고, 컨트롤러 메서드에 파라미터로 전달하는 방식으로 중복 코드를 제거할 수 있습니다.
2. AOP (Aspect-Oriented Programming) 적용: 게시글 변경 및 삭제와 같은 권한 체크와 관련된 작업에 대한 횡단 관심사를 분리하기 위해 AOP를 활용할 수 있습니다. AOP를 사용하면 이러한 권한 체크 로직을 별도의 공통 모듈로 분리하여 관리할 수 있습니다.