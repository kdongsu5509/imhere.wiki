# 1. MockMVC란?
- 스프링에서 제공하는 웹 어플리케이션 테스트 라이브러리
- 실제 서버 없이도 HTTP 요청 시뮬레이션 가능 -> `Controller` 테스트
- 컨트롤러의 응답, 상태 코드, JSON 구조 등 검증 가능

# 2. MockMVC 테스트 흐름 1. MockMVC란?
- 스프링에서 제공하는 웹 어플리케이션 테스트 라이브러리
- 실제 서버 없이도 HTTP 요청 시뮬레이션 가능 -> `Controller` 테스트
- 컨트롤러의 응답, 상태 코드, JSON 구조 등 검증 가능

# 2. MockMVC 테스트 흐름
<img width="1045" height="484" alt="image" src="https://github.com/user-attachments/assets/20fa8f2b-686b-4cd1-89b0-8bca667d6d4d" />

- Spring MVC 구조 -> 구성원이 다름.

# 3. 주요 클래스
- `MockMvc` : Http 요청 수행 및 응답 검증
- `ResultAction` : `MockMvc.perform()` 이후 반환됨.
    - 응답에 대한 추가 작업 시 사용.
- `MvcResult` : 실제 Http 요청 - 응답의 결과를 담고 있는 객체

# 4. 사용 방법
### 4-1. StandAlone
- 스프링 컨텍스트 없이 사용.

```
mockMvc = MockMvcBuilders.standaloneSetup(codeController).build();

mockMvc.perform(get("/api/v1/code/code")
        .param("cd", "java"))
        .andExpect(status().isOk())
        .andExpect(content().string("JAVA"))
        .andDo(print());
```

```
mockMvc.perform(post("/api/v1/code/codes")
        .contentType(MediaType.APPLICATION_JSON) // 해당 타입이 없으면 parsing 오류 발생.
        .content("{\"cd\":\"java\"}"))
        .andExpect(status().isOk())
        .andDo(print());
```

### 4-2. `WebMvcTest` 방식
- MVC 계층 관련 Bean을 주입

> Using this annotation will disable full auto-configuration and instead apply only configuration relevant to MVC tests (i.e. @Controller, @ControllerAdvice, @JsonComponent, Converter/GenericConverter, Filter, WebMvcConfigurer and HandlerMethodArgumentResolver beans but not @Component, @Service or @Repository beans)
>

-> MVC 계층 관련 Bean에 MVC 계층 관련 Bean이 아닌 것(SecurityFilterChain, Filter, Service 등의 의존성)에 대한 의존성이 존재한다면 의존성 관련 문제가 발생할 수 있음!

```
@WebMvcTest(CodeController.class)
class CodeControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockBean
    CodeService codeService;

    @Test
    void testCode() throws Exception {
        given(codeService.getCode("java")).willReturn("JAVA");

        mockMvc.perform(get("/api/v1/code/code")
                .param("cd", "java"))
                .andExpect(status().isOk())
                .andExpect(content().string("JAVA"))
                .andDo(print());
    }
}
```

# 5. MockMvc에서 자주 쓰는 Expect 메서드
#### 상태 코드
`.andExpect(status.isOk())`
`.andExpect(status().isCreated())`
`.andExpect(status().isBadRequest())`

#### JSON BODY 검증
`.andExpect(jsonPath("$.name").value("john"))`
`.andExpect(jsonPath("$.items[0]").value("apple"))`

#### Header 검사
`.andExpect(header().string("Content-Type", "application/json"))`

# 6. 사용하는 애노테이션 정리
`@WebMvcTest` : 컨트롤러 + 웹 관련 빈만 로딩

`@SpringBootTest` : 전체 스프링 컨테이너 로딩(통합테스트)

`@Mock` : Mockito Mock 객체

`@MockitoBean` : 주로 Mockito 라이브러리와 함께 사용되며, 테스트 시 특정 빈의 동작을 가짜로 대체하고자 할 때 유용
    - `@MockBean[Deprecated]` 과 거의 동일
        - 빈이 여러개 있는 경우 -> `@Qualifier` 를 사용하여 명시적 선택 가능
        - 필드 이름이 빈 이름으로 사용되어 자동 매칭 시도.
        - *만약 `Bean`이 존재하지 않는다면*
            - `Bean` 을 새롭게 생성 후 모킹
            - `Bean` 이 반드시 존재해야 한다면 -> `enfoceOverride = true` 설정 : 이 경우 `Bean` 이 없으면 테스트 실패
`@AutoConfigureMockMvc` : MockMvc 자동 설정

`@ExtendWith(MockitoExtension.class)` : Mockito 테스트 활성화
