## INTRO

05-1 에서 provider 를 등록하고 인가 요청을 쿠키로 왕복시키는 저장소까지 만들었다. 여기까지 오면 Spring Security 가 인가 코드를 access token 으로 교환한 뒤 provider 의 UserInfo 엔드포인트를 호출해 사용자 프로필 JSON 을 손에 쥔다.

이 JSON 의 구조는 provider 마다 다르다. 이번 글은 서로 다른 응답을 하나의 공통 형태로 정규화하고, 그 결과를 자사 로그인과 같은 `Member` 허브로 모은다. 발급한 JWT 를 URI fragment 로 프론트에 전달하는 성공 핸들러까지 마치고, 소셜 로그인 배선을 `SecurityConfig` 에 추가해 흐름을 완성한다.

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
  class SOCIAL,MEMBER now
```

provider 프로필을 파싱해 자사 경로와 같은 Member 허브로 모은다.

</br>

## 목차

- [1. provider별 UserInfo 응답의 차이](#1-provider별-userinfo-응답의-차이)
- [2. 회원 합류와 fragment 토큰 전달](#2-회원-합류와-fragment-토큰-전달)
- [3. 요구사항 정의](#3-요구사항-정의)
- [4. UserInfo 인터페이스와 provider별 파서](#4-userinfo-인터페이스와-provider별-파서)
- [5. UserInfo 팩토리](#5-userinfo-팩토리)
- [6. 회원 매핑 서비스](#6-회원-매핑-서비스)
- [7. CustomOAuth2UserService](#7-customoauth2userservice)
- [8. 성공·실패 핸들러](#8-성공실패-핸들러)
- [9. SecurityConfig 배선](#9-securityconfig-배선)
- [10. 확인](#10-확인)

</br>

## 1. provider별 UserInfo 응답의 차이

콜백 이후 Spring Security 는 각 provider 의 UserInfo 응답을 `Map<String, Object>` 로 넘겨준다. 이 Map 의 키 구조는 provider 마다 다르다.

| Provider | providerId | email | nickname |
|---|---|---|---|
| Google | `sub` | `email` | `name` |
| Kakao | `id` | `kakao_account.email` | `kakao_account.profile.nickname` |
| Naver | `response.id` | `response.email` | `response.nickname` |
| GitHub | `id` | `email` | `name`(없으면 `login`) |

이 차이를 서비스 로직에서 `(Map) attributes.get("kakao_account")` 처럼 캐스팅하며 파고들면 타입 안전성이 사라지고 provider 가 늘 때마다 분기가 번진다. 중첩 키를 잘못 타면 `ClassCastException`·`NullPointerException` 이 런타임에 터진다.

그래서 provider별 응답을 각각의 타입 DTO 로 받는다. 응답 JSON 구조를 그대로 닮은 `record` 를 provider 마다 정의하고 `ObjectMapper` 로 Map 을 변환한 뒤, `getProviderId()`·`getEmail()`·`getNickname()` 세 메서드를 가진 공통 인터페이스 `OAuth2UserInfo` 뒤에 숨긴다. 서비스는 인터페이스만 알면 되고, provider별 구조 차이는 각 구현체 안에 갇힌다.

</br>

## 2. 회원 합류와 fragment 토큰 전달

정규화된 `OAuth2UserInfo` 는 자사 로그인과 동일한 `Member` 허브로 합류한다. Part 04 에서 `Member` 는 로그인 수단과 무관한 회원 본체이고, 로그인 수단은 `LocalAccount`·`SocialAccount` 로 분리했다. 소셜 로그인은 `SocialAccount`(provider + providerId) 로 회원을 식별한다.

합류 규칙은 findOrCreate 다. `(provider, providerId)` 로 `SocialAccount` 를 조회해 있으면 연결된 `Member` 를 반환하고, 없으면 `Member` 와 `SocialAccount` 를 새로 만든다. 기존 회원이라도 `ACTIVE` 가 아니면 로그인을 막는다. 이메일은 선택 정보라 provider 가 주지 않으면 `null` 로 가입한다.

회원이 정해지면 Part 02·04 의 토큰 발급 경로를 재사용해 access token 과 Refresh Token 을 만든다. Refresh Token 은 자사 로그인과 동일하게 httpOnly 쿠키로 내려보낸다. access token 은 흐름의 끝이 서버 발 302 리다이렉트라 URL 에 실어 프론트로 보낸다.

### 쿼리스트링 대신 fragment

access token 을 쿼리스트링(`?accessToken=...`)이 아니라 URI fragment(`#accessToken=...`)로 전달한다. fragment(`#` 이후)는 브라우저가 서버로 전송하지 않는 부분이다. 쿼리스트링으로 실으면 리다이렉트 대상 서버의 액세스 로그·Referer 헤더·중간 프록시 로그에 토큰이 남을 수 있다. fragment 로 실으면 그 값은 브라우저 안에만 머무르고 프론트엔드 자바스크립트가 `location.hash` 로 읽는다. 서버 로그에 토큰을 남기지 않는 표준적인 방법이다.

</br>

## 3. 요구사항 정의

이 문서에서 만드는 것은 다음과 같다.

(1) 공통 인터페이스 `OAuth2UserInfo` 와, provider마다 응답 구조를 타입으로 받는 `*Attributes`·`*UserInfo` 쌍(Google·Kakao·Naver·GitHub)을 정의한다.

