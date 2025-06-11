# Spring Security & JWT 인증 필터 예외 경로 관리 개선

## 문제의 핵심

필터에서는 `EXCLUDE_URLS` 리스트를 써서 예외 경로를 관리하지만,  
`SecurityConfig`에서는 똑같은 경로들을 하드코딩으로 다시 나열하고 있다.  
이로 인해 중복이 발생하고 유지보수 관점에서 비효율적이다.

즉, 예외 경로가 바뀌면 두 군데 모두 수정해야 하기 때문에 실무에서 지양해야 할 방식이다.

---

## 해결 방법: 예외 경로를 공통 클래스로 분리

### 1. `ExcludeUrlConfig.java` 생성

```java
package com.gear4camp.config;

import java.util.List;

public class ExcludeUrlConfig {
    public static final List<String> EXCLUDE_URLS = List.of(
        "/auth",
        "/users/register",
        "/swagger-ui",
        "/v3/api-docs"
    );
}
```

---

### 2. `JwtAuthenticationFilter.java`에서 사용하는 방법

```java
import static com.gear4camp.config.ExcludeUrlConfig.EXCLUDE_URLS;

if (EXCLUDE_URLS.stream().anyMatch(requestURI::startsWith)) {
    filterChain.doFilter(request, response);
    return;
}
```

---

### 3. `SecurityConfig.java`에서도 동일하게 사용하는 방법

```java
import static com.gear4camp.config.ExcludeUrlConfig.EXCLUDE_URLS;

...

.authorizeHttpRequests(auth -> {
    for (String path : EXCLUDE_URLS) {
        auth.requestMatchers(path + "/**").permitAll(); // 경로 확장 포함
    }
    auth.anyRequest().authenticated();
})
```

---

## 최종 구조 이점

| 항목 | 개선 전 | 개선 후 |
|------|---------|---------|
| 예외 경로 중복 관리 | 필터와 시큐리티 설정 각각 작성 | 한 군데에서 선언, 양쪽에서 참조 |
| 변경 시 유지보수 | 2곳 이상 수정 필요 | `ExcludeUrlConfig`만 수정 |
| 실무 적합도 | 중복 발생 위험 있음 | 단일 진입점으로 안전함 |

---

## 결론

예외 경로 리스트를 `ExcludeUrlConfig`로 분리하여  
`JwtAuthenticationFilter`와 `SecurityConfig` 양쪽에서 공통으로 참조하는 것이  
실무적으로 가장 안정적이고 유지보수에 강한 구조이다.
