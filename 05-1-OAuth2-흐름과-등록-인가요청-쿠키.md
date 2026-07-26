## INTRO

Part 04 에서 자사 로그인을 완성했다. 아이디·비밀번호로 `Member` 를 만들고 `AuthenticationManager` 로 검증한 뒤 JWT 와 Refresh Token 을 발급하는 경로다. 소셜 로그인은 비밀번호를 직접 받지 않고 외부 provider 에게 인증을 위임한다.

OAuth2 는 사용자의 비밀번호를 대신 받지 않고 자원 접근 권한만 위임받는 표준 프레임워크다(RFC 6749). 사용자는 provider(구글·카카오 등)에서 로그인하고, 우리 서버는 그 결과로 받은 인가 코드를 access token 으로 교환한다. 서버는 사용자의 provider 비밀번호를 보지 않는다. 이 access token 으로 provider 의 프로필(UserInfo)을 조회해 회원을 식별하는 것이 소셜 로그인이다.

이 위임 방식이 OAuth2 인가 코드 그랜트(Authorization Code Grant)이며, Spring Security 는 `spring-security-oauth2-client` 로 흐름 대부분을 이미 구현해 둔다. 문제는 이 템플릿이 세션 없는 스테이트리스 서버라는 점이다. 표준 구현은 인가 요청 상태를 세션에 저장하는데, 세션이 없으니 그 상태를 다른 방식으로 왕복시켜야 한다. 이번 글은 OAuth2 흐름과 provider 등록, 인가 요청을 쿠키로 왕복시키는 저장소를 다룬다.

