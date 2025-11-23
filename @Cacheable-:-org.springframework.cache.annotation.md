실제 코드를 작성할 때는 DB 외에 Redis 같은 캐시를 도입해 성능을 높이는 경우가 많다. 본 프로젝트는 성능 병목 때문에 Redis를 쓴 케이스는 아니었지만, 운영 편의성(특히 수명 관리가 필요한 토큰류 관리)을 위해 Redis를 도입했다. 최초 도입 이유는 `RefreshToken` 처리를 Redis TTL로 관리해 만료 시 자동 삭제하도록 하기 위함이었다.

그러다 카카오 OIDC 로그인을 구현하면서 카카오가 제공하는 공개키를 어디에 보관할지 고민하게 되었다. 카카오 문서는 “공개키를 매번 원격으로 요청하지 말 것”을 권장한다. 그런데 문제는 **카카오가 공개키의 유효기간을 명시하지 않았다**는 점이다. 따라서 단순 TTL 기반 캐싱(Redis 만으로)을 쓸 때 적절한 만료 시간을 지정하기 어려웠다.

첫 번째로 고민한 것은 Redis를 사용하지 않고 DB에 저장하는 것이었다. 하지만 이 경우 DB조회 비용 및 이후 특정 시간이 지난 후에 자동으로 삭제시키기 위해서 Batch와 같은 기능을 사용해야 하는 것이 걸렸다.

그래서 일단은 Redis TTL 로 자동 만료를 관리하되, 개발 기간 동안 공개키가 변경이 자주 일어나지 않아 2주의 기간을 설정했다.

---

공개키에 대한 캐시 설정은 참고한 외부 블로그에서 `@Cacheable` 를 통해 적용하였길래, 해당 부분을 우선 공부해보았다.

### `@Cacheable`  흐름

```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant Proxy as AOP 프록시
    participant Interceptor as CacheInterceptor
    participant Resolver as CacheResolver
    participant KeyGen as KeyGenerator
    participant Cache as Cache
    participant Method as 실제 메서드

    Client->>Proxy: 메서드 호출
    Proxy->>Interceptor: 캐시 로직 실행
    Interceptor->>Resolver: 대상 캐시 결정
    Interceptor->>KeyGen: 캐시 키 생성
    Interceptor->>Cache: get(key)
    
    alt 캐시 존재
        Cache-->>Interceptor: 캐시 값 반환
        Interceptor-->>Proxy: 캐시 값
        Proxy-->>Client: 결과 반환
    else 캐시 없음
        Cache-->>Interceptor: null
        Interceptor->>Method: 실제 메서드 호출
        Method-->>Interceptor: 결과 값
        Interceptor->>Cache: put(key, value)
        Interceptor-->>Proxy: 결과 값
        Proxy-->>Client: 결과 반환
    end

```

## 실행 흐름 (상세)

1. `@EnableCaching` 설정
    - 애플리케이션 시작 시 `@EnableCaching` 어노테이션(또는 스프링 부트의 자동 설정)이 활성화되면, 스프링은 캐시 관련 AOP 인프라를 구성한다.
    - 이 과정에서 `CacheInterceptor`, `CacheAspectSupport` 등의 빈이 스프링 컨텍스트에 등록되며, 프록시 생성을 위한 `BeanPostProcessor`가 동작한다.
    - `CacheManager` 빈도 이 시점에 등록되어 어떤 캐시 구현체(Redis, Caffeine, ConcurrentMap 등)를 사용할지 결정된다.
2. 프록시 생성 및 메서드 호출
    - `@Cacheable`이 붙은 메서드를 가진 빈은 스프링에 의해 **프록시 객체**로 감싸진다.
    - 클라이언트가 해당 빈의 메서드를 호출하면, 실제 타겟 객체의 메서드가 아닌 **프록시의 메서드**가 먼저 실행된다.
    - 이 프록시는 AOP 어드바이스 체인을 거쳐 `CacheInterceptor`로 제어권을 넘긴다.
3. `CacheInterceptor`의 캐시 로직 실행
    - `CacheInterceptor`는 `@Cacheable` 어노테이션의 메타데이터(캐시 이름, 키 표현식, 조건 등)를 파싱한다.
    - `CacheResolver`를 통해 사용할 **캐시 인스턴스**를 결정한다. 기본 구현은 `CacheManager`에서 지정된 이름(`value` 또는 `cacheNames`)으로 캐시를 조회한다.
    - `KeyGenerator`를 통해 **캐시 키**를 생성한다. SpEL 표현식(`key` 속성)이 지정되어 있으면 이를 평가하고, 없으면 기본 키 생성 전략(메서드 파라미터 기반)을 사용한다.