(2) provider 종류에 따라 알맞은 `OAuth2UserInfo` 구현체를 만드는 `OAuth2UserInfoFactory` 를 둔다.

(3) `(provider, providerId)` 로 회원을 조회·생성하는 `OAuth2MemberService.findOrCreate` 를 구현한다. 기존 회원은 `ACTIVE` 만 허용하고 이메일은 없어도 가입한다.

(4) `OAuth2UserService` 를 확장한 `CustomOAuth2UserService` 로 위 흐름을 잇고, principal 에 `memberId` 를 실어 성공 핸들러에 넘긴다.

(5) 성공 시 access token 은 fragment, Refresh Token 은 쿠키로 전달하는 `OAuth2SuccessHandler` 와, 실패 시 실패 URL 로 리다이렉트하는 `OAuth2FailureHandler` 를 구현한다.

(6) `SecurityConfig` 에 `oauth2Login` 배선을 추가하고 `/oauth2/**`·`/login/**` 을 permitAll 로 연다.

모든 소셜 컴포넌트는 `app.auth.social.enabled=true` 일 때만 로드된다.

</br>

## 4. UserInfo 인터페이스와 provider별 파서

provider마다 다른 UserInfo 응답(§1)을 서비스가 직접 다루지 않도록, 어댑터 패턴으로 차이를 한 겹에 가둔다. 공통 인터페이스 `OAuth2UserInfo`(식별자·이메일·닉네임)가 서비스가 의존할 대상(Target)이고, provider마다 그 인터페이스를 구현하는 어댑터 `*UserInfo` 를 둔다. 서비스(Client)는 `OAuth2UserInfo` 만 알면 되고, 카카오의 `kakao_account` 중첩이나 깃허브의 `name` 누락 같은 구조 차이는 각 어댑터 안에만 남는다.

어댑터는 provider 응답을 그대로 닮은 record `*Attributes` 를 감싼다(Adaptee). 파싱과 변환을 나눈 것으로, Jackson 은 JSON/Map 을 `*Attributes` 로 타입 안전하게 역직렬화하고 `*UserInfo` 는 그 record 위에서 값만 꺼낸다. `(Map) attributes.get("kakao_account")` 같은 캐스팅이 사라지고, 어느 어댑터를 쓸지는 provider 로 고르는 `OAuth2UserInfoFactory`(5장)가 정한다.

`*Attributes`·`*UserInfo` 는 모두 package-private 로 둔다. `userinfo` 패키지 밖이 알아야 할 것은 `OAuth2UserInfo` 인터페이스와 팩토리뿐이고, 두 타입은 그 안의 구현 세부다. `public` 이면 다른 패키지가 `GoogleUserInfo` 를 직접 참조해 provider별 타입에 결합되므로, 접근 범위를 패키지로 좁혀 파서 계층을 가둔다.