> 📎 참고
> - [RFC 6749 — OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
> - [Spring Security — OAuth 2.0 Login](https://docs.spring.io/spring-security/reference/servlet/oauth2/login.html)
> - provider 콘솔: [Google](https://console.cloud.google.com/apis/credentials) · [Kakao Developers](https://developers.kakao.com) · [Naver Developers](https://developers.naver.com) · [GitHub Developer settings](https://github.com/settings/developers)

**이 문서의 위치**

```mermaid
flowchart LR
  LOGIN([로그인]) --> LOCAL[자사 · AuthService · AuthenticationManager]
  LOGIN --> SOCIAL[소셜 · OAuth2 · OAuth2MemberService]
  LOCAL --> MEMBER[Member 허브]
  SOCIAL --> MEMBER
  MEMBER --> TOKEN[AuthTokenService · access + refresh]
  TOKEN --> STORE[RefreshTokenStore · RDB / Redis]
  STORE -. 재발급·회전·재사용 탐지 .-> TOKEN
  classDef now fill:#ffe08a,stroke:#d4a017,stroke-width:3px,color:#111;
  class SOCIAL now
```

외부 provider 에게 인증을 위임하는 소셜 로그인 경로의 등록·인가요청 왕복을 만든다.

</br>

## 목차

- [1. OAuth2 인가 코드 그랜트 흐름](#1-oauth2-인가-코드-그랜트-흐름)
- [2. spring-security-oauth2-client 의 역할 분담](#2-spring-security-oauth2-client-의-역할-분담)
- [3. 스테이트리스 서버의 인가 요청 보관 문제](#3-스테이트리스-서버의-인가-요청-보관-문제)
- [4. 요구사항 정의](#4-요구사항-정의)
- [5. 의존성과 설정](#5-의존성과-설정)
- [6. Properties 정의](#6-properties-정의)
- [7. ClientRegistration 등록](#7-clientregistration-등록)
- [8. 쿠키 기반 인가 요청 저장소](#8-쿠키-기반-인가-요청-저장소)

</br>

## 1. OAuth2 인가 코드 그랜트 흐름

소셜 로그인은 사용자가 provider(구글·카카오 등)에게 로그인하고, provider 가 발급한 코드를 서버가 받아 그 사용자의 프로필을 조회하는 절차다. 표준 이름은 OAuth2 Authorization Code Grant 이며, 브라우저를 매개로 다음 순서로 진행한다.

![OAuth2 인가 코드 그랜트 — 전체 흐름](asset/oauth2-flow.png)

이 흐름은 두 번의 리다이렉트로 이루어진다. 첫 번째 `/oauth2/authorization/{provider}` 는 로그인 시작점으로, 서버가 인가 요청을 만들어 provider 로 보낸다. 두 번째 `/login/oauth2/code/{provider}` 는 콜백으로, provider 가 발급한 인가 코드를 들고 돌아오며 이 경로가 각 provider 콘솔에 등록하는 redirect URI 다.

콜백에서 서버는 인가 코드를 access token 으로 교환하고(백채널), 그 토큰으로 provider 의 UserInfo 엔드포인트를 호출해 사용자 프로필을 얻는다. 이 프로필로 회원을 조회·생성하고 서비스의 JWT 를 발급한다. provider 인증의 결과는 언제나 같은 `Member` 허브로 이어진다.

`state` 파라미터는 CSRF 방지값이다. 서버가 인가 요청에 실어 보낸 `state` 가 콜백으로 그대로 돌아와야 유효한 흐름으로 인정한다. 이 `state` 를 포함한 인가 요청 상태를 첫 리다이렉트와 콜백 사이에 보관해야 하며, 이 지점이 스테이트리스 서버에서 문제가 된다(3장).

이 흐름 전체를 우리가 다 만드는 것은 아니다. 어느 단계가 라이브러리 몫이고 어느 지점만 우리 코드가 개입하는지를 나누면 다음과 같다.

![OAuth2 전체 구현 흐름 — 클라이언트 · WAS · 라이브러리](asset/oauth2-three-lane.png)

가운데 파란 박스만 우리가 작성하며, 각 박스는 왼쪽 표준 단계의 확장점에 대체(`implements`)·확장(`extends`)·빈 구성으로 꽂힌다. 인가 요청 생성이나 인가 코드→토큰 교환처럼 파란 박스가 없는 단계는 기본 구현 그대로 돈다. 각 확장점의 역할 분담은 다음 절에서 정리한다.

</br>

## 2. spring-security-oauth2-client 의 역할 분담

위 흐름을 전부 직접 구현하지 않는다. `spring-security-oauth2-client` 스타터가 필터·엔드포인트·토큰 교환·UserInfo 조회를 표준으로 제공하고, 채워 넣는 것은 몇 개의 확장 지점뿐이다. 이 템플릿이 다루는 구성 요소는 다음과 같이 나뉜다.

| 구성 요소 | 역할 | 이번 Part 에서 |
|---|---|---|
| `ClientRegistrationRepository` | provider별 endpoint·client-id·scope 등록 정보 보관 | 직접 구성(7장) |
| `AuthorizationRequestRepository` | 인가 요청 상태를 시작~콜백 사이에 보관 | 쿠키 구현으로 교체(8장) |
| `OAuth2UserService` | access token 으로 UserInfo 조회 후 principal 생성 | 확장(05-2) |
| `AuthenticationSuccessHandler` | 인증 성공 후 처리(JWT 발급·리다이렉트) | 직접 구현(05-2) |
| `AuthenticationFailureHandler` | 인증 실패 후 처리 | 직접 구현(05-2) |

토큰 교환(인가 코드 → access token)과 콜백 필터(`OAuth2LoginAuthenticationFilter`) 같은 배관은 스타터가 담당한다. 이번 글에서는 provider 등록(`ClientRegistrationRepository`)과 인가 요청 저장소(`AuthorizationRequestRepository`) 두 가지를 구현한다.

</br>

## 3. 스테이트리스 서버의 인가 요청 보관 문제

`AuthorizationRequestRepository` 의 기본 구현은 `HttpSessionOAuth2AuthorizationRequestRepository` 로, 인가 요청을 HTTP 세션에 저장한다. 첫 리다이렉트에서 세션에 넣고, 콜백에서 세션으로부터 꺼내 `state` 를 검증한다.

이 템플릿은 Part 02 에서 세션 정책을 `STATELESS` 로 고정했다. 서버가 세션을 만들지 않으므로 기본 구현이 인가 요청을 저장할 곳이 없다. 첫 리다이렉트와 콜백은 별개의 요청이고, 그 사이 상태를 서버 메모리에 두지 않으려면 상태를 브라우저에 실어 왕복시켜야 한다. 그래서 인가 요청을 쿠키에 담아 첫 리다이렉트 응답에 싣고, 콜백 요청이 그 쿠키를 도로 가져온다.

문제는 쿠키가 클라이언트 제어값이라는 점이다. 인가 요청에는 `state`·`redirectUri` 등 인증 흐름의 무결성에 직결되는 값이 들어 있어, 위조된 쿠키를 그대로 신뢰하면 CSRF 방어가 무너진다. 따라서 쿠키에 담되 서버만 만들 수 있는 서명을 함께 실어, 콜백에서 서명을 재검증해 위조를 걸러낸다.

서명은 HMAC-SHA256 을 쓴다. 재구성에 필요한 필드만 JSON 으로 직렬화하고, 그 바이트열을 서버 시크릿 키로 HMAC 서명해 `base64url(json).base64url(hmac)` 형태로 쿠키에 담는다. 콜백에서는 JSON 을 다시 서명해 쿠키의 서명과 상수 시간 비교로 일치를 확인한다. 서명이 다르면 위조로 간주하고 무시한다.

> **🔧 무서명 Java 직렬화를 쓰지 않는 이유**
> Spring 예제 중에는 `OAuth2AuthorizationRequest` 를 Java 직렬화해 Base64 로 쿠키에 담는 방식이 흔하다. 이 방식은 두 가지 문제가 있다. 첫째, 서명이 없어 쿠키 위조를 막지 못한다. 둘째, 역직렬화 대상이 클라이언트가 준 바이트열이므로, 신뢰할 수 없는 입력을 역직렬화하는 잘 알려진 취약점(gadget chain)에 노출된다. 이 템플릿은 필요한 필드만 JSON 으로 담고 HMAC 으로 서명해 두 문제를 함께 피한다.
>
> 📎 참고: [OWASP - Deserialization of untrusted data](https://owasp.org/www-community/vulnerabilities/Deserialization_of_untrusted_data)

</br>

## 4. 요구사항 정의

이 문서에서 만드는 것은 다음과 같다.

(1) `spring-security-oauth2-client` 의존성과 소셜 로그인 설정 키(`app.oauth2`·`app.auth.social`)를 `application.yml`·`.env.example` 에 추가한다.

(2) 성공·실패 리다이렉트 URL 과 provider별 client-id/secret 을 담는 `OAuth2Properties` 를 정의한다.

(3) `ClientRegistration` 을 등록한다. Google·GitHub 은 `CommonOAuth2Provider` 기본값으로, Kakao·Naver 는 endpoint 를 직접 지정하며, client-id 가 비어 있는 provider 는 건너뛴다.

(4) 인가 요청을 HMAC-SHA256 서명 JSON 쿠키로 왕복시키는 `AuthorizationRequestRepository` 를 구현한다. 서명이 일치하지 않으면 인가 요청을 무효로 본다.

소셜 로그인 배선 전체는 `app.auth.social.enabled=true` 일 때만 로드되며, 꺼져 있으면 자사 로그인만으로 정상 기동한다.

</br>

## 5. 의존성과 설정

### `build.gradle` (수정)

```gradle
plugins {
	id 'java'
	id 'org.springframework.boot' version '3.5.16'
	id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.A.B'
version = '0.0.1-SNAPSHOT'

java {
	toolchain {
		languageVersion = JavaLanguageVersion.of(21)
	}
}

repositories {
	mavenCentral()
}

dependencies {
	/** Spring Boot Starters */
	implementation 'org.springframework.boot:spring-boot-starter-web'
	implementation 'org.springframework.boot:spring-boot-starter-security'
	implementation 'org.springframework.boot:spring-boot-starter-oauth2-client'
	implementation 'org.springframework.boot:spring-boot-starter-validation'
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
	implementation 'org.springframework.boot:spring-boot-starter-data-redis'
	implementation 'org.springframework.boot:spring-boot-starter-websocket'

	/** DB & Migration */
	implementation 'org.flywaydb:flyway-core'

	/** PostgreSQL */
	runtimeOnly 'org.postgresql:postgresql'
	implementation 'org.flywaydb:flyway-database-postgresql'

	/** MySQL */
	// runtimeOnly 'com.mysql:mysql-connector-j'
	// implementation 'org.flywaydb:flyway-mysql'

	/** JWT */
	implementation 'io.jsonwebtoken:jjwt-api:0.12.6'
	runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.12.6'
	runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.12.6'

	/** Lombok */
	compileOnly 'org.projectlombok:lombok'
	annotationProcessor 'org.projectlombok:lombok'

	/** Annotation Processor */
	annotationProcessor 'org.springframework.boot:spring-boot-configuration-processor'

	/** Test */
	testImplementation 'org.springframework.boot:spring-boot-starter-test'
	testImplementation 'org.springframework.security:spring-security-test'
	testCompileOnly 'org.projectlombok:lombok'
	testAnnotationProcessor 'org.projectlombok:lombok'
	testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

tasks.withType(JavaCompile).configureEach {
	options.compilerArgs += ['-Xlint:deprecation', '-Xlint:removal']
}

// 기본 test 는 인프라 없는 단위/슬라이스만 실행(빠름·오프라인). DB 필요 테스트는 'integration' 태그로 분리.
tasks.named('test') {
	useJUnitPlatform {
		excludeTags 'integration'
	}
}

// 실 DB(Postgres/MySQL) + Flyway 로 마이그레이션·스키마까지 검증하는 통합 테스트.
// CI/CD 에서 DB_URL·DB_USERNAME·DB_PASSWORD 를 env 로 주입하고 실행: ./gradlew integrationTest
tasks.register('integrationTest', Test) {
	description = '실 DB 를 붙여 실행하는 통합 테스트(@Tag("integration"))'
	group = 'verification'
	// Gradle 9부터 커스텀 Test 태스크는 test 소스셋을 관례로 물려받지 않으므로 명시 연결
	testClassesDirs = sourceSets.test.output.classesDirs
	classpath = sourceSets.test.runtimeClasspath
	useJUnitPlatform {
		includeTags 'integration'
	}
	shouldRunAfter tasks.named('test')
}
```

요구사항 (1) 의 의존성 부분을 충족한다.

`spring-boot-starter-oauth2-client`: OAuth2 클라이언트 필터·엔드포인트·`ClientRegistration` API 를 제공한다.

### `application.yml` (수정)

```yaml
spring:
  application:
    name: spring-template

  profiles:
    default: local

  # 환경별 설정은 각 application-{env}.yml 이 자기 .env.{env} 를 import 한다(local↔.env.local, prod↔.env.prod).

  lifecycle:
    timeout-per-shutdown-phase: 20s

  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: validate

  flyway:
    baseline-on-migrate: true
    locations: classpath:db/migration/{vendor}

server:
  shutdown: graceful

jwt:
  secret-key: ${JWT_SECRET_KEY}
  access-expiration: 1h
  refresh-expiration: 14d

cors:
  allowed-origins: ${CORS_ALLOWED_ORIGINS}

app:
  websocket:
    enabled: ${WEBSOCKET_ENABLED}
  refresh-token:
    store: ${REFRESH_TOKEN_STORE}
    cookie:
      name: refresh_token
      # reissue/logout에만 쿠키가 실리도록 auth 경로로 좁힌다
      path: /api/v1/auth
  oauth2:
    success-redirect-uri: ${OAUTH2_SUCCESS_REDIRECT_URI}
    failure-redirect-uri: ${OAUTH2_FAILURE_REDIRECT_URI}
    google:
      client-id: ${GOOGLE_CLIENT_ID}
      client-secret: ${GOOGLE_CLIENT_SECRET}
    kakao:
      client-id: ${KAKAO_CLIENT_ID}
      client-secret: ${KAKAO_CLIENT_SECRET}
    naver:
      client-id: ${NAVER_CLIENT_ID}
      client-secret: ${NAVER_CLIENT_SECRET}
    github:
      client-id: ${GITHUB_CLIENT_ID}
      client-secret: ${GITHUB_CLIENT_SECRET}
  auth:
    local:
      enabled: ${AUTH_LOCAL_ENABLED}
    social:
      enabled: ${AUTH_SOCIAL_ENABLED}
```

`app.oauth2.*`: Spring Security 표준 `spring.security.oauth2.client.registration.*` 키를 쓰지 않고 자체 키로 받는다. Kakao·Naver 는 endpoint 를 직접 등록해야 하고, provider별 skip 규칙을 코드에서 통제하려 등록 정보를 직접 구성하기 때문이다(7장). 활성 여부는 `app.auth.social.enabled` 토글로 따로 받는다.

`${VAR}`: 모두 환경변수로 주입하며 폴백 없이 fail-fast 한다.

### `.env.example` (수정)

```
# Database
DB_URL=jdbc:postgresql://localhost:5432/template
DB_USERNAME=mydatabase
DB_PASSWORD=mydatabase

# JWT (HS256, 32 bytes 이상)
JWT_SECRET_KEY=

# Web
CORS_ALLOWED_ORIGINS=http://localhost:3000

# Feature toggles
WEBSOCKET_ENABLED=true
REFRESH_TOKEN_STORE=rdb
AUTH_LOCAL_ENABLED=true
AUTH_SOCIAL_ENABLED=false

# Redis (REFRESH_TOKEN_STORE=redis 일 때 사용)
REDIS_HOST=localhost
REDIS_PORT=6379

# OAuth2 (AUTH_SOCIAL_ENABLED=true 일 때 사용)
OAUTH2_SUCCESS_REDIRECT_URI=http://localhost:3000/oauth/callback
OAUTH2_FAILURE_REDIRECT_URI=http://localhost:3000/oauth/failure
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
KAKAO_CLIENT_ID=
KAKAO_CLIENT_SECRET=
NAVER_CLIENT_ID=
NAVER_CLIENT_SECRET=
GITHUB_CLIENT_ID=
GITHUB_CLIENT_SECRET=
```

요구사항 (1) 을 충족한다.

`OAUTH2_SUCCESS_REDIRECT_URI`·`OAUTH2_FAILURE_REDIRECT_URI`: provider 가 아니라 로그인 결과를 보여줄 프론트엔드 URL 이다.

콘솔에서 client-id/secret 을 발급받는 절차와 콜백 URL(`http://localhost:8080/login/oauth2/code/{provider}`) 등록 방법은 소스 저장소의 `OAUTH2.md` 에 provider별로 정리돼 있다.

</br>

## 6. Properties 정의

### `modules/auth/oauth2/config/OAuth2Properties.java`

```java
package com.A.B.modules.auth.oauth2.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.oauth2")
public record OAuth2Properties(
        String successRedirectUri,
        String failureRedirectUri,
        Provider google,
        Provider kakao,
        Provider naver,
        Provider github
) {
    public record Provider(
            String clientId,
            String clientSecret
    ) {
    }
}
```

요구사항 (2) 를 충족한다.

`prefix = "app.oauth2"`: 성공·실패 리다이렉트 URL 과 provider별 client-id/secret 을 한곳에서 받는다. 소셜 로그인이 곧 OAuth2 이므로 모든 소셜 설정을 `app.oauth2` 아래로 모으고, 활성 여부만 `app.auth.social.enabled` 로 분리해 `@ConditionalOnProperty` 가 읽는다.

`@ConfigurationProperties`: 선언만 하면 Part 01 의 `@ConfigurationPropertiesScan` 이 빈으로 등록하므로 별도 배선이 없다.

</br>

## 7. ClientRegistration 등록

`ClientRegistration` 은 provider 하나의 등록 정보(client-id/secret, 인가·토큰·UserInfo endpoint, scope 등)를 담은 객체다. `ClientRegistrationRepository` 는 그 모음이며, OAuth2 클라이언트 필터가 `{registrationId}` 로 조회한다. Google·GitHub 은 `CommonOAuth2Provider` 열거형이 endpoint 를 기본 제공하고, Kakao·Naver 는 없어 endpoint 와 `userNameAttributeName` 을 직접 지정한다.

### `modules/auth/oauth2/config/OAuth2ClientRegistrationConfig.java`

```java
package com.A.B.modules.auth.oauth2.config;

import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.oauth2.client.CommonOAuth2Provider;
import org.springframework.security.oauth2.client.registration.ClientRegistration;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;
import org.springframework.security.oauth2.client.registration.InMemoryClientRegistrationRepository;
import org.springframework.security.oauth2.core.AuthorizationGrantType;
import org.springframework.security.oauth2.core.ClientAuthenticationMethod;
import org.springframework.util.StringUtils;

import java.util.ArrayList;
import java.util.List;
import java.util.function.Function;

@Configuration
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class OAuth2ClientRegistrationConfig {

    private static final String REDIRECT_URI = "{baseUrl}/login/oauth2/code/{registrationId}";

    private final OAuth2Properties oAuth2Properties;

    @Bean
    public ClientRegistrationRepository clientRegistrationRepository() {
        List<ClientRegistration> registrations = new ArrayList<>();
        addIfConfigured(registrations, oAuth2Properties.google(), this::googleRegistration);
        addIfConfigured(registrations, oAuth2Properties.github(), this::githubRegistration);
        addIfConfigured(registrations, oAuth2Properties.naver(), this::naverRegistration);
        addIfConfigured(registrations, oAuth2Properties.kakao(), this::kakaoRegistration);

        if (registrations.isEmpty()) {
            throw new IllegalStateException("소셜 로그인이 활성화되었으나 구성된 Provider가 없습니다.");
        }

        return new InMemoryClientRegistrationRepository(registrations);
    }

    private void addIfConfigured(
            List<ClientRegistration> registrations,
            OAuth2Properties.Provider provider,
            Function<OAuth2Properties.Provider, ClientRegistration> factory
    ) {
        if (provider != null && StringUtils.hasText(provider.clientId())) {
            registrations.add(factory.apply(provider));
        }
    }

    private ClientRegistration googleRegistration(OAuth2Properties.Provider provider) {
        return CommonOAuth2Provider.GOOGLE.getBuilder("google")
                .clientId(provider.clientId())
                .clientSecret(provider.clientSecret())
                .build();
    }

    private ClientRegistration githubRegistration(OAuth2Properties.Provider provider) {
        return CommonOAuth2Provider.GITHUB.getBuilder("github")
                .clientId(provider.clientId())
                .clientSecret(provider.clientSecret())
                .scope("read:user", "user:email")
                .build();
    }

    private ClientRegistration naverRegistration(OAuth2Properties.Provider provider) {
        return ClientRegistration.withRegistrationId("naver")
                .clientId(provider.clientId())
                .clientSecret(provider.clientSecret())
                .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_POST)
                .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
                .redirectUri(REDIRECT_URI)
                .scope("email", "nickname")
                .authorizationUri("https://nid.naver.com/oauth2.0/authorize")
                .tokenUri("https://nid.naver.com/oauth2.0/token")
                .userInfoUri("https://openapi.naver.com/v1/nid/me")
                .userNameAttributeName("response")
                .clientName("Naver")
                .build();
    }

    private ClientRegistration kakaoRegistration(OAuth2Properties.Provider provider) {
        return ClientRegistration.withRegistrationId("kakao")
                .clientId(provider.clientId())
                .clientSecret(provider.clientSecret())
                .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_POST)
                .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
                .redirectUri(REDIRECT_URI)
                .scope("account_email", "profile_nickname")
                .authorizationUri("https://kauth.kakao.com/oauth/authorize")
                .tokenUri("https://kauth.kakao.com/oauth/token")
                .userInfoUri("https://kapi.kakao.com/v2/user/me")
                .userNameAttributeName("id")
                .clientName("Kakao")
                .build();
    }
}
```

요구사항 (3) 을 충족한다.

`@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")`: 소셜이 꺼져 있으면 `ClientRegistrationRepository` 빈 자체가 만들어지지 않는다.

`REDIRECT_URI` 의 `{baseUrl}`·`{registrationId}`: Spring Security 가 요청 시점에 치환하는 플레이스홀더로, `http://localhost:8080/login/oauth2/code/kakao` 가 된다. Google·GitHub 은 `CommonOAuth2Provider` 가 동일 템플릿을 이미 지정한다.

`addIfConfigured`: client-id 가 비어 있는 provider 를 건너뛴다. 사용할 provider 만 채우면 나머지는 skip 되고, 값이 없는 provider 때문에 기동이 실패하지 않는다. 세 번째 인자의 `Function<Provider, ClientRegistration>` 은 "Provider 를 받아 ClientRegistration 을 돌려주는 함수" 타입이고, `this::googleRegistration` 은 그 자리에 넘긴 메서드 참조다(01-3). provider 별 생성 메서드를 값처럼 넘겨, 등록 절차 한 벌을 네 provider 가 공유한다.

`IllegalStateException`: 활성화됐는데 등록된 provider 가 하나도 없으면 설정 실수이므로 기동을 멈춘다.

`CLIENT_SECRET_POST`: Kakao·Naver 는 Client Secret 을 요청 본문으로 보낸다. GitHub scope `read:user`·`user:email` 은 이메일 접근을, Kakao·Naver scope 는 콘솔 동의항목 이름에 맞춰 지정했다.

</br>

## 8. 쿠키 기반 인가 요청 저장소

3장에서 정한 대로 인가 요청을 HMAC 서명 쿠키로 왕복시키는 `AuthorizationRequestRepository` 구현이다. `saveAuthorizationRequest` 에서 쿠키를 굽고, `loadAuthorizationRequest`·`removeAuthorizationRequest` 에서 복원한다.

### `modules/auth/oauth2/repository/HttpCookieOAuth2AuthorizationRequestRepository.java`

```java
package com.A.B.modules.auth.oauth2.repository;

import com.A.B.common.config.JwtProperties;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.servlet.http.Cookie;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseCookie;
import org.springframework.security.oauth2.client.web.AuthorizationRequestRepository;
import org.springframework.security.oauth2.core.endpoint.OAuth2AuthorizationRequest;
import org.springframework.stereotype.Component;
import org.springframework.web.util.WebUtils;

import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Base64;
import java.util.Map;
import java.util.Set;

@Component
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class HttpCookieOAuth2AuthorizationRequestRepository
        implements AuthorizationRequestRepository<OAuth2AuthorizationRequest> {

    private static final String COOKIE_NAME = "oauth2_auth_request";
    private static final int COOKIE_MAX_AGE_SECONDS = 180;
    private static final String HMAC_ALGORITHM = "HmacSHA256";

    private final ObjectMapper objectMapper;
    private final SecretKeySpec hmacKey;

    public HttpCookieOAuth2AuthorizationRequestRepository(ObjectMapper objectMapper, JwtProperties jwtProperties) {
        this.objectMapper = objectMapper;
        this.hmacKey = new SecretKeySpec(jwtProperties.secretKey().getBytes(StandardCharsets.UTF_8), HMAC_ALGORITHM);
    }

    record Payload(
            String authorizationUri,
            String clientId,
            String redirectUri,
            Set<String> scopes,
            String state,
            Map<String, Object> additionalParameters,
            String authorizationRequestUri,
            Map<String, Object> attributes
    ) {
        static Payload from(OAuth2AuthorizationRequest request) {
            return new Payload(
                    request.getAuthorizationUri(),
                    request.getClientId(),
                    request.getRedirectUri(),
                    request.getScopes(),
                    request.getState(),
                    request.getAdditionalParameters(),
                    request.getAuthorizationRequestUri(),
                    request.getAttributes()
            );
        }

        OAuth2AuthorizationRequest toRequest() {
            return OAuth2AuthorizationRequest.authorizationCode()
                    .authorizationUri(authorizationUri)
                    .clientId(clientId)
                    .redirectUri(redirectUri)
                    .scopes(scopes)
                    .state(state)
                    .additionalParameters(params -> params.putAll(additionalParameters))
                    .authorizationRequestUri(authorizationRequestUri)
                    .attributes(attrs -> attrs.putAll(attributes))
                    .build();
        }
    }

    @Override
    public OAuth2AuthorizationRequest loadAuthorizationRequest(HttpServletRequest request) {
        Cookie cookie = WebUtils.getCookie(request, COOKIE_NAME);
        return cookie != null ? deserialize(cookie.getValue()) : null;
    }

    @Override
    public void saveAuthorizationRequest(
            OAuth2AuthorizationRequest authorizationRequest,
            HttpServletRequest request,
            HttpServletResponse response
    ) {
        if (authorizationRequest == null) {
            deleteCookie(response, request.isSecure());
            return;
        }

        createCookie(response, serialize(authorizationRequest), request.isSecure());
    }

    @Override
    public OAuth2AuthorizationRequest removeAuthorizationRequest(HttpServletRequest request, HttpServletResponse response) {
        OAuth2AuthorizationRequest authorizationRequest = loadAuthorizationRequest(request);
        deleteCookie(response, request.isSecure());
        return authorizationRequest;
    }

    private void createCookie(HttpServletResponse response, String value, boolean secure) {
        ResponseCookie cookie = ResponseCookie.from(COOKIE_NAME, value)
                .path("/")
                .httpOnly(true)
                .secure(secure)
                .sameSite("Lax")
                .maxAge(COOKIE_MAX_AGE_SECONDS)
                .build();
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }

    private void deleteCookie(HttpServletResponse response, boolean secure) {
        ResponseCookie cookie = ResponseCookie.from(COOKIE_NAME, "")
                .path("/")
                .httpOnly(true)
                .secure(secure)
                .sameSite("Lax")
                .maxAge(0)
                .build();
        response.addHeader(HttpHeaders.SET_COOKIE, cookie.toString());
    }

    private String serialize(OAuth2AuthorizationRequest authorizationRequest) {
        try {
            byte[] json = objectMapper.writeValueAsBytes(Payload.from(authorizationRequest));
            Base64.Encoder encoder = Base64.getUrlEncoder().withoutPadding();
            return encoder.encodeToString(json) + "." + encoder.encodeToString(sign(json));
        } catch (Exception e) {
            throw new IllegalStateException("인가 요청 직렬화에 실패했습니다.", e);
        }
    }

    private OAuth2AuthorizationRequest deserialize(String value) {
        try {
            int separator = value.lastIndexOf('.');
            if (separator < 0) return null;

            byte[] json = Base64.getUrlDecoder().decode(value.substring(0, separator));
            byte[] signature = Base64.getUrlDecoder().decode(value.substring(separator + 1));

            if (!MessageDigest.isEqual(sign(json), signature)) return null;

            return objectMapper.readValue(json, Payload.class).toRequest();
        } catch (Exception e) {
            return null;
        }
    }

    private byte[] sign(byte[] payload) throws Exception {
        Mac mac = Mac.getInstance(HMAC_ALGORITHM);
        mac.init(hmacKey);
        return mac.doFinal(payload);
    }
}
```

요구사항 (4) 를 충족한다.

`hmacKey`: 생성자에서 `JwtProperties.secretKey()`(Part 02 의 JWT 서명 키) 를 HMAC 키로 재사용한다. 별도 키를 두지 않고 하나의 서버 시크릿으로 통일한다.

`Payload`: `OAuth2AuthorizationRequest` 를 통째로 직렬화하지 않고 재구성에 필요한 필드만 담는 `record`. `attributes` 의 `registration_id`·PKCE `code_verifier`, `additionalParameters` 의 OIDC `nonce` 까지 포함해야 콜백에서 온전히 복원된다. `from` 은 요청 → payload, `toRequest` 는 payload → 요청이다.

`serialize`·`deserialize`: `serialize` 는 payload JSON 바이트열을 HMAC 서명해 `base64url(json).base64url(hmac)` 로 잇는다. `deserialize` 는 마지막 `.` 으로 둘을 분리하고 JSON 을 다시 서명해 비교한다.

`MessageDigest.isEqual`: 상수 시간 비교로 타이밍 공격을 피한다. 서명이 다르거나 파싱에 실패하면 `null` 을 반환해 위조 쿠키를 조용히 버린다.

`httpOnly`·`sameSite=Lax`: 스크립트 접근과 크로스 사이트 전송을 막는다. `secure` 는 `request.isSecure()` 에 따라 정해 로컬 HTTP 와 운영 HTTPS 를 함께 지원한다.

`maxAge`: 짧은 왕복에만 필요하므로 180초로 두고, `removeAuthorizationRequest` 또는 `saveAuthorizationRequest(null, ...)` 에서 `maxAge=0` 쿠키로 즉시 지운다.

이 저장소와 `ClientRegistrationRepository` 는 05-2 에서 `SecurityConfig` 의 `oauth2Login` 블록에 배선된다. 다음 글에서는 콜백 이후 UserInfo 를 파싱해 `Member` 허브로 모은다.