4. 캐시 조회 (`get` 연산)
    - 생성된 키로 캐시에서 `get(key)`를 호출하여 값이 존재하는지 확인한다.
    - **캐시 히트**(값이 존재하는 경우):
        - 캐시에서 가져온 값을 즉시 반환한다.
        - 실제 타겟 메서드는 **호출되지 않는다**. 이를 통해 비용이 큰 연산(DB 조회, 외부 API 호출 등)을 건너뛴다.
    - **캐시 미스**(값이 없는 경우):
        - 다음 단계로 진행하여 실제 메서드를 호출한다.
5. 실제 메서드 호출 및 캐시 저장
    - 캐시 미스인 경우, `CacheInterceptor`는 실제 타겟 메서드를 호출한다.
    - 메서드가 반환한 결과 값을 받아온다.
    - 이 결과 값을 `put(key, value)` 연산을 통해 캐시에 저장한다.
    - 저장이 완료되면 결과 값을 호출자에게 반환한다.
    - 다음번에 같은 키로 조회하면 캐시 히트가 발생하여 메서드 호출을 건너뛸 수 있다.
6. 다른 캐시 어노테이션의 동작
    - `@CachePut`: 메서드를 **항상 실행**하고 결과를 캐시에 저장(갱신)한다. 캐시 조회를 하지 않는다.
    - `@CacheEvict`: 지정된 캐시 항목을 **삭제**한다. 메서드 실행 전후(`beforeInvocation` 속성)에 삭제 시점을 제어할 수 있다.
    - 이들은 각각 다른 **Advice 로직**을 사용하지만, 모두 `CacheInterceptor` 내에서 처리된다.

### 핵심 컴포넌트 (상세)

- **CacheManager**
    - 역할: `Cache` 인스턴스를 생성하고 관리하는 팩토리.
    - 캐시 이름(문자열)을 기준으로 해당하는 `Cache` 객체를 제공한다.
    - 구현체 예시:
        - `RedisCacheManager`: Redis를 백엔드로 사용
        - `CaffeineCacheManager`: 로컬 메모리 캐시(Caffeine 라이브러리)
        - `ConcurrentMapCacheManager`: 단순 `ConcurrentHashMap` 기반
    - 여러 캐시 매니저를 동시에 사용하거나, 캐시별로 다른 설정(TTL, 직렬화 방식 등)을 적용할 수 있다.
- **Cache**
    - 역할: 실제 캐시 저장소와의 인터페이스를 정의.
    - 주요 메서드:
        - `get(Object key)`: 키로 값 조회
        - `put(Object key, Object value)`: 키-값 저장
        - `evict(Object key)`: 특정 키 삭제
        - `clear()`: 전체 캐시 삭제
    - 각 `CacheManager`는 자신의 `Cache` 구현체를 제공한다(예: `RedisCache`, `CaffeineCache`).
- **CacheResolver**
    - 역할: 어떤 캐시(또는 캐시들)를 사용할지 런타임에 결정.
    - 기본 구현인 `SimpleCacheResolver`는 `CacheManager`를 이용해 어노테이션에 지정된 이름으로 캐시를 찾는다.
    - 커스텀 `CacheResolver`를 구현하면 동적으로 캐시를 선택하거나, 멀티 테넌트 환경에서 테넌트별 캐시를 분리하는 등의 고급 시나리오를 구현할 수 있다.
- **KeyGenerator**
    - 역할: 메서드 호출 정보(파라미터 등)를 기반으로 캐시 키를 생성.
    - 기본 구현인 `SimpleKeyGenerator`의 동작:
        - 파라미터가 없으면 `SimpleKey.EMPTY` 사용
        - 파라미터가 1개면 해당 객체를 키로 사용
        - 파라미터가 2개 이상이면 `SimpleKey` 객체로 묶어서 키 생성
    - SpEL 표현식(`key = "#id"`)을 사용하면 명시적으로 키를 제어할 수 있다.
    - 커스텀 `KeyGenerator`를 구현하여 복잡한 키 생성 로직을 적용할 수 있다.
- **CacheInterceptor**
    - 역할: 핵심 AOP Advice로서 캐시 어노테이션이 붙은 메서드 호출을 가로채고 캐시 로직을 실행.
    - `CacheAspectSupport`를 상속하여 캐시 연산의 실제 로직을 처리한다.
    - 메서드 실행 전후로 캐시 조회, 저장, 삭제 등의 작업을 수행하며, 조건부 캐싱(`condition`, `unless`)도 여기서 평가된다.
- **@EnableCaching / CacheAspectSupport**
    - `@EnableCaching`: 어노테이션 기반 캐싱을 활성화하는 설정 어노테이션.
    - 내부적으로 `ProxyCreator`와 `CacheInterceptor` 등을 빈으로 등록한다.
    - `CacheAspectSupport`: 캐시 어노테이션을 파싱하고, 캐시 연산의 공통 로직을 제공하는 추상 클래스.
    - `CacheInterceptor`는 이를 상속하여 AOP 프록시와 통합된다.