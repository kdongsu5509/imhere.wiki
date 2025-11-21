# 1. WebMvcTest 을 다시 다루는 이유

[[MockMVC에 대하여](https://github.com/kdongsu5509/imhere/wiki/MockMVC%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC)](https://github.com/kdongsu5509/imhere/wiki/MockMVC%EC%97%90-%EB%8C%80%ED%95%98%EC%97%AC) 에서 이미 `WebMvcTest` 에 대해 살펴보았으나, 해당 부분에 대해 모호하게 설명하여 실제 사용하기에는 부족함을 느낌.

# 2. WebMvcTest의 개념

> Http 요청 → Controller → Http 응답 흐름에 필요한 최소한의 빈만 로드한다

* 로드하는 것: `@Controller`, `@RestController`, `@ControllerAdvice`, `@RestControllerAdvice`
* 로드하지 않는 것: `@Service`, `@Repository`, `@Component`

그렇다면 필터는 어떻게 될까?

Spring MVC의 기본 필터는 등록된다.
또한 Spring Security 의존성이 있는 경우, `@WebMvcTest` 는 SecurityAutoConfiguration 를 이용하여 **Security Filter Chain을 자동 등록**한다.

만약 로딩되는 Bean 을 더 최적화하고 싶다면, 애노테이션에서 제공하는 추가 설정을 사용할 수 있다.

```kotlin
@WebMvcTest(
    controllers = [AuthController::class], // 1. 테스트 대상 한정
    excludeAutoConfiguration = [SecurityConfig::class], // 2. 복잡한 설정 제외
    excludeFilters = [...] // 3. 의존성 문제 일으키는 필터 제거
)
```

# 3. Security AutoConfiguration의 문제점

Spring Security AutoConfiguration 이 활성화되면 다음과 같은 기본 설정이 적용된다.

* 로그인하지 않으면 테스트에서 401 발생
* CSRF 검증 수행

이를 해결하기 위해 아래와 같이 SecurityConfig 와 특정 필터들을 제외할 수 있다.

```kotlin
@WebMvcTest(
    controllers = [AuthController::class],
    excludeAutoConfiguration = [SecurityConfig::class],
    excludeFilters = [
        ComponentScan.Filter(
            type = FilterType.ASSIGNABLE_TYPE,
            classes = [
                OncePerRequestFilter::class,
            ]
        )
    ]
)
```

그러나 이 설정만으로는 문제를 해결할 수 없다. 그 이유는 다음과 같다.

## 3-1. excludeFilters 만으로는 Security Filter Chain 을 제거할 수 없다

`excludeFilters` 는 **빈 스캔 단계**에서만 특정 클래스를 제외한다.
커스텀 필터가 빈으로 등록되는 것은 막을 수 있지만, 이는 어디까지나 **커스텀 필터만 제외**할 뿐이다.

반면, Spring Security의 기본 필터 체인은 `SecurityAutoConfiguration` 내부에서 별도로 생성되므로 `excludeFilters` 와 무관하게 활성화된다.

그 결과:

* 기본 인증 필터(UsernamePasswordAuthenticationFilter 등) 여전히 동작
* 기본 CSRF 필터도 여전히 동작
* 결국 401, 403 등 테스트 방해 요소 발생

즉, 커스텀 필터만 제거한다고 해서 Spring Security 의 자동 구성 필터 체인이 사라지지는 않는다.

## 3-2. excludeAutoConfiguration = [SecurityConfig] 를 사용하면 오히려 문제가 커진다

`SecurityConfig` 를 excludeAutoConfiguration 으로 제거하면 커스텀 Security 설정이 사라지고
Spring Security는 다시 기본 설정으로 돌아간다.

기본 설정은 다음과 같다.

* 모든 요청에 인증 요구
* CSRF 활성화
* 세부 경로별 접근 제어 커스텀 설정 없음

즉, 오히려 테스트 환경은 더 강하게 잠기게 된다.

# 4. WebMvcTest에서 Security 필터 완전 제거를 위한 실제 해결 방법

Spring Security 필터 체인을 완전히 우회하려면 다음 설정이 필수다.

```kotlin
@AutoConfigureMockMvc(addFilters = false)
```

이 설정은 MockMvc 레벨에서 모든 보안 필터를 우회하도록 만든다.

동작 레이어는 다음과 같다.

* excludeFilters → 빈 등록 단계에서 필터 제외
* addFilters = false → MockMvc 실행 단계에서 Security filter chain 자체를 우회

두 설정은 층위가 다르므로 **동시에 사용해야만 Spring Security의 개입 없이 컨트롤러 로직만 테스트할 수 있다.**
