## INTRO

02-1에서 토큰을 발급·검증하는 `JwtTokenProvider`와, 매 요청의 헤더를 읽어 인증 정보를 설정하는 `JwtAuthenticationFilter`를 만들었다. 필터는 만료 토큰을 request attribute로 표시만 하고 응답을 직접 만들지 않은 채 남겨 두었다. 그 표시를 읽어 실제 401/403 응답을 내려주는 지점이 아직 없기 때문이다.

이 문서는 그 조각들을 하나의 필터 체인으로 배선한다. 어떤 경로를 보호하고 어떤 경로를 열어 둘지 규칙을 세우고, CORS를 한 곳에서 정의하며, 인증 실패(401)와 인가 실패(403)를 각각 표준 JSON으로 응답하는 핸들러를 붙인다. 마지막 확인 절에서 단위 테스트와 통합 테스트로 지금까지 만든 인증 층 전체를 검증한다.

**이 문서의 위치**

```mermaid
flowchart LR
  REQ([요청]) --> RID[RequestIdFilter]
  RID --> SEC[Security 필터 · JwtAuthenticationFilter]
  SEC --> CTRL[컨트롤러]
  CTRL --> ADV[ApiResponseAdvice · 공통 Envelope]
  SEC -. 401·403 .-> FAIL[EntryPoint · AccessDenied]
  CTRL -. 예외 .-> GEH[GlobalExceptionHandler]
  WS([STOMP CONNECT]) --> WSAUTH[StompAuthChannelInterceptor]
  WSAUTH --> WSEVT[StompEventPublisher · 서버 발신 이벤트]
  classDef now fill:#ffe08a,stroke:#d4a017,stroke-width:3px,color:#111;
  class FAIL now
```

필터가 표시만 해둔 인증/인가 실패를 실제 401/403 응답으로 내려주는 자리를 채운다.

</br>

## 목차

- [1. SecurityFilterChain의 구성 요소](#1-securityfilterchain의-구성-요소)
- [2. 인가 규칙의 평가 순서](#2-인가-규칙의-평가-순서)
- [3. CORS가 Security 체인에서 처리되는 위치](#3-cors가-security-체인에서-처리되는-위치)
- [4. 401과 403의 처리 경로](#4-401과-403의-처리-경로)
- [5. 요구사항 정의](#5-요구사항-정의)
- [6. 구현](#6-구현)
- [7. 확인](#7-확인)

</br>

## 1. SecurityFilterChain의 구성 요소

`SecurityFilterChain`은 하나의 `@Bean`으로 정의한다. `HttpSecurity`라는 빌더에 여러 구성 항목을 등록하면, 각 항목이 대응하는 보안 필터로 변환되어 순서 있는 체인이 완성된다. 이 템플릿이 구성하는 항목은 다음과 같다.

- **세션 정책**: 세션을 만들지 않는 `STATELESS`. 02-1에서 택한 스테이트리스 인증의 전제다.
- **CSRF**: 비활성화. CSRF 공격은 브라우저가 쿠키를 자동으로 실어 보내는 성질을 노린다. 인증을 쿠키가 아니라 `Authorization` 헤더로 하는 스테이트리스 API에서는 해당 벡터가 성립하지 않으므로 끈다.
- **CORS**: 교차 출처 요청 허용 정책. 별도 소스에서 정의한다.
- **인가 규칙**: 경로별로 누가 접근할 수 있는지의 규칙 목록.
- **예외 처리**: 인증 실패·인가 실패 시 응답을 만드는 핸들러.
- **커스텀 필터**: 02-1의 `JwtAuthenticationFilter`를 표준 필터 체인의 적절한 위치에 삽입.

이 구성이 만드는 필터 체인 위에서 하나의 요청이 흐르는 순서를 정리하면 다음과 같다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant RID as RequestIdFilter
    participant JWT as JwtAuthenticationFilter
    participant AUTHZ as AuthorizationFilter
    participant EP as EntryPoint / AccessDeniedHandler
    participant CTRL as 컨트롤러

    C->>RID: 요청
    RID->>JWT: MDC 세팅 후 통과
    JWT->>AUTHZ: 토큰 있으면 인증 설정(없으면 그냥 통과)
    alt 경로 규칙 통과
        AUTHZ->>CTRL: 처리
        CTRL-->>C: 정상 응답
    else 인증 없음 / 권한 부족
        AUTHZ->>EP: 예외 위임
        EP-->>C: 401 / 403 JSON
    end
```

`JwtAuthenticationFilter`가 인증만 설정하고 거부는 하지 않는 02-1의 설계가 여기서 의미를 갖는다. 거부 여부는 `AuthorizationFilter`가 경로 규칙으로 판단하고, 실패 시 응답 생성은 예외 처리 핸들러가 맡는다. 관심사가 필터마다 나뉜다.

</br>

## 2. 인가 규칙의 평가 순서

`authorizeHttpRequests`의 경로 규칙은 **위에서 아래로** 평가된다. 처음 매칭되는 규칙이 적용되고 뒤 규칙은 검사하지 않는다. 따라서 규칙은 구체적인 것부터 일반적인 것 순으로 놓는다. 넓은 규칙을 위에 두면 아래의 좁은 규칙이 도달하지 못한다.

이 템플릿은 허용·인증 대상을 명시한 뒤 나머지 모든 요청을 `denyAll`로 막는 화이트리스트 방식을 쓴다. 새 경로를 열려면 규칙을 추가해야 하고, 규칙을 누락한 경로는 자동으로 닫힌다. 기본값이 "명시하지 않으면 닫힌다"이므로 보호되지 않은 채 노출되는 경로가 생기지 않는다.

### 기능이 소유하는 인가 규칙

허용 규칙 중에는 특정 기능에 속하는 것들이 있다. 예를 들어 WebSocket 핸드셰이크 경로나 소셜 로그인 콜백 경로의 허용은 그 기능의 사정이지 중앙 보안 설정의 사정이 아니다. 이런 규칙을 중앙에 직접 쓰면 두 문제가 생긴다. 중앙 설정이 기능 클래스를 알게 되어 기능을 지울 때 중앙도 고쳐야 하고, 기능 토글을 꺼도 그 기능의 경로 허용은 남는다.

그래서 기여 방식을 쓴다. 중앙은 인터페이스 `HttpSecurityCustomizer` 를 정의하고 그 구현 빈 목록을 주입받아 적용만 한다. 각 기능은 자기 패키지에 구현을 두고 자기 경로의 규칙을 스스로 등록한다. 기능을 지우면 구현 빈이 사라져 규칙도 함께 사라지고, 토글이 꺼지면 조건부 빈이라 규칙도 꺼진다. 중앙 설정은 어떤 기능 클래스도 참조하지 않는다.

평가 순서 원칙과 결합하면 등록은 세 구간이 된다.

| 구간 | 등록 주체 | 내용 |
|---|---|---|
| 기본 허용 | 중앙 | ERROR 디스패치 · 인증 모듈 진입 경로 등 좁은 허용 |
| 기능 기여 | 각 기능의 `HttpSecurityCustomizer` | 자기 경로의 좁은 허용·로그인 방식 결선 |
| 최종 잠금 | 중앙 | `/api/v1/**` 인증 요구 · `anyRequest().denyAll()` |

좁은 예외들이 먼저, 넓은 잠금이 마지막이다. `anyRequest()` 뒤에는 어떤 matcher 도 추가할 수 없으므로(구성 시점 예외) 최종 잠금은 물리적으로도 마지막이어야 하고, 기여 구간이 그 앞에 놓인다. 기능 기여들끼리는 서로 다른 경로 프리픽스만 다루므로 적용 순서가 결과에 영향을 주지 않는다.

ERROR 디스패치도 다룬다. 필터 체인이 만든 401/403 응답은 서블릿 컨테이너 입장에서 에러 상태이고, 컨테이너는 이를 처리하려 요청을 내부 에러 페이지 경로로 다시 디스패치한다. 이 재디스패치도 필터 체인을 다시 타므로, 인가 규칙에 걸려 다시 막히면 응답이 꼬인다. 그래서 `DispatcherType.ERROR` 요청은 규칙 최상단에서 허용해 에러 응답이 온전히 도달하게 한다.

</br>

## 3. CORS가 Security 체인에서 처리되는 위치

CORS(Cross-Origin Resource Sharing)는 브라우저가 다른 출처(origin)의 리소스에 접근할 때 서버가 명시적으로 허용해야 하는 정책이다. 허용되지 않은 출처의 요청은 브라우저가 차단한다.

Security 체인에서 CORS는 인가보다 앞에서 처리된다. 브라우저는 실제 요청 전에 `OPTIONS` 메서드로 사전 요청(preflight)을 보내 허용 여부를 확인하는데, 이 요청은 인증 토큰을 싣지 않는다. CORS 처리가 인가 뒤에 있으면 인증 없는 preflight가 인가 단계에서 막혀 CORS 응답 헤더를 받지 못한다. `HttpSecurity`에 CORS를 등록하면 전용 `CorsFilter`가 인가 필터보다 앞에 배치되어 preflight를 먼저 처리한다.

허용 정책은 `CorsConfigurationSource` 빈 하나에 모으고, 허용 출처 목록만 `application.yaml`에서 주입받는다. Part 03의 WebSocket Origin 제한도 같은 출처 목록을 참조하므로, 출처 정보를 단일 소스로 둔다.

</br>

## 4. 401과 403의 처리 경로

인증 실패와 인가 실패는 다른 문제이고 다른 지점에서 처리된다.

| 구분 | 상황 | Security 호출 대상 |
|---|---|---|
| 401 Unauthorized | 인증 미성립. 토큰이 없거나 유효하지 않은데 보호 자원에 접근. | `AuthenticationEntryPoint` |
| 403 Forbidden | 인증은 됐으나 권한 부족. 예: `ROLE_USER`가 관리자 엔드포인트 호출. | `AccessDeniedHandler` |

두 경우 모두 응답 본문은 Part 01의 표준 에러 형식을 따른다. `ErrorResponseWriter`가 `ErrorCode`를 받아 상태 코드·JSON 본문·`X-Request-ID`를 채우므로, EntryPoint와 AccessDeniedHandler는 적절한 `CommonErrorCode`를 골라 넘기기만 한다.

401 안에서도 만료와 무효를 나눈다. EntryPoint는 02-1의 `JwtAuthenticationFilter.EXPIRED_TOKEN_ATTRIBUTE` 표시 유무를 보고, 있으면 `TOKEN_EXPIRED`, 없으면 `UNAUTHORIZED`를 쓴다. 필터가 남긴 만료 표시가 여기서 소비되어, 클라이언트는 재발급이 필요한 만료와 재로그인이 필요한 무효를 응답 코드로 구분받는다.

</br>

## 5. 요구사항 정의

이 문서에서 만드는 것은 다음과 같다.

(1) CORS 허용 출처 목록을 바인딩하는 `CorsProperties`.

(2) 인증 실패(401) 응답을 만드는 `AuthenticationEntryPointImpl`.
- (2-1) 만료 표시가 있으면 `TOKEN_EXPIRED`, 없으면 `UNAUTHORIZED` 코드로 응답한다.

(3) 인가 실패(403) 응답을 만드는 `AccessDeniedHandlerImpl`.
- (3-1) `ACCESS_DENIED` 코드로 응답한다.

(4) 기능이 인가 규칙을 기여하는 확장점 `HttpSecurityCustomizer`.

(5) 이상을 하나로 묶는 `SecurityConfig`.
- (5-1) 세션 정책 `STATELESS`, CSRF 비활성화.
- (5-2) CORS 설정 소스와 이를 참조하는 CORS 활성화.
- (5-3) 기본 허용(ERROR 디스패치·`/api/v1/auth/**`) → 기여 빈 목록 적용 → 최종 잠금(`/api/v1/**` 인증 필요 · 나머지 `denyAll`)의 세 구간 등록.
- (5-4) EntryPoint·AccessDeniedHandler를 예외 처리에 배선.
- (5-5) `JwtAuthenticationFilter`를 `UsernamePasswordAuthenticationFilter` 앞에 삽입.
- (5-6) `PasswordEncoder` 빈 제공.

</br>

## 6. 구현

### `common/config/CorsProperties.java`

CORS 허용 출처 목록을 담는 설정 record. `SecurityConfig`가 주입받으므로 먼저 만든다.

```java
package com.A.B.common.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

import java.util.List;

@ConfigurationProperties(prefix = "cors")
public record CorsProperties(
        List<String> allowedOrigins
) {
}
```

`application.yaml`에서는 다음과 같이 주입된다.

```yaml
cors:
  allowed-origins: ${CORS_ALLOWED_ORIGINS}
```

요구사항 (1)을 충족한다.

`@ConfigurationProperties(prefix = "cors")`: `cors.allowed-origins`를 문자열 리스트로 바인딩. `JwtProperties`와 마찬가지로 `@ConfigurationPropertiesScan`이 빈으로 등록한다.

허용 출처를 환경 변수로 둠: 환경마다 다른 출처를 프로파일 없이 값 주입만으로 바꾼다.

### `config/AuthenticationEntryPointImpl.java`

인증 실패 시 401 응답을 만든다. 02-1의 `JwtAuthenticationFilter.EXPIRED_TOKEN_ATTRIBUTE` 상수를 참조하므로 그 필터 뒤에 만든다.

```java
package com.A.B.config;

import com.A.B.common.exception.CommonErrorCode;
import com.A.B.common.exception.ErrorResponseWriter;
import com.A.B.common.filter.JwtAuthenticationFilter;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class AuthenticationEntryPointImpl implements AuthenticationEntryPoint {

    private final ErrorResponseWriter errorResponseWriter;

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException authException
    ) throws IOException, ServletException {
        boolean expired = request.getAttribute(JwtAuthenticationFilter.EXPIRED_TOKEN_ATTRIBUTE) != null;
        errorResponseWriter.write(response, expired ? CommonErrorCode.TOKEN_EXPIRED : CommonErrorCode.UNAUTHORIZED);
    }
}
```

요구사항 (2)와 (2-1)을 충족한다.

`commence`: 인증되지 않은 요청이 보호 자원에 접근할 때 Security가 호출. `EXPIRED_TOKEN_ATTRIBUTE`가 있으면 `TOKEN_EXPIRED`, 없으면 `UNAUTHORIZED`를 골라 `ErrorResponseWriter`에 넘긴다.

02-1에서 필터가 만료를 attribute로 표시하고 통과시킨 흐름이 여기서 완결된다. 필터는 표시만, EntryPoint는 소비만 한다. 상태 코드(둘 다 401)·본문·`X-Request-ID`는 `ErrorResponseWriter`가 채우므로 EntryPoint는 코드 선택만 책임진다.

### `config/AccessDeniedHandlerImpl.java`

인가 실패 시 403 응답을 만든다.

```java
package com.A.B.config;

import com.A.B.common.exception.CommonErrorCode;
import com.A.B.common.exception.ErrorResponseWriter;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
@RequiredArgsConstructor
public class AccessDeniedHandlerImpl implements AccessDeniedHandler {

    private final ErrorResponseWriter errorResponseWriter;

    @Override
    public void handle(
            HttpServletRequest request,
            HttpServletResponse response,
            AccessDeniedException accessDeniedException
    ) throws IOException, ServletException {
        errorResponseWriter.write(response, CommonErrorCode.ACCESS_DENIED);
    }
}
```

요구사항 (3)과 (3-1)을 충족한다.

`handle`: 인증은 됐으나 권한이 부족한 요청에서 Security가 호출. 만료 여부를 따질 필요가 없으므로 `ACCESS_DENIED` 하나로 응답한다. `ErrorResponseWriter`가 상태 코드를 403으로 세팅한다.

### `common/security/HttpSecurityCustomizer.java`

기능이 인가 규칙을 기여하는 확장점이다. 이 Part 에는 아직 구현이 없다. WebSocket·인증·소셜 로그인 기능이 각자의 Part 에서 자기 규칙을 구현으로 추가한다.

```java
package com.A.B.common.security;

import org.springframework.security.config.annotation.web.builders.HttpSecurity;

public interface HttpSecurityCustomizer {

    void customize(HttpSecurity httpSecurity) throws Exception;
}
```

요구사항 (4)를 충족한다.

`customize(httpSecurity)`: 구현 빈이 `HttpSecurity` 에 자기 규칙(경로 허용, 로그인 방식)을 등록한다. `HttpSecurity` 의 설정 메서드가 검사 예외를 던지므로 시그니처도 `throws Exception` 이다.

### `config/SecurityConfig.java`

앞의 조각들과 02-1의 필터를 하나의 체인으로 묶는다. `CorsProperties`·EntryPoint·AccessDeniedHandler를 주입받으므로 마지막이다.

```java
package com.A.B.config;

import com.A.B.common.config.CorsProperties;
import com.A.B.common.filter.JwtAuthenticationFilter;
import com.A.B.common.security.HttpSecurityCustomizer;
import com.A.B.common.security.JwtTokenProvider;
import jakarta.servlet.DispatcherType;
import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;

import java.util.List;

@Configuration
@EnableWebSecurity
@EnableMethodSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final AuthenticationEntryPointImpl authenticationEntryPoint;
    private final AccessDeniedHandlerImpl accessDeniedHandler;
    private final CorsProperties corsProperties;

    @Bean
    public PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration configuration = new CorsConfiguration();
        configuration.setAllowedOrigins(corsProperties.allowedOrigins());
        configuration.setAllowedMethods(List.of("GET", "POST", "PATCH", "PUT", "DELETE", "OPTIONS"));
        configuration.setAllowedHeaders(List.of("*"));
        configuration.setExposedHeaders(List.of("X-Request-ID"));
        configuration.setAllowCredentials(true);
        configuration.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", configuration);

        return source;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity httpSecurity,
            JwtTokenProvider jwtTokenProvider,
            List<HttpSecurityCustomizer> httpSecurityCustomizers
    ) throws Exception {
        httpSecurity
                .cors(Customizer.withDefaults())

                .csrf(AbstractHttpConfigurer::disable)

                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

                .authorizeHttpRequests(auth -> auth
                        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                        .requestMatchers("/api/v1/auth/**").permitAll()
                );

        for (HttpSecurityCustomizer customizer : httpSecurityCustomizers) {
            customizer.customize(httpSecurity);
        }

        httpSecurity
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/v1/**").authenticated()
                        .anyRequest().denyAll()
                )

                .exceptionHandling(exception -> exception
                        .authenticationEntryPoint(authenticationEntryPoint)
                        .accessDeniedHandler(accessDeniedHandler)
                )

                .addFilterBefore(new JwtAuthenticationFilter(jwtTokenProvider), UsernamePasswordAuthenticationFilter.class);

        return httpSecurity.build();
    }
}
```

요구사항 (5)를 충족한다.

`@EnableWebSecurity`: Spring Security 웹 보안 설정 활성화.

`@EnableMethodSecurity`: `@PreAuthorize` 같은 메서드 수준 인가 활성화. 확인 절의 관리자 엔드포인트 테스트가 쓴다.

`@RequiredArgsConstructor`: `final` 필드 주입 생성자 생성.

`passwordEncoder`: `createDelegatingPasswordEncoder()`로 위임형 인코더 생성. `{bcrypt}...` 접두사로 알고리즘을 식별하므로 알고리즘을 바꿔도 기존 해시와 호환된다. 인증 모듈이 쓸 인코더를 미리 제공한다. 요구사항 (5-6).

`corsConfigurationSource`: 3장의 CORS 정책을 코드로 옮긴 것. 허용 출처는 `corsProperties.allowedOrigins()`로 주입, `setAllowCredentials(true)`로 자격 증명 실은 교차 출처 요청 허용, `setExposedHeaders`로 `X-Request-ID`를 브라우저에 노출, `/api/**` 경로에만 등록. 요구사항 (5-2)의 소스 부분.

`securityFilterChain`: 체인 본체다. `HttpSecurity` 의 각 설정 메서드는 설정 객체를 받는 함수(람다)를 인자로 받는 DSL 이라, `session -> session.sessionCreationPolicy(...)` 는 "세션 설정 객체를 받아 정책을 지정한다"로 읽는다. `AbstractHttpConfigurer::disable` 은 그 함수 자리에 기존 메서드를 그대로 넘기는 메서드 참조다(01-3). 등록 항목은 순서대로 다음과 같다.

- `cors(Customizer.withDefaults())`: 위에서 만든 `CorsConfigurationSource` 빈을 자동으로 찾아 CORS 필터를 켠다. 요구사항 (5-2).
- `csrf(...::disable)`: CSRF를 끈다. 요구사항 (5-1)의 CSRF 부분.
- `sessionManagement(... STATELESS)`: 세션을 만들지 않는다. 요구사항 (5-1)의 세션 부분.
- 첫 `authorizeHttpRequests(...)`: 기본 허용 구간. ERROR 디스패치와 `/api/v1/auth/**`를 허용한다. `/api/v1/auth/**`를 여는 이유는 이 경로가 인증 모듈이 들어올 자리이기 때문이다. 로그인·재발급처럼 토큰 없이 접근해야 하는 엔드포인트가 이 경로 아래 놓이므로 열어 둔다.
- `for (HttpSecurityCustomizer ...)`: 기능 기여 구간. `List` 주입은 구현 빈이 하나도 없으면 빈 목록이 되므로, 아직 구현이 없는 이 Part 에서도 그대로 동작한다. 이후 Part 의 기능들이 여기로 자기 규칙을 싣는다.
- 두 번째 `authorizeHttpRequests(...)`: 최종 잠금 구간. `/api/v1/**`는 인증을 요구하고, 나머지는 `denyAll`로 막는다. 2장의 세 구간이 완성된다. 요구사항 (5-3).
- `exceptionHandling(...)`: 6.2·6.3에서 만든 EntryPoint와 AccessDeniedHandler를 배선한다. 요구사항 (5-4).
- `addFilterBefore(new JwtAuthenticationFilter(...), UsernamePasswordAuthenticationFilter.class)`: 02-1의 필터를 표준 인증 필터 앞에 삽입한다. 요구사항 (5-5).

`JwtAuthenticationFilter`를 `UsernamePasswordAuthenticationFilter` 앞에 두는 이유는, JWT로 이미 인증을 마친 요청이 폼 로그인 필터의 처리 대상이 되지 않게 하기 위해서다. JWT 필터가 먼저 `SecurityContext`를 채우면 뒤의 인가 필터가 그 인증 정보를 그대로 활용한다. 필터를 빈이 아니라 `new`로 생성해 삽입하는 것은 02-1에서 설명한 대로 배치 통제를 설정에 두기 위해서다. `JwtTokenProvider`는 메서드 파라미터로 주입받아 필터 생성에 넘긴다.

</br>

## 7. 확인

Part 01의 테스트 원칙에 따라, 인프라 없이 도는 단위·슬라이스 테스트는 기본 `test` 태스크로, 실 DB가 필요한 통합 테스트는 `integration` 태그를 붙여 `integrationTest` 태스크로 분리한다.

### `common/security/JwtTokenProviderTest.java` (단위)

`JwtTokenProvider`는 스프링 컨텍스트 없이 순수 자바 객체로 검증할 수 있다. DB도 웹 계층도 필요 없으므로 단위 테스트다.

```java
package com.A.B.common.security;

import com.A.B.common.config.JwtProperties;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.ExpiredJwtException;
import io.jsonwebtoken.JwtException;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.time.Duration;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

@DisplayName("JwtTokenProvider 단위 테스트")
class JwtTokenProviderTest {

    private static final String SECRET = "test-secret-key-that-is-at-least-32-bytes-long";

    private final JwtTokenProvider jwtTokenProvider = new JwtTokenProvider(
            new JwtProperties(SECRET, Duration.ofMinutes(30), Duration.ofDays(14))
    );

    @Test
    @DisplayName("발급한 토큰에서 사용자 정보를 그대로 복원한다")
    void createAccessToken_thenParse_returnsSubjectAndRoles() {
        String token = jwtTokenProvider.createAccessToken("42", List.of("ROLE_USER", "ROLE_ADMIN"));

        Claims claims = jwtTokenProvider.parse(token);

        assertThat(jwtTokenProvider.getSubject(claims)).isEqualTo("42");
        assertThat(jwtTokenProvider.getRoles(claims)).containsExactly("ROLE_USER", "ROLE_ADMIN");
    }

    @Test
    @DisplayName("만료된 토큰은 거부한다")
    void parse_withExpiredToken_throwsExpiredJwtException() {
        JwtTokenProvider expiredProvider = new JwtTokenProvider(
                new JwtProperties(SECRET, Duration.ofSeconds(-60), Duration.ofDays(14))
        );

        String expiredToken = expiredProvider.createAccessToken("42", List.of("ROLE_USER"));

        assertThatThrownBy(() -> jwtTokenProvider.parse(expiredToken))
                .isInstanceOf(ExpiredJwtException.class);
    }

    @Test
    @DisplayName("허용 시계 오차 이내의 토큰은 통과시킨다")
    void parse_withinClockSkew_succeeds() {
        JwtTokenProvider justExpiredProvider = new JwtTokenProvider(
                new JwtProperties(SECRET, Duration.ofSeconds(-1), Duration.ofDays(14))
        );

        String token = justExpiredProvider.createAccessToken("42", List.of("ROLE_USER"));

        assertThat(jwtTokenProvider.parse(token).getSubject()).isEqualTo("42");
    }

    @Test
    @DisplayName("변조된 토큰은 거부한다")
    void parse_withTamperedToken_throwsJwtException() {
        String token = jwtTokenProvider.createAccessToken("42", List.of("ROLE_USER"));
        String tampered = token.substring(0, token.length() - 2) + "xx";

        assertThatThrownBy(() -> jwtTokenProvider.parse(tampered))
                .isInstanceOf(JwtException.class);
    }

    @Test
    @DisplayName("다른 키로 서명된 토큰은 거부한다")
    void parse_withDifferentSecret_throwsJwtException() {
        String token = jwtTokenProvider.createAccessToken("42", List.of("ROLE_USER"));

        JwtTokenProvider otherProvider = new JwtTokenProvider(
                new JwtProperties("another-secret-key-that-is-at-least-32-bytes!!", Duration.ofMinutes(30), Duration.ofDays(14))
        );

        assertThatThrownBy(() -> otherProvider.parse(token))
                .isInstanceOf(JwtException.class);
    }
}
```

다섯 테스트가 02-1의 `JwtTokenProvider`가 보장해야 할 불변식을 검증한다.

- `createAccessToken_thenParse_returnsSubjectAndRoles` — 발급한 토큰을 다시 파싱하면 `subject`와 `roles`가 그대로 복원된다. 발급·검증의 왕복이 손실 없이 동작함을 확인한다.
- `parse_withExpiredToken_throwsExpiredJwtException` — clock skew(30초)를 넘겨 `-60`초 만료로 발급한 토큰은 `ExpiredJwtException`을 던진다. 만료가 무효와 구분되어 전파됨을 확인한다.
- `parse_withinClockSkew_succeeds` — `-1`초로 만료된, 즉 스큐 이내의 토큰은 검증을 통과한다. clock skew 허용치가 실제로 동작함을 확인한다.
- `parse_withTamperedToken_throwsJwtException` — 토큰 끝을 변조하면 `JwtException`을 던진다. 위조 방지가 서명으로 성립함을 확인한다.
- `parse_withDifferentSecret_throwsJwtException` — 다른 비밀 키로 만든 파서는 이 토큰을 거부한다. 서명 검증이 비밀 키에 묶여 있음을 확인한다.

컨텍스트를 띄우지 않고 `JwtProperties`를 직접 주입하므로 밀리초 단위로 끝난다. 만료 시나리오는 실제 시간을 기다리는 대신 만료 기간을 음수로 주어 즉시 만료시킨다.

### `security/SecurityIntegrationTest.java` (통합)

필터 체인·인가 규칙·EntryPoint·AccessDeniedHandler의 협력은 실제 스프링 컨텍스트를 띄우고 HTTP 요청을 흘려 봐야 확인된다. 전체 컨텍스트를 올리는 통합 테스트 설정은 Part 01의 `IntegrationTestSupport`(`@SpringBootTest`·`@AutoConfigureMockMvc`·`@Tag("integration")`·`@ActiveProfiles("local")`를 묶은 추상 베이스)에 모여 있으므로, 이를 상속해 재사용한다. 이 테스트는 읽기 전용이라 베이스의 `DatabaseCleanup` 실행은 실질적으로 no-op이지만, 풀 컨텍스트 통합 테스트의 공통 구성을 그대로 공유하기 위해 같은 베이스를 상속한다.

> **🔧 [MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)**
> 서버를 실제 포트에 띄우지 않고 Spring MVC 의 요청 처리 경로를 그대로 태워 보는 테스트 도구다. `perform(get(...))` 으로 요청을 만들고, `andExpect(status().isOk())` 처럼 상태·헤더·본문 검증을 이어 붙인다. `jsonPath("$.error.code")` 는 응답 JSON 에서 경로로 값을 꺼내는 표현식이다. 필터 체인까지 포함해 돌므로 이 문서의 401/403 경로 검증에 맞는다.

```java
package com.A.B.security;

import com.A.B.common.config.JwtProperties;
import com.A.B.common.security.JwtTokenProvider;
import com.A.B.support.IntegrationTestSupport;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.Import;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Duration;
import java.util.List;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.header;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@Import(SecurityIntegrationTest.TestProtectedController.class)
@DisplayName("보안 필터·인가 통합 테스트")
class SecurityIntegrationTest extends IntegrationTestSupport {

    @Autowired
    private JwtTokenProvider jwtTokenProvider;

    @Autowired
    private JwtProperties jwtProperties;

    @RestController
    static class TestProtectedController {

        @GetMapping("/api/v1/ping")
        public String ping() {
            return "pong";
        }

        @GetMapping("/api/v1/admin")
        @PreAuthorize("hasRole('ADMIN')")
        public String admin() {
            return "admin";
        }
    }

    @Test
    @DisplayName("인증 없이 보호 자원에 접근하면 차단한다")
    void protectedEndpoint_withoutToken_returns401() throws Exception {
        mockMvc.perform(get("/api/v1/ping"))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.error.code").value("UNAUTHORIZED"))
                .andExpect(header().exists("X-Request-ID"))
                .andExpect(jsonPath("$.meta.requestId").isNotEmpty());
    }

    @Test
    @DisplayName("만료된 토큰의 접근은 차단한다")
    void protectedEndpoint_withExpiredToken_returnsTokenExpired() throws Exception {
        JwtTokenProvider expiredProvider = new JwtTokenProvider(
                new JwtProperties(jwtProperties.secretKey(), Duration.ofSeconds(-60), Duration.ofDays(14))
        );
        String expiredToken = expiredProvider.createAccessToken("1", List.of("ROLE_USER"));

        mockMvc.perform(get("/api/v1/ping").header("Authorization", "Bearer " + expiredToken))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.error.code").value("TOKEN_EXPIRED"));
    }

    @Test
    @DisplayName("유효한 토큰이면 보호 자원을 허용한다")
    void protectedEndpoint_withUserToken_returns200() throws Exception {
        String token = jwtTokenProvider.createAccessToken("1", List.of("ROLE_USER"));

        mockMvc.perform(get("/api/v1/ping").header("Authorization", "Bearer " + token))
                .andExpect(status().isOk());
    }

    @Test
    @DisplayName("권한이 부족하면 접근을 차단한다")
    void adminEndpoint_withUserToken_returns403() throws Exception {
        String token = jwtTokenProvider.createAccessToken("1", List.of("ROLE_USER"));

        mockMvc.perform(get("/api/v1/admin").header("Authorization", "Bearer " + token))
                .andExpect(status().isForbidden())
                .andExpect(jsonPath("$.error.code").value("ACCESS_DENIED"));
    }

    @Test
    @DisplayName("권한이 충분하면 접근을 허용한다")
    void adminEndpoint_withAdminToken_returns200() throws Exception {
        String token = jwtTokenProvider.createAccessToken("1", List.of("ROLE_ADMIN"));

        mockMvc.perform(get("/api/v1/admin").header("Authorization", "Bearer " + token))
                .andExpect(status().isOk());
    }
}
```

`mockMvc`는 베이스가 주입해 두므로 이 클래스는 `JwtTokenProvider`·`JwtProperties`만 추가로 주입받는다. `@Import`로 테스트 전용 컨트롤러를 컨텍스트에 넣는다. `/api/v1/ping`은 인증만 필요한 엔드포인트, `/api/v1/admin`은 `@PreAuthorize("hasRole('ADMIN')")`로 관리자 권한을 요구하는 엔드포인트로, 후자가 `@EnableMethodSecurity`의 동작을 검증한다.

다섯 테스트가 이 문서에서 배선한 체인 전체를 훑는다.

- `protectedEndpoint_withoutToken_returns401` — 토큰 없이 보호 경로에 접근하면 401, 코드는 `UNAUTHORIZED`다. 여기에 더해 `X-Request-ID` 헤더와 응답 본문의 `meta.requestId`가 존재하는지 확인한다. Part 01의 요청 추적이 인증 실패 응답에도 실려 나감을 검증하는 부분이다.
- `protectedEndpoint_withExpiredToken_returnsTokenExpired` — 만료 토큰이면 401이되 코드는 `TOKEN_EXPIRED`다. 필터의 만료 표시 → EntryPoint의 코드 구분 흐름을 끝까지 검증한다.
- `protectedEndpoint_withUserToken_returns200` — 유효 토큰이면 통과한다.
- `adminEndpoint_withUserToken_returns403` — `ROLE_USER`가 관리자 경로에 접근하면 403, 코드는 `ACCESS_DENIED`다. 인증은 됐으나 인가에서 막히는 403 경로를 검증한다.
- `adminEndpoint_withAdminToken_returns200` — `ROLE_ADMIN`이면 관리자 경로를 통과한다.

401(`UNAUTHORIZED`)·401(`TOKEN_EXPIRED`)·403(`ACCESS_DENIED`)·200의 네 결과가 모두 나타나므로, 4장에서 나눈 실패 경로가 실제로 갈라져 동작함이 확인된다.

### 실행 방법

단위 테스트는 인프라 없이 실행한다. 기본 `test` 태스크는 `integration` 태그를 제외하므로 DB나 외부 의존 없이 끝난다.

```bash
./gradlew test
```

통합 테스트는 실 DB가 필요하다. `@SpringBootTest`가 컨텍스트를 올릴 때 JPA·Flyway가 실제 DB에 연결하기 때문이다. 실행 조건은 두 가지뿐이다 — `.env.local` 이 작성되어 있고, 의존 서비스가 떠 있으면 된다. `local` 프로파일이 `.env.local` 에서 DB 접속 정보를 읽으므로 별도의 환경변수 주입은 없다.

```bash
docker compose -f scripts/local/docker-compose.yml up -d
./gradlew integrationTest
```

`test`와 `integrationTest`를 나누는 이유는 실행 성격이 다르기 때문이다. 단위 테스트는 오프라인에서 즉시 돌고, 통합 테스트는 실 엔진을 붙여 컨텍스트·스키마·필터 체인을 있는 그대로 검증한다.

IDE 실행은 위임 방식에 주의한다. IntelliJ 는 클래스 옆 실행 버튼을 Gradle `test` 태스크로 위임하는데, `test` 는 `integration` 태그를 제외하므로 통합 테스트 클래스에서 "No matching tests" 가 된다. 두 가지 방법이 있다.

- Gradle 도구창의 `Tasks > verification > integrationTest` 로 실행한다.
- `Settings > Build Tools > Gradle > Run tests using` 을 `IntelliJ IDEA` 로 바꾸면 태그 필터를 거치지 않아 클래스·메서드 단위 실행 버튼이 동작한다.

이로써 스테이트리스 인증의 토대가 완성된다. 토큰의 발급·검증, 매 요청의 인증 필터, 경로별 인가 규칙, 401/403 실패 응답이 하나의 필터 체인으로 묶였고 단위·통합 테스트로 검증되었다. `/api/v1/auth/**`로 열어 둔 자리에 실제 인증 모듈을 추가하는 것은 이 토대 위에서 진행된다.
