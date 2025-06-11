# JWT 인증 구조 개선기: permitAll + 필터 예외 처리 설계

## 문제 발생 배경

Spring Security + JWT 기반 인증 시스템에서  
`/users/register` API를 통해 비밀번호 암호화 테스트를 진행하던 중,  
토큰 없이 접근했음에도 불구하고 403 Forbidden 오류가 발생했다.

## 1차 시도

```java
.requestMatchers("/auth/**", "/users/register", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
```

위와 같이 SecurityConfig에 permitAll 설정을 추가하여,  
해당 경로에 대해 인증 없이 접근 가능하도록 구성했다.

## 예상과 다른 결과

설정을 적용했음에도 `/users/register` 요청은 여전히 403 응답을 반환했다.  
처음에는 Security 설정 문제라고 생각했으나, 이후 원인을 분석한 결과 다음과 같았다.

## 원인 분석

- `.permitAll()`은 Spring Security의 인가(Authorization) 처리를 우회할 뿐이다.
- JwtAuthenticationFilter는 모든 요청을 가로채며, Authorization 헤더가 없으면 거기서 먼저 요청을 차단한다.
- 즉, SecurityConfig에서 접근을 허용해도, JwtAuthenticationFilter에서 토큰 검증을 시도하기 때문에 여전히 403이 발생한 것이다.

## 구조적 불편함

- `/users/register` 경로를 SecurityConfig와 JwtAuthenticationFilter 양쪽에서 중복 정의해야 한다.
- 예외 경로가 늘어날수록 관리가 복잡해지고, 실수 가능성이 커진다.
- 필터와 보안 설정이 명확히 나뉘지 않아 코드 유지보수성이 떨어진다.

## 개선 방안

### 접근 방식

- 인증 없이 접근 가능한 경로는 SecurityConfig의 permitAll 설정 외에도,  
  JwtAuthenticationFilter 내부에서 명시적으로 예외 처리한다.

### 필터 내 적용 예시

```java
private static final List<String> EXCLUDE_URLS = List.of(
    "/auth/login",
    "/users/register",
    "/swagger-ui",
    "/v3/api-docs"
);

String uri = request.getRequestURI();
if (EXCLUDE_URLS.stream().anyMatch(uri::startsWith)) {
    filterChain.doFilter(request, response);
    return;
}
```

- 예외 경로를 별도 리스트로 관리함으로써 유지보수가 쉬워지고, 필터 책임이 명확해진다.

## ✅ permitAll만 사용했던 설정보다 더 나은 이유

| 항목 | 장점 |
|------|------|
| 목적 명확 | 해당 경로는 인증도 필요 없고, 토큰도 필요 없음을 두 레이어에서 확실히 보장 |
| 보안 안전 | 필터와 보안 경로를 분리 관리해서 의도치 않은 접근 제한 방지 |
| 역할 분리 | Security는 인가, Filter는 인증 → 단일 책임 원칙(SRP)에 맞음 |
| 유지보수 쉬움 | Swagger, Health Check 등 예외 경로 추가 시 List에만 추가하면 됨 |

## ✅ permitAll만 사용했던 설정보다 더 나은 이유 비교

| 기준 | 기존 방식 (permitAll만 사용) | 개선 방식 (Filter + permitAll 병행) |
|------|------------------------------|------------------------------------|
| 예외 처리 방식 | SecurityConfig에만 정의 | Security + Filter 둘 다 명시 |
| 403 방지 | 필터 통과 못 하면 403 발생 | 필터 내부에서 명시적 예외 처리 |
| 유지보수성 | permitAll만 추가하면 오작동 가능 | 예외 경로를 한 곳(List)에서 관리 |
| 명확성 | 왜 안 되는지 디버깅 어려움 | 인증/인가 흐름이 눈에 보임 |
| 실무 사용성 | 예외 경로 늘어나면 지저분해짐 | List만 추가하면 끝, 깔끔함 |


## 구조 정리

| 구성 요소               | 역할                                                        |
|------------------------|-------------------------------------------------------------|
| SecurityConfig         | 인증이 필요한지 여부를 판단 (`permitAll`, `authenticated`) |
| JwtAuthenticationFilter | 토큰 유효성 검증 및 인증 객체 설정, 예외 경로는 통과         |

## 개선 효과

- 필터와 인증 정책의 역할이 명확히 분리된다.
- 예외 경로를 한 곳에서 관리하므로 실수 가능성이 줄어든다.
- 공개 API가 많아지더라도 유지보수가 쉬워진다.
- 실제 실무에서도 흔히 사용되는 방식이다.

## 결론

`.permitAll()`만으로는 JwtAuthenticationFilter를 우회할 수 없으며,  
공개 경로는 필터 내부에서도 명확히 예외 처리해야 정상적으로 작동한다.  
Security 설정과 필터 예외 처리를 병행하여 관리하는 구조가 실무적으로 가장 안전하고 유지보수가 뛰어난 방식이다.