> **🧩 어댑터 패턴 (Adapter)**
> 서로 맞지 않는 인터페이스를 클라이언트가 기대하는 형태로 변환해 함께 쓰게 하는 구조 패턴이다. 네 역할로 이뤄진다. **Target** 은 클라이언트가 의존하는 인터페이스, **Adaptee** 는 모양이 맞지 않는 기존·외부 타입, **Adapter** 는 Adaptee 를 감싸 Target 으로 노출하는 변환기, **Client** 는 Target 만 사용한다. Adapter 가 Adaptee 를 필드로 들고 변환하면 객체 어댑터, 상속으로 붙이면 클래스 어댑터이며 자바에서는 보통 객체 어댑터를 쓴다. 클라이언트가 Adaptee 의 구체 타입을 모른 채 동작하므로, 변환 대상이 늘어도 어댑터만 추가하면 된다.
>
> 📎 참고: [Adapter — Refactoring Guru](https://refactoring.guru/design-patterns/adapter)

### 4.1 OAuth2UserInfo 인터페이스

서비스가 의존할 공통 계약이다. provider 와 무관하게 회원 매핑에 필요한 세 값(식별자·이메일·닉네임)만 노출한다.

`modules/auth/oauth2/userinfo/OAuth2UserInfo.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

public interface OAuth2UserInfo {

    String getProviderId();

    String getEmail();

    String getNickname();
}
```

### 4.2 Google

구글은 OpenID Connect UserInfo 응답으로, 최상위에 `sub`·`email`·`name` 이 평평하게 놓인다.

```json
{
  "sub": "110248495921238986420",
  "name": "Jane Doe",
  "email": "jane@gmail.com",
  "email_verified": true,
  "picture": "https://lh3.googleusercontent.com/a/..."
}
```

> 📎 참고: [Google — OpenID Connect UserInfo](https://developers.google.com/identity/openid-connect/openid-connect#obtainuserinfo)

매핑에 쓰는 `sub`·`email`·`name` 만 record 로 받는다.

`modules/auth/oauth2/userinfo/GoogleAttributes.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;

@JsonIgnoreProperties(ignoreUnknown = true)
record GoogleAttributes(
        String sub,
        String email,
        String name
) {
}
```

`modules/auth/oauth2/userinfo/GoogleUserInfo.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

record GoogleUserInfo(GoogleAttributes attributes) implements OAuth2UserInfo {

    @Override
    public String getProviderId() {
        return attributes().sub();
    }

    @Override
    public String getEmail() {
        return attributes.email();
    }

    @Override
    public String getNickname() {
        return attributes.name();
    }
}
```

`@JsonIgnoreProperties(ignoreUnknown = true)`: 정의하지 않은 필드를 무시한다.

### 4.3 Kakao

카카오는 `v2/user/me` 응답에서 `kakao_account` 아래에 `email`, 그 아래 `profile.nickname` 이 중첩된다.

```json
{
  "id": 123456789,
  "kakao_account": {
    "email": "user@kakao.com",
    "profile": {
      "nickname": "홍길동"
    }
  }
}
```

> 📎 참고: [Kakao — 사용자 정보 가져오기 (REST API)](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#req-user-info)

이 중첩을 record 안 record 로 그대로 옮긴다.

`modules/auth/oauth2/userinfo/KakaoAttributes.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;

@JsonIgnoreProperties(ignoreUnknown = true)
record KakaoAttributes(
        Long id,
        @JsonProperty("kakao_account") Account account
) {
    @JsonIgnoreProperties(ignoreUnknown = true)
    record Account(
            String email,
            Profile profile
    ) {
        @JsonIgnoreProperties(ignoreUnknown = true)
        record Profile(
                String nickname
        ) {
        }
    }
}
```

`modules/auth/oauth2/userinfo/KakaoUserInfo.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

record KakaoUserInfo(KakaoAttributes attributes) implements OAuth2UserInfo {

    @Override
    public String getProviderId() {
        return attributes.id() != null ? String.valueOf(attributes.id()) : null;
    }

    @Override
    public String getEmail() {
        return attributes.account() != null ? attributes.account().email() : null;
    }

    @Override
    public String getNickname() {
        if (attributes.account() == null || attributes.account().profile() == null) {
            return null;
        }
        return attributes.account().profile().nickname();
    }
}
```

`@JsonProperty("kakao_account")`: JSON 키와 자바 필드명이 달라 매핑하고, 중첩 구조를 record 안 record 로 표현한다.

`id`: 숫자(`Long`)라 문자열로 변환한다. 이메일 동의항목이 꺼져 있으면 `kakao_account` 나 하위가 통째로 없을 수 있어 중첩 접근마다 `null` 을 방어한다.

### 4.4 Naver

네이버는 프로필 조회 응답에서 실제 값이 전부 `response` 아래에 래핑된다.

```json
{
  "resultcode": "00",
  "message": "success",
  "response": {
    "id": "32742776",
    "email": "user@naver.com",
    "nickname": "홍길동"
  }
}
```

> 📎 참고: [Naver — 회원 프로필 조회 API](https://developers.naver.com/docs/login/profile/profile.md)

`response` 한 겹을 record 로 두고 그 안의 세 값을 꺼낸다.

`modules/auth/oauth2/userinfo/NaverAttributes.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;

@JsonIgnoreProperties(ignoreUnknown = true)
record NaverAttributes(
        Response response
) {
    @JsonIgnoreProperties(ignoreUnknown = true)
    record Response(
            String id,
            String email,
            String nickname
    ) {
    }
}
```

`modules/auth/oauth2/userinfo/NaverUserInfo.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

record NaverUserInfo(NaverAttributes attributes) implements OAuth2UserInfo {

    @Override
    public String getProviderId() {
        return attributes.response() != null ? attributes.response().id() : null;
    }

    @Override
    public String getEmail() {
        return attributes.response() != null ? attributes.response().email() : null;
    }

    @Override
    public String getNickname() {
        return attributes.response() != null ? attributes.response().nickname() : null;
    }
}
```

`userNameAttributeName="response"`(05-1): 이 중첩 구조 때문에 지정했다. Spring Security 가 principal 이름을 뽑을 키가 최상위 `response` 아래에 있다.

### 4.5 GitHub

깃허브는 `GET /user` 응답 최상위에 값이 놓이되, `name` 이 `null` 로 올 수 있어 로그인 핸들(`login`)로 대체한다.

```json
{
  "id": 583231,
  "login": "octocat",
  "name": "The Octocat",
  "email": "octocat@github.com"
}
```

> 📎 참고: [GitHub — Get the authenticated user](https://docs.github.com/en/rest/users/users#get-the-authenticated-user)

`name` 이 없을 때를 대비해 `login` 까지 받는다.

`modules/auth/oauth2/userinfo/GithubAttributes.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;

@JsonIgnoreProperties(ignoreUnknown = true)
record GithubAttributes(
        Long id,
        String login,
        String name,
        String email
) {
}
```

`modules/auth/oauth2/userinfo/GithubUserInfo.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

record GithubUserInfo(GithubAttributes attributes) implements OAuth2UserInfo {

    @Override
    public String getProviderId() {
        return attributes.id() != null ? String.valueOf(attributes.id()) : null;
    }

    @Override
    public String getEmail() {
        return attributes.email();
    }

    @Override
    public String getNickname() {
        return attributes.name() != null ? attributes.name() : attributes.login();
    }
}
```

요구사항 (1) 을 충족한다.

`email`: 프로필이 비공개면 `null` 로 올 수 있으나 이메일은 선택 정보라 그대로 진행한다.

</br>

## 5. UserInfo 팩토리

provider 종류에 따라 알맞은 `*UserInfo` 구현을 만드는 팩토리다. Spring 이 넘겨준 `Map<String, Object>` 를 `ObjectMapper.convertValue` 로 provider별 `*Attributes` record 로 변환하고, 그 record 를 `*UserInfo` 로 감싼다. `convertValue` 는 01-3 에서 본 ObjectMapper 의 또 다른 용법으로, JSON 문자열 대신 Map 을 같은 매핑 규칙으로 객체에 바인딩한다.

### `modules/auth/oauth2/userinfo/OAuth2UserInfoFactory.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.A.B.modules.auth.domain.AuthProvider;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

import java.util.Map;

@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class OAuth2UserInfoFactory {

    private final ObjectMapper objectMapper;

    public OAuth2UserInfo create(AuthProvider provider, Map<String, Object> attributes) {
        return switch (provider) {
            case GOOGLE -> new GoogleUserInfo(objectMapper.convertValue(attributes, GoogleAttributes.class));
            case GITHUB -> new GithubUserInfo(objectMapper.convertValue(attributes, GithubAttributes.class));
            case NAVER -> new NaverUserInfo(objectMapper.convertValue(attributes, NaverAttributes.class));
            case KAKAO -> new KakaoUserInfo(objectMapper.convertValue(attributes, KakaoAttributes.class));
        };
    }
}
```

요구사항 (2) 를 충족한다.

`switch`: `AuthProvider`(Part 04) 가 네 상수의 열거형이라 네 경우를 모두 덮으면 컴파일러가 완전성을 보장한다. provider 를 추가하면 컴파일 에러로 누락을 알린다.

</br>

## 6. 회원 매핑 서비스

정규화된 `OAuth2UserInfo` 를 받아 `Member` 로 잇는 findOrCreate 다.

### `modules/auth/oauth2/service/OAuth2MemberService.java`

```java
package com.A.B.modules.auth.oauth2.service;

import com.A.B.common.exception.BusinessException;
import com.A.B.modules.auth.domain.AuthProvider;
import com.A.B.modules.auth.domain.Member;
import com.A.B.modules.auth.domain.MemberStatus;
import com.A.B.modules.auth.domain.SocialAccount;
import com.A.B.modules.auth.exception.AuthErrorCode;
import com.A.B.modules.auth.oauth2.userinfo.OAuth2UserInfo;
import com.A.B.modules.auth.repository.MemberRepository;
import com.A.B.modules.auth.repository.SocialAccountRepository;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class OAuth2MemberService {

    private final MemberRepository memberRepository;
    private final SocialAccountRepository socialAccountRepository;

    @Transactional
    public Member findOrCreate(AuthProvider provider, OAuth2UserInfo userInfo) {
        String providerId = userInfo.getProviderId();
        if (providerId == null || providerId.isBlank()) {
            throw new BusinessException(AuthErrorCode.INVALID_OAUTH2_USER);
        }

        return socialAccountRepository.findByProviderAndProviderId(provider, providerId)
                .map(socialAccount -> memberRepository.findById(socialAccount.getMember().getId())
                        .filter(member -> member.getStatus() == MemberStatus.ACTIVE)
                        .orElseThrow(() -> new BusinessException(AuthErrorCode.MEMBER_NOT_FOUND)))
                .orElseGet(() -> register(provider, userInfo));
    }

    private Member register(AuthProvider provider, OAuth2UserInfo userInfo) {
        Member member = memberRepository.save(Member.create(userInfo.getEmail(), resolveUsername(userInfo)));
        socialAccountRepository.save(SocialAccount.create(member, provider, userInfo.getProviderId()));
        return member;
    }

    private String resolveUsername(OAuth2UserInfo userInfo) {
        return userInfo.getNickname() != null ? userInfo.getNickname() : "user";
    }
}
```

요구사항 (3) 을 충족한다.

`providerId`: 회원 식별의 근거라 없거나 공백이면 `INVALID_OAUTH2_USER`(Part 04 의 `AuthErrorCode`) 로 막는다.

`filter(status == ACTIVE)`: `(provider, providerId)` 로 찾은 `SocialAccount` 의 `Member` 를 다시 조회하되 `ACTIVE` 만 통과시키고, 걸러지면 `MEMBER_NOT_FOUND` 로 막는다.

`register`: `SocialAccount` 가 없으면 `Member` 와 `SocialAccount` 를 함께 저장한다. 이메일이 `null` 이어도 가입하고, 닉네임이 없으면 `"user"` 로 대체한다.

`@Transactional`: 두 저장을 한 트랜잭션으로 묶는다.

</br>

## 7. CustomOAuth2UserService

지금까지의 파서·팩토리·매핑을 Spring Security 의 확장 지점에 잇는다. `DefaultOAuth2UserService` 를 상속해 기본 동작(access token 으로 UserInfo 조회) 뒤에 우리 로직을 덧붙인다.

### `modules/auth/oauth2/service/CustomOAuth2UserService.java`

```java
package com.A.B.modules.auth.oauth2.service;

import com.A.B.modules.auth.domain.AuthProvider;
import com.A.B.modules.auth.domain.Member;
import com.A.B.modules.auth.oauth2.userinfo.OAuth2UserInfo;
import com.A.B.modules.auth.oauth2.userinfo.OAuth2UserInfoFactory;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.oauth2.client.userinfo.DefaultOAuth2UserService;
import org.springframework.security.oauth2.client.userinfo.OAuth2UserRequest;
import org.springframework.security.oauth2.core.OAuth2AuthenticationException;
import org.springframework.security.oauth2.core.user.DefaultOAuth2User;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.stereotype.Service;

import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Service
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class CustomOAuth2UserService extends DefaultOAuth2UserService {

    private static final String MEMBER_ID_ATTRIBUTE = "memberId";

    private final OAuth2MemberService oAuth2MemberService;
    private final OAuth2UserInfoFactory oAuth2UserInfoFactory;

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
        OAuth2User oAuth2User = super.loadUser(userRequest);

        String registrationId = userRequest.getClientRegistration().getRegistrationId();
        AuthProvider provider = AuthProvider.from(registrationId);
        OAuth2UserInfo userInfo = oAuth2UserInfoFactory.create(provider, oAuth2User.getAttributes());

        Member member = oAuth2MemberService.findOrCreate(provider, userInfo);

        Map<String, Object> attributes = new HashMap<>(oAuth2User.getAttributes());
        attributes.put(MEMBER_ID_ATTRIBUTE, member.getId());
        attributes.put("email", member.getEmail());
        attributes.put("role", member.getRole().name());

        return new DefaultOAuth2User(
                List.of(new SimpleGrantedAuthority(member.getRole().authority())),
                attributes,
                MEMBER_ID_ATTRIBUTE
        );
    }
}
```

요구사항 (4) 를 충족한다.

`super.loadUser`: provider 의 UserInfo 를 조회해 원본 attributes 를 가진 `OAuth2User` 를 돌려준다. `registrationId` 를 `AuthProvider.from` 으로 열거형화하고, 팩토리로 정규화한 뒤 회원을 조회·생성한다.

`DefaultOAuth2User`: 원본 attributes 에 `memberId`·`email`·`role` 을 더해 반환한다. 세 번째 인자로 `memberId` 를 principal 이름 키로 지정해, 성공 핸들러가 `attributes.get("memberId")` 로 회원을 식별한다. 이 값이 provider 인증과 자사 회원 체계를 잇는 다리다.

</br>

## 8. 성공·실패 핸들러

### 8.1 OAuth2SuccessHandler

인증이 성공하면 principal 의 `memberId` 로 회원을 찾아 토큰을 발급하고, access token 은 fragment, Refresh Token 은 쿠키로 실어 프론트로 리다이렉트한다.

`modules/auth/oauth2/handler/OAuth2SuccessHandler.java`

```java
package com.A.B.modules.auth.oauth2.handler;

import com.A.B.common.exception.BusinessException;
import com.A.B.modules.auth.domain.Member;
import com.A.B.modules.auth.exception.AuthErrorCode;
import com.A.B.modules.auth.oauth2.config.OAuth2Properties;
import com.A.B.modules.auth.repository.MemberRepository;
import com.A.B.modules.auth.service.AuthTokenService;
import com.A.B.modules.auth.token.TokenPair;
import com.A.B.modules.auth.web.RefreshTokenCookieManager;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.http.HttpHeaders;
import org.springframework.security.core.Authentication;
import org.springframework.security.oauth2.core.user.OAuth2User;
import org.springframework.security.web.authentication.SimpleUrlAuthenticationSuccessHandler;
import org.springframework.stereotype.Component;
import org.springframework.web.util.UriComponentsBuilder;

import java.io.IOException;

@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class OAuth2SuccessHandler extends SimpleUrlAuthenticationSuccessHandler {

    private static final String MEMBER_ID_ATTRIBUTE = "memberId";

    private final AuthTokenService authTokenService;
    private final MemberRepository memberRepository;
    private final RefreshTokenCookieManager refreshTokenCookieManager;
    private final OAuth2Properties oAuth2Properties;

    @Override
    public void onAuthenticationSuccess(
            HttpServletRequest request,
            HttpServletResponse response,
            Authentication authentication
    ) throws IOException {
        OAuth2User principal = (OAuth2User) authentication.getPrincipal();
        Long memberId = Long.valueOf(String.valueOf(principal.getAttributes().get(MEMBER_ID_ATTRIBUTE)));

        Member member = memberRepository.findById(memberId)
                .orElseThrow(() -> new BusinessException(AuthErrorCode.MEMBER_NOT_FOUND));

        TokenPair tokens = authTokenService.issue(member.getId(), member.getRole());

        response.addHeader(
                HttpHeaders.SET_COOKIE,
                refreshTokenCookieManager.create(tokens.refreshToken()).toString()
        );

        String targetUrl = UriComponentsBuilder.fromUriString(oAuth2Properties.successRedirectUri())
                .fragment("accessToken=" + tokens.accessToken())
                .build()
                .toUriString();

        getRedirectStrategy().sendRedirect(request, response, targetUrl);
    }
}
```

`AuthTokenService.issue`·`RefreshTokenCookieManager.create`: Part 04 자사 로그인과 동일한 발급 경로를 재사용한다. Refresh Token 은 `Set-Cookie` 로 내려 동일한 httpOnly 쿠키 규칙을 따른다.

`.fragment(...)`: access token 을 `#accessToken=...` 형태로 붙인다. 2장대로 fragment 는 서버로 전송되지 않아 로그에 남지 않고, 프론트엔드가 `location.hash` 로 읽는다.

### 8.2 OAuth2FailureHandler

인증 실패 시 실패 리다이렉트 URL 로 보낸다.

`modules/auth/oauth2/handler/OAuth2FailureHandler.java`

```java
package com.A.B.modules.auth.oauth2.handler;

import com.A.B.modules.auth.oauth2.config.OAuth2Properties;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.security.core.AuthenticationException;
import org.springframework.security.web.authentication.SimpleUrlAuthenticationFailureHandler;
import org.springframework.stereotype.Component;

import java.io.IOException;

@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.auth.social.enabled", havingValue = "true")
public class OAuth2FailureHandler extends SimpleUrlAuthenticationFailureHandler {

    private final OAuth2Properties oAuth2Properties;

    @Override
    public void onAuthenticationFailure(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException exception
    ) throws IOException, ServletException {
        getRedirectStrategy().sendRedirect(request, response, oAuth2Properties.failureRedirectUri());
    }
}
```

요구사항 (5) 를 충족한다. 실패 상세를 URL 에 노출하지 않고 실패 페이지로만 보낸다.

</br>

## 9. SecurityConfig 배선

지금까지 만든 소셜 컴포넌트를 필터 체인에 연결한다. Part 04 의 `SecurityConfig` 에 OAuth2 배선을 더한 형태이며, 이 수정으로 auth 브랜치의 `SecurityConfig` 가 최종 형태가 된다.

### `config/SecurityConfig.java` (수정)

```java
package com.A.B.config;

import com.A.B.common.config.CorsProperties;
import com.A.B.common.filter.JwtAuthenticationFilter;
import com.A.B.common.security.JwtTokenProvider;
import com.A.B.modules.auth.oauth2.handler.OAuth2FailureHandler;
import com.A.B.modules.auth.oauth2.handler.OAuth2SuccessHandler;
import com.A.B.modules.auth.oauth2.repository.HttpCookieOAuth2AuthorizationRequestRepository;
import com.A.B.modules.auth.oauth2.service.CustomOAuth2UserService;
import jakarta.servlet.DispatcherType;
import lombok.RequiredArgsConstructor;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;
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
    public AuthenticationManager authenticationManager(AuthenticationConfiguration configuration) throws Exception {
        return configuration.getAuthenticationManager();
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
            ObjectProvider<ClientRegistrationRepository> clientRegistrationRepository,
            ObjectProvider<HttpCookieOAuth2AuthorizationRequestRepository> authorizationRequestRepository,
            ObjectProvider<CustomOAuth2UserService> oAuth2UserService,
            ObjectProvider<OAuth2SuccessHandler> oAuth2SuccessHandler,
            ObjectProvider<OAuth2FailureHandler> oAuth2FailureHandler
    ) throws Exception {
        httpSecurity
                .cors(Customizer.withDefaults())

                .csrf(AbstractHttpConfigurer::disable)

                .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

                .authorizeHttpRequests(auth -> auth
                        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                        .requestMatchers("/ws/**").permitAll()
                        .requestMatchers("/api/v1/auth/**").permitAll()
                        .requestMatchers("/oauth2/**", "/login/**").permitAll()
                        .requestMatchers("/api/v1/**").authenticated()
                        .anyRequest().denyAll()
                )

                .exceptionHandling(exception -> exception
                        .authenticationEntryPoint(authenticationEntryPoint)
                        .accessDeniedHandler(accessDeniedHandler)
                )

                .addFilterBefore(new JwtAuthenticationFilter(jwtTokenProvider), UsernamePasswordAuthenticationFilter.class);

        if (clientRegistrationRepository.getIfAvailable() != null) {
            httpSecurity.oauth2Login(oauth2 -> oauth2
                    .authorizationEndpoint(endpoint -> endpoint
                            .authorizationRequestRepository(authorizationRequestRepository.getObject()))
                    .userInfoEndpoint(userInfo -> userInfo
                            .userService(oAuth2UserService.getObject()))
                    .successHandler(oAuth2SuccessHandler.getObject())
                    .failureHandler(oAuth2FailureHandler.getObject())
            );
        }

        return httpSecurity.build();
    }
}
```

요구사항 (6) 을 충족한다.

`ObjectProvider` 주입: 소셜 컴포넌트는 전부 `@ConditionalOnProperty` 라 꺼져 있으면 빈이 없다. `SecurityConfig` 는 항상 로드되므로 없는 빈을 필수 파라미터로 받으면 기동에 실패한다. `ObjectProvider` 로 감싸 지연 조회해 "있으면 쓰고 없으면 건너뛴다".

`clientRegistrationRepository.getIfAvailable() != null`: 소셜이 켜졌을 때만 `oauth2Login` 블록을 구성한다. 이 블록에서 05-1 의 쿠키 저장소, 이번 글의 `CustomOAuth2UserService`, 성공·실패 핸들러를 꽂는다. 켜졌을 때만 `getObject()` 를 호출한다.

`/oauth2/**`·`/login/**` permitAll: 로그인 시작·콜백 경로다. 인증을 요구하면 로그인 자체가 시작될 수 없다. 자사 로그인 경로(`/api/v1/auth/**`) 는 Part 04 에서 열어 뒀다.

이로써 05-1 의 등록·쿠키 저장소와 이번 글의 파서·매핑·핸들러가 하나의 필터 체인으로 이어져 소셜 로그인 흐름이 완성된다.

</br>

## 10. 확인

소셜 로그인의 핵심 로직을 단위 테스트로 검증한다. provider별 응답 정규화(팩토리), 회원 합류 규칙(매핑 서비스), provider 등록 구성(05-1)이다. 모두 DB·네트워크 없이 도는 순수 단위 테스트라 기본 `test` 태스크에서 실행된다.

### 10.1 OAuth2UserInfoFactoryTest

provider마다 Map 을 넣었을 때 `getProviderId`·`getEmail`·`getNickname` 이 각 응답 구조에 맞게 값을 뽑는지 확인한다. 카카오의 중첩, 네이버의 `response` 중첩, 깃허브의 `name` 누락 시 `login` 대체를 검증한다.

`src/test/java/com/A/B/modules/auth/oauth2/userinfo/OAuth2UserInfoFactoryTest.java`

```java
package com.A.B.modules.auth.oauth2.userinfo;

import com.A.B.modules.auth.domain.AuthProvider;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

@DisplayName("OAuth2 사용자 정보 파서 팩토리 단위 테스트")
class OAuth2UserInfoFactoryTest {

    private final OAuth2UserInfoFactory factory = new OAuth2UserInfoFactory(new ObjectMapper());

    @Test
    @DisplayName("구글 응답에서 사용자 정보를 추출한다")
    void create_google_parsesFlatAttributes() {
        Map<String, Object> attributes = Map.of(
                "sub", "g-123",
                "email", "g@example.com",
                "name", "Google User"
        );

        OAuth2UserInfo info = factory.create(AuthProvider.GOOGLE, attributes);

        assertThat(info.getProviderId()).isEqualTo("g-123");
        assertThat(info.getEmail()).isEqualTo("g@example.com");
        assertThat(info.getNickname()).isEqualTo("Google User");
    }

    @Test
    @DisplayName("카카오의 중첩 응답에서 사용자 정보를 추출한다")
    void create_kakao_parsesNestedAttributes() {
        Map<String, Object> attributes = Map.of(
                "id", 12345L,
                "kakao_account", Map.of(
                        "email", "k@example.com",
                        "profile", Map.of("nickname", "Kakao User")
                )
        );

        OAuth2UserInfo info = factory.create(AuthProvider.KAKAO, attributes);

        assertThat(info.getProviderId()).isEqualTo("12345");
        assertThat(info.getEmail()).isEqualTo("k@example.com");
        assertThat(info.getNickname()).isEqualTo("Kakao User");
    }

    @Test
    @DisplayName("네이버 응답에서 사용자 정보를 추출한다")
    void create_naver_parsesResponseAttributes() {
        Map<String, Object> attributes = Map.of(
                "response", Map.of(
                        "id", "n-1",
                        "email", "n@example.com",
                        "nickname", "Naver User"
                )
        );

        OAuth2UserInfo info = factory.create(AuthProvider.NAVER, attributes);

        assertThat(info.getProviderId()).isEqualTo("n-1");
        assertThat(info.getEmail()).isEqualTo("n@example.com");
        assertThat(info.getNickname()).isEqualTo("Naver User");
    }

    @Test
    @DisplayName("깃허브 응답에서 사용자 정보를 추출한다")
    void create_github_parsesAttributes() {
        Map<String, Object> attributes = Map.of(
                "id", 98765,
                "login", "octocat",
                "name", "Github User",
                "email", "gh@example.com"
        );

        OAuth2UserInfo info = factory.create(AuthProvider.GITHUB, attributes);

        assertThat(info.getProviderId()).isEqualTo("98765");
        assertThat(info.getEmail()).isEqualTo("gh@example.com");
        assertThat(info.getNickname()).isEqualTo("Github User");
    }

    @Test
    @DisplayName("깃허브는 이름이 없으면 로그인 아이디를 닉네임으로 쓴다")
    void create_github_fallsBackToLoginWhenNameMissing() {
        Map<String, Object> attributes = Map.of(
                "id", 98765,
                "login", "octocat",
                "email", "gh@example.com"
        );

        OAuth2UserInfo info = factory.create(AuthProvider.GITHUB, attributes);

        assertThat(info.getNickname()).isEqualTo("octocat");
    }
}
```

팩토리 생성자에 실제 `ObjectMapper` 를 넣어 변환까지 통째로 검증한다. Map 리터럴이 각 provider 응답의 축소판이라 provider별 파싱 규칙(4장)이 의도대로 동작하는지 확인된다.

### 10.2 OAuth2MemberServiceTest

findOrCreate 의 세 갈래를 Mockito 로 검증한다. 기존 계정이면 연결된 회원을 반환하는지, 신규면 `Member` 와 `SocialAccount` 를 함께 저장하는지, 이메일이 없어도 가입되는지다.

`src/test/java/com/A/B/modules/auth/oauth2/service/OAuth2MemberServiceTest.java`

```java
package com.A.B.modules.auth.oauth2.service;

import com.A.B.modules.auth.domain.AuthProvider;
import com.A.B.modules.auth.domain.Member;
import com.A.B.modules.auth.domain.SocialAccount;
import com.A.B.modules.auth.oauth2.userinfo.OAuth2UserInfo;
import com.A.B.modules.auth.repository.MemberRepository;
import com.A.B.modules.auth.repository.SocialAccountRepository;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.BDDMockito.given;
import static org.mockito.BDDMockito.then;

@ExtendWith(MockitoExtension.class)
@DisplayName("OAuth2 회원 조회·생성 서비스 단위 테스트")
class OAuth2MemberServiceTest {

    @Mock
    private MemberRepository memberRepository;
    @Mock
    private SocialAccountRepository socialAccountRepository;
    @Mock
    private OAuth2UserInfo userInfo;

    @InjectMocks
    private OAuth2MemberService oAuth2MemberService;

    @Test
    @DisplayName("이미 연동된 소셜 계정은 기존 회원으로 로그인시킨다")
    void findOrCreate_withExistingSocialAccount_returnsLinkedMember() {
        Member member = Member.create("a@b.com", "nick");
        given(userInfo.getProviderId()).willReturn("pid");
        given(socialAccountRepository.findByProviderAndProviderId(AuthProvider.GOOGLE, "pid"))
                .willReturn(Optional.of(SocialAccount.create(member, AuthProvider.GOOGLE, "pid")));
        given(memberRepository.findById(any())).willReturn(Optional.of(member));

        Member result = oAuth2MemberService.findOrCreate(AuthProvider.GOOGLE, userInfo);

        assertThat(result).isSameAs(member);
        then(socialAccountRepository).should(org.mockito.Mockito.never()).save(any());
    }

    @Test
    @DisplayName("처음 보는 소셜 계정은 회원으로 새로 등록한다")
    void findOrCreate_withNewSocial_createsMemberAndSocialAccount() {
        given(userInfo.getProviderId()).willReturn("pid");
        given(userInfo.getEmail()).willReturn("new@b.com");
        given(userInfo.getNickname()).willReturn("newbie");
        given(socialAccountRepository.findByProviderAndProviderId(any(), any())).willReturn(Optional.empty());
        given(memberRepository.save(any(Member.class))).willAnswer(invocation -> invocation.getArgument(0));

        Member result = oAuth2MemberService.findOrCreate(AuthProvider.KAKAO, userInfo);

        assertThat(result.getEmail()).isEqualTo("new@b.com");
        assertThat(result.getUsername()).isEqualTo("newbie");
        then(socialAccountRepository).should().save(any(SocialAccount.class));
    }

    @Test
    @DisplayName("이메일을 제공하지 않는 소셜도 가입시킨다")
    void findOrCreate_withNewSocialAndNoEmail_stillCreatesMember() {
        given(userInfo.getProviderId()).willReturn("pid");
        given(userInfo.getEmail()).willReturn(null);
        given(socialAccountRepository.findByProviderAndProviderId(any(), any())).willReturn(Optional.empty());
        given(memberRepository.save(any(Member.class))).willAnswer(invocation -> invocation.getArgument(0));

        Member result = oAuth2MemberService.findOrCreate(AuthProvider.KAKAO, userInfo);

        assertThat(result.getEmail()).isNull();
        then(socialAccountRepository).should().save(any(SocialAccount.class));
    }
}
```

첫 테스트는 기존 계정이면 `save` 가 호출되지 않고 같은 회원 인스턴스가 돌아오는지, 둘째·셋째는 신규 가입 시 두 저장이 일어나며 이메일이 `null` 이어도 가입되는지를 확인한다. `userInfo` 를 Mock 으로 두어 provider 응답 구조와 무관하게 매핑 로직만 격리한다.

### 10.3 OAuth2ClientRegistrationConfigTest

05-1 의 `OAuth2ClientRegistrationConfig` 가 `app.oauth2` 자격증명으로 구성된 provider만 등록하는지, `app.auth.social.enabled=false` 면 등록 구성 자체가 뜨지 않는지 검증한다.

`src/test/java/com/A/B/modules/auth/oauth2/OAuth2ClientRegistrationConfigTest.java`

```java
package com.A.B.modules.auth.oauth2;

import com.A.B.modules.auth.oauth2.config.OAuth2ClientRegistrationConfig;
import com.A.B.modules.auth.oauth2.config.OAuth2Properties;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.oauth2.client.registration.ClientRegistration;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;

import static org.assertj.core.api.Assertions.assertThat;

@DisplayName("OAuth2 클라이언트 등록 구성 단위 테스트")
class OAuth2ClientRegistrationConfigTest {

    @EnableConfigurationProperties(OAuth2Properties.class)
    @Configuration
    static class Config {
    }

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withUserConfiguration(Config.class, OAuth2ClientRegistrationConfig.class);

    @Test
    @DisplayName("app.oauth2 의 provider 자격증명으로 구성된 provider만 등록한다")
    void bindsProvidersFromAppOauth2() {
        runner.withPropertyValues(
                "app.auth.social.enabled=true",
                "app.oauth2.google.client-id=g-id",
                "app.oauth2.google.client-secret=g-secret",
                "app.oauth2.kakao.client-id=k-id",
                "app.oauth2.kakao.client-secret=k-secret"
        ).run(context -> {
            assertThat(context).hasSingleBean(ClientRegistrationRepository.class);
            ClientRegistrationRepository repo = context.getBean(ClientRegistrationRepository.class);

            ClientRegistration google = repo.findByRegistrationId("google");
            ClientRegistration kakao = repo.findByRegistrationId("kakao");
            assertThat(google.getClientId()).isEqualTo("g-id");
            assertThat(kakao.getClientId()).isEqualTo("k-id");
            assertThat(repo.findByRegistrationId("naver")).isNull();
        });
    }

    @Test
    @DisplayName("social 토글이 꺼져 있으면 등록 구성이 뜨지 않는다")
    void disabledWhenSocialOff() {
        runner.withPropertyValues("app.auth.social.enabled=false")
                .run(context -> assertThat(context).doesNotHaveBean(ClientRegistrationRepository.class));
    }
}
```

`ApplicationContextRunner`: 실제 컨텍스트를 완전히 띄우지 않고 프로퍼티만 바꿔 가며 자동 구성 결과를 검증하는 슬라이스 도구다. `app.auth.social.enabled` 토글과 provider별 skip 규칙(05-1)을 컨텍스트 기동 없이 확인한다.

이로써 Part 05 의 소셜 로그인 구현이 끝난다. 전체를 한 번에 검증하고 완성된 시스템을 이름으로 다시 조립하는 마무리는 05-3(전체 검증과 아키텍처 복기)에서 다룬다.
