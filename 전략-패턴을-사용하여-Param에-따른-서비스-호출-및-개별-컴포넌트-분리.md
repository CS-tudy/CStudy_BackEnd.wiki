```java
@Component
public class DuplicateServiceFinder {

    private final List<DuplicateService>duplicateServices;

    public DuplicateServiceFinder(List<DuplicateService> duplicateServices) {
        this.duplicateServices = duplicateServices;
    }

    public DuplicateResponseDto getVerifyResponseDto(String type, String value) {
        DuplicateService duplicateService = duplicateServices.stream()
                .filter(verifyService -> verifyService.getType().name().equals(type))
                .findAny()
                .orElseThrow(RuntimeException::new);

        return duplicateService.signupDivisionDuplicateCheck(type, value);
    }
}
```

## 블로그 정리
https://velog.io/@geon_km/Query-%ED%83%80%EC%9E%85%EC%97%90-%EB%94%B0%EB%A5%B8-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%EA%B0%9C%EB%B3%84-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%ED%98%B8%EC%B6%9C

[문제점 및 이슈]

1. 중복 확인 로직의 중복성이 있습니다. email, name의 중복 확인 로직이 각각 Service에 중복되고 유지보수가 어려워 진다.
2. 여러 서비스에 대한 개별 호출을 해야됩니다. Param에 따라서 타입에 맞는 서비스를 각각 호출을 합니다.
3. 회원가입과 중복체크 하는 곳에서 타입을 호출하는 로직이 둘다 필요하여 중복적인 코드가 생긴다.
4. 만약에 서비스가 확장이 된다면 추상화(인터페이스)와 구현체(서비스) 부분을 추가적으로 작성을 해야한다. 이러한 문제가 발생하면 코드의 재사용성과 유지보수의 어려움을 가질 수 있다고 생각

[원인 분석]

1. Param에 따른 중복 확인 로직이 서로 다른 메서드 내에 중복되어 있는 것은 유사한 작업을 하는데 불고하고 코드의 재사용성이 부족하다.
2. 회원가입, 중복체크 하는 2곳에서 타입에 따라 호출하는 로직이 중복적으로 작성이 되며 Static으로 변경을 하면 런타임 메소드 영역에 할당되기 때문에 IOC가 관리하지 않아 DI가 불가능하다.
3. 개별 호출을 하여 getVerifyResponseDto 메서드가 현재 구현에서는 동작하더라도 새로운 타입을 추가하거나 변경할 때 유연성이 부족하여 유지보수가 어려워진다.

[해결 방안]

1. 중복 확인 로직을 중복 없이 공통된 코드로 추상화하여 한 곳에서 관리하도록 리팩토링합니다. 이를 위해 중복 확인을 수행하는 기능을 **DuplicateService** 인터페이스로 추상화하고, **EmailServiceImpl**과 **NameServiceImpl**은 이 인터페이스를 구현한다.
2. 개별 호출 해결 방안: getVerifyResponseDto 메서드 대신 각 중복 확인 타입에 해당하는 서비스를 직접 호출하여 중복 확인을 수행합니다. 이를 통해 새로운 타입을 추가하거나 변경할 때 getVerifyResponseDto 메서드를 수정할 필요가 없게 됩니다.