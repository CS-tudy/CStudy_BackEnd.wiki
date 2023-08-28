# Test Code 실행 시간을 감소를 위한 Application Context 재활용

## 문제점
1. 단위 및 통합 테스트를 진행을 하면서 전체 테스트의 속도가 느리게 발생
2. 만약 팀 프로젝트이면 테스트의 속도를 줄이면 이점을 얻을 수 있음.
3. 매번 Spring 서버를 새로 만들어서 지속적인 서버의 실행

```java
@SpringBootTest
@ActiveProfiles("local")
class MemberServiceImplTest  {
    @Autowired
    protected RequestService requestService;

    @Autowired
    protected MemberService memberService;

    @Autowired
    protected MemberRepository memberRepository;

    @Autowired
    protected RefreshTokenService refreshTokenService;

    @Autowired
    protected RefreshTokenRepositry refreshTokenRepositry;

    @Autowired
    protected RedisService redisService;

    @Autowired
    protected MemberQuestionRepository memberQuestionRepository;

```
- 해당 코드처럼 여러개의 테스트 코드가 있다면 여러번 서버를 실행을 합니다.
- 이렇게 되면 불필요한 테스트의 시간이 발생을 합니다.

## 해결법
- Application Context 재활용
- 추상 클래스를 만들어 한번만 서버를 실행을 하게 변경한다.
```java
@SpringBootTest
public abstract class ServiceTestBase {
    @Autowired
    protected RequestService requestService;

    @Autowired
    protected MemberService memberService;

    @Autowired
    protected MemberRepository memberRepository;

    @Autowired
    protected RefreshTokenService refreshTokenService;
```

```java
class MemberServiceImplTest extends ServiceTestBase
```
- 