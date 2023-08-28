# REST API에 적합한 URL 수정

## 문제 인식
- 프로젝트를 진행하면서 REST API의 설계 원칙에 맞지 않는 문제점이 발생을 하였다.

## 설계 원칙


## 잘못된 이전 설계 원칙
```java
    @PostMapping("/request/create")
    @ResponseStatus(HttpStatus.CREATED)
 
    @Operation(summary = "게시글 상태 수정", description = "게시판 상태를 대기에서 승인으로 변경.")
    @PostMapping("/request/approve")
    @ResponseStatus(HttpStatus.CREATED)


    @Operation(summary = "게시판 글 조회", description = "게시글 id를 이용해 게시글을 조회")
    @GetMapping("/request/{id}")
    @ResponseStatus(HttpStatus.OK)


    @Operation(summary = "내가 요청한 문제 조회", description = "내가 요청한 문제 조회")
    @GetMapping("/request/mylist")
    @ResponseStatus(HttpStatus.OK)


    @Operation(summary = "게시판 전체 리스트 조회", description = "게시판 전체 리스트 조회")
    @ApiResponses(value = {
            @ApiResponse(responseCode = "200", description = "조회 성공")
    })
    @GetMapping("/request/list")
    @ResponseStatus(HttpStatus.OK)

    @PutMapping("/request")
    @ResponseStatus(HttpStatus.OK)

    @DeleteMapping("/request/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
 
```

## 리펙토링

```java
@RequestMapping("/api/questions")

    @Operation(summary = "문제 생성하기", description = "문제, 카테고리, List<선택>을 받아서 문제를 생성한다. / ROLE_ADMIN")
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)


    @Operation(summary = "대량 문제 생성하기", description = "List<문제, 카테고리, List<선택>>를 Request를 받아서 대량의 문제를 생성한다. / ROLE_ADMIN")
    @PostMapping("/bulk")
    @ResponseStatus(HttpStatus.CREATED)
 

    @Operation(summary = "단일 문제 탐색하기", description = "문제 아이디를 받아서 단일 문제 탐색하기 / PermitAll")
    @GetMapping("/{questionId}")
    @ResponseStatus(HttpStatus.OK)


    @Operation(summary = "단일 문제에 대한 정답 선택하기", description = "4지선다 문제에 대해서 단일 문제 선택하기 / ROLE_CUSTOM', 'ROLE_ADMIN")
    @PostMapping("/{questionId}/answer")
    @ResponseStatus(HttpStatus.CREATED)

    @Operation(summary = "전체 문제 탐색하기 (페이징)", description = "기본 10개의 사이즈를 가지는 전체 문제 페이징 / PermitAll")
    @GetMapping
    @PermitAll
    @ResponseStatus(HttpStatus.OK)


    @Operation(summary = "단일 회원의 문제 찾기", description = "단일 회원의 문제 5개의 사이즈를 가지는 문제 페이징 / ROLE_CUSTOM', 'ROLE_ADMIN")
    @GetMapping("/my-questions")
    @ResponseStatus(HttpStatus.OK)

```