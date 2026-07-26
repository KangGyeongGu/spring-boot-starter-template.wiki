## INTRO

04-1 에서 `RefreshToken` 엔티티를 만들 때 원문 대신 해시를 저장하고, `used_at` 컬럼으로 소비 여부를 표시하도록 스키마를 잡았다. 그 컬럼들이 왜 그런 모양인지는 저장 로직을 만들면서 드러난다.

이 문서는 Refresh Token 을 발급·저장·회전·폐기하는 저장소 계층을 만든다. Access Token 은 짧게 살고 스테이트리스로 검증되지만, Refresh Token 은 오래 살면서 서버가 상태를 쥐고 있어야 하는 물건이다. 탈취되면 장기 세션이 통째로 넘어가므로, 저장 방식과 회전 규칙이 곧 이 시스템의 보안 수준을 정한다.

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
  class STORE now
```

발급된 refresh 를 해시로 저장하고 회전·재사용 탐지를 담는 저장소를 만든다.

</br>

## 목차

- [1. 불투명 토큰과 JWT 의 역할 분담](#1-불투명-토큰과-jwt-의-역할-분담)
- [2. 해시 저장과 회전, 재사용 탐지](#2-해시-저장과-회전-재사용-탐지)
- [3. 요구사항 정의](#3-요구사항-정의)
- [4. 쿠키 설정 프로퍼티](#4-쿠키-설정-프로퍼티)
- [5. 토큰 생성기와 해셔](#5-토큰-생성기와-해셔)
- [6. TokenPair 와 저장소 인터페이스](#6-tokenpair-와-저장소-인터페이스)
- [7. RDB 저장소 구현](#7-rdb-저장소-구현)
- [8. 만료 행 정리 스케줄러](#8-만료-행-정리-스케줄러)
- [9. 설정 추가](#9-설정-추가)
- [10. 확인: RefreshTokenRepositoryTest](#10-확인-refreshtokenrepositorytest)

</br>

## 1. 불투명 토큰과 JWT 의 역할 분담

Refresh Token 은 **불투명(opaque) 토큰**으로 만든다. 아무 의미도 담지 않은 고엔트로피 랜덤 문자열이다.

Refresh Token 을 JWT 로 만들면 폐기가 어렵다. JWT 는 스스로 유효한 토큰이라 서버가 특정 토큰을 무효화하려면 폐기 목록(blacklist)이라는 별도 상태를 끌어들여야 한다. 불투명 토큰은 저장소에 존재해야만 유효하므로, 저장소에서 행을 지우면 즉시 무효화된다.

### Access Token(JWT) vs Refresh Token(불투명)

| | Access Token(JWT) | Refresh Token(불투명) |
|---|---|---|
| 수명 | 짧음(1시간) | 김(14일) |
| 검증 | 매 요청 서명 검증, 저장소 조회 없음 | 저장소 조회로 유효 판정 |
| 폐기 | 만료까지 유효 | 저장소에서 행 삭제로 즉시 폐기 |
| 용도 | 매 요청 인증 | Access Token 재발급 |

</br>

## 2. 해시 저장과 회전, 재사용 탐지

### 해시 저장

Refresh Token 원문을 그대로 저장하면 DB 유출 시 모든 장기 세션이 넘어간다. 비밀번호처럼 단방향 해시로 저장하고, 제시된 토큰을 해시해 비교한다.

비밀번호와 달리 salt 가 필요 없다. salt 는 사전 공격·레인보우 테이블을 막는 것인데, Refresh Token 은 32바이트 난수라 추측 가능한 후보 집합이 없다. salt 없는 SHA-256 한 번으로 충분하며, 느린 해시(bcrypt 등)도 쓸 이유가 없다. 느린 해시는 약한 비밀번호의 무차별 대입을 지연시키는 것이지, 난수에는 대입할 후보가 없다.

### 회전(rotation)

Refresh Token 을 한 번 쓸 때마다 새 것으로 교체하고 옛것을 폐기한다. 각 토큰의 실질 수명이 "다음 재발급까지"로 줄어, 탈취된 토큰이 쓰일 수 있는 시간 창이 좁아진다.

핵심은 **원자적 1회 소비**다. 하나의 Refresh Token 은 정확히 한 번만 새 토큰과 교환되어야 하며, 같은 토큰으로 동시에 두 요청이 들어와도 하나만 성공해야 한다.

### 재사용 탐지(reuse detection)

이미 소비된 토큰의 재제시는 정상 흐름에서 나올 수 없는 사건이다. 정상 클라이언트는 회전으로 받은 새 토큰을 쓰지 옛 토큰을 다시 내밀지 않으므로, 옛 토큰의 재제시는 누군가 그 토큰을 탈취해 복제본을 들고 있다는 신호다.

이때는 해당 회원의 **모든** Refresh Token 을 폐기한다. 공격자와 정상 사용자 중 누가 옛 토큰을 들고 있는지 알 수 없으므로 둘 다 재로그인하게 만든다. OAuth 2.0 Security Best Current Practice 가 권고하는 대응이다.

재사용을 탐지하려면 소비된 토큰의 흔적이 필요하다. 소비 시 행을 지우지 않고 `used_at` 만 찍어 만료 전까지 보존한다.

> **📎 참고**: [OAuth 2.0 Security Best Current Practice — Refresh Token Protection](https://datatracker.ietf.org/doc/html/rfc9700#name-refresh-token-protection)

</br>

## 3. 요구사항 정의

이 문서에서 만드는 것은 다음과 같다.

(1) Refresh Token 을 담아 나르는 쿠키의 설정 프로퍼티(`RefreshTokenProperties`).

(2) 고엔트로피 랜덤 토큰 생성기(`RefreshTokenGenerator`)와 SHA-256 해셔(`RefreshTokenHasher`).

(3) 발급 결과를 묶는 `TokenPair` 와, 저장소 구현을 감추는 인터페이스(`RefreshTokenStore`).

(4) RDB 기반 저장소 구현(`RdbRefreshTokenStore`). 저장·원자적 소비(회전)·재사용 탐지·폐기를 담는다.

(5) 만료된 토큰 행을 주기적으로 지우는 스케줄러(`RefreshTokenScheduler`).

(6) 저장소 선택과 쿠키를 위한 설정 키(`application.yml`).

(7) 리포지토리 연산이 회전·재사용 탐지에 필요한 성질을 갖는지 검증하는 통합 테스트.

</br>

## 4. 쿠키 설정 프로퍼티

Refresh Token 은 응답 쿠키로 실려 나간다(쿠키 발급 자체는 04-3 에서 다룬다). 쿠키의 이름·경로·보안 속성은 환경마다 다르므로 프로퍼티로 뺀다.

### `common/config/RefreshTokenProperties.java`

```java
package com.A.B.common.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.refresh-token")
public record RefreshTokenProperties(
        Cookie cookie
) {
    public record Cookie(
            String name,
            String path,
            boolean secure,
            String sameSite
    ) {
    }
}
```

요구사항 (1) 을 충족한다.

`@ConfigurationProperties`: Part 01 의 `@ConfigurationPropertiesScan` 으로 스캔되어, 별도 등록 없이 `app.refresh-token.cookie.*` 값을 바인딩받는다.

`secure`·`sameSite`: 로컬과 운영에서 값이 다르며, 04-3 에서 프로파일별로 채운다.

</br>

## 5. 토큰 생성기와 해셔

### `modules/auth/token/RefreshTokenGenerator.java`

불투명 토큰을 만든다. 32바이트 난수를 URL-safe Base64 로 인코딩한다.

```java
package com.A.B.modules.auth.token;

import org.springframework.stereotype.Component;

import java.security.SecureRandom;
import java.util.Base64;

@Component
public class RefreshTokenGenerator {

    private static final int TOKEN_BYTES = 32;

    private final SecureRandom secureRandom = new SecureRandom();

    public String generate() {
        byte[] bytes = new byte[TOKEN_BYTES];
        secureRandom.nextBytes(bytes);
        return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
    }
}
```

`SecureRandom`: 암호학적으로 안전한 난수원. 32바이트(256비트) 엔트로피면 추측이 불가능하다.

`withoutPadding()`: URL-safe 인코딩에서 패딩(`=`)을 빼 쿠키에 그대로 실어도 문제없게 한다.

### `modules/auth/token/RefreshTokenHasher.java`

SHA-256 해시를 만든다. 상태가 없어 정적 유틸리티다.

```java
package com.A.B.modules.auth.token;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;

public final class RefreshTokenHasher {

    private RefreshTokenHasher() {}

    public static String hash(String rawToken) {
        try {
            MessageDigest digest = MessageDigest.getInstance("SHA-256");
            byte[] hashed = digest.digest(rawToken.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(hashed);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException("SHA-256 알고리즘을 사용할 수 없습니다.", e);
        }
    }
}
```

두 클래스가 요구사항 (2) 를 충족한다.

salt 없음(결정성): 같은 원문은 항상 같은 해시를 낸다. 저장 시 해시를 넣고, 제시된 토큰을 같은 방식으로 해시해 행을 찾는 조회에 이 결정성이 필요하다. 결과는 16진 문자열이라 유니크 컬럼의 키로 그대로 쓴다.

</br>

## 6. TokenPair 와 저장소 인터페이스

### `modules/auth/token/TokenPair.java`

발급 결과. 새 Access Token, 새 Refresh Token 원문, Refresh Token 의 만료 시점을 담는다.

```java
package com.A.B.modules.auth.token;

import java.time.Instant;

public record TokenPair(
        String accessToken,
        String refreshToken,
        Instant refreshExpiresAt
) {
}
```

### `modules/auth/token/RefreshTokenStore.java`

저장소 구현을 감추는 인터페이스. 04-4 에서 같은 계약을 RDB 와 Redis 두 구현으로 갈아끼우기 위해 둔다. 상위 계층은 이 인터페이스에만 의존한다.

> **🔧 디자인 패턴: Strategy Pattern (전략 패턴)**
> 같은 목적의 알고리즘·구현을 공통 인터페이스 뒤에 두고, 실행 시점에 어떤 구현을 쓸지 선택하는 패턴이다. 여기서는 Refresh Token 저장이라는 목적을 `RefreshTokenStore` 인터페이스로 정의하고, RDB 구현과 Redis 구현을 그 뒤에 둔다. 상위 계층은 인터페이스에만 의존하고, 어떤 구현이 주입될지는 설정(`app.refresh-token.store`)이 정한다.
>
> 📎 참고: [Refactoring Guru — Strategy](https://refactoring.guru/design-patterns/strategy)

```java
package com.A.B.modules.auth.token;

import java.time.Instant;
import java.util.Optional;

public interface RefreshTokenStore {

    void save(String memberId, String rawToken, Instant expiresAt);

    Optional<Long> consume(String rawToken);

    void delete(String rawToken);

    void deleteByMemberId(String memberId);
}
```

이 계약이 요구사항 (3) 을 충족한다.

raw 토큰 인자: 해싱은 구현 내부의 관심사이므로 상위 계층은 원문만 넘긴다.

`consume`: 회전의 핵심 연산. 성공하면 회원 ID, 소비 실패(무효·재사용)면 `empty` 를 반환한다. 재사용 탐지 시 반환 전에 그 회원의 전 토큰을 폐기한다.

</br>

## 7. RDB 저장소 구현

### `modules/auth/token/store/RdbRefreshTokenStore.java`

인터페이스를 RDB 로 구현한다. 04-1 의 `RefreshTokenRepository` 를 쓴다.

```java
package com.A.B.modules.auth.token.store;

import com.A.B.modules.auth.domain.RefreshToken;
import com.A.B.modules.auth.repository.RefreshTokenRepository;
import com.A.B.modules.auth.token.RefreshTokenHasher;
import com.A.B.modules.auth.token.RefreshTokenStore;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;
import java.util.Optional;

@Slf4j
@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "rdb", matchIfMissing = true)
public class RdbRefreshTokenStore implements RefreshTokenStore {

    private final RefreshTokenRepository refreshTokenRepository;

    @Override
    @Transactional
    public void save(String memberId, String rawToken, Instant expiresAt) {
        RefreshToken refreshToken = RefreshToken.create(
                Long.valueOf(memberId),
                RefreshTokenHasher.hash(rawToken),
                expiresAt
        );
        refreshTokenRepository.save(refreshToken);
    }

    @Override
    @Transactional
    public Optional<Long> consume(String rawToken) {
        String tokenHash = RefreshTokenHasher.hash(rawToken);
        RefreshToken token = refreshTokenRepository.findByTokenHash(tokenHash)
                .filter(t -> t.getExpiresAt().isAfter(Instant.now()))
                .orElse(null);
        if (token == null) return Optional.empty();

        if (token.isUsed()) {
            log.warn("Refresh token reuse detected: memberId={}", token.getMemberId());
            refreshTokenRepository.deleteByMemberId(token.getMemberId());
            return Optional.empty();
        }

        int rows = refreshTokenRepository.markUsed(tokenHash, Instant.now());
        return rows == 1 ? Optional.of(token.getMemberId()) : Optional.empty();
    }

    @Override
    @Transactional
    public void delete(String rawToken) {
        refreshTokenRepository.deleteByTokenHash(RefreshTokenHasher.hash(rawToken));
    }

    @Override
    @Transactional
    public void deleteByMemberId(String memberId) {
        refreshTokenRepository.deleteByMemberId(Long.valueOf(memberId));
    }

    @Transactional
    public int purgeExpired() {
        return refreshTokenRepository.deleteByExpiresAtBefore(Instant.now());
    }
}
```

요구사항 (4) 를 충족한다.

`@ConditionalOnProperty(havingValue = "rdb", matchIfMissing = true)`: `app.refresh-token.store` 가 `rdb` 이거나 없으면 등록된다. 저장소 기본값이 RDB 라는 뜻이며, Redis 구현은 04-4 에서 `redis` 값에 건다.

`consume`: 회전과 재사용 탐지를 담는다. 순서는 다음과 같다.

1. 해시로 행을 찾되 만료된 행은 `filter` 로 걸러 없는 것으로 취급한다. 없으면 `empty`.
2. 찾은 행이 이미 소비됐으면(`isUsed`) 재사용이다. 경고 로그를 남기고 그 회원의 전 토큰을 지운 뒤 `empty`.
3. 미소비 행이면 `markUsed` 로 `used_at` 을 찍는다. `used_at IS NULL` 조건부 UPDATE 라 동시 두 요청 중 하나만 1행을 갱신하고 나머지는 0행. 영향 행 수가 1일 때만 소비 성공으로 보고 회원 ID 를 반환한다.

3번의 조건부 UPDATE 가 원자적 1회 소비를 만든다. "조회 후 갱신"으로 나누면 두 요청이 같은 미사용 행을 보고 둘 다 성공할 수 있으나, 갱신에 조건을 실어 DB 가 판정하면 하나만 이긴다.

`purgeExpired`: 인터페이스 밖의 메서드. 만료 정리는 저장소 계약이 아니라 RDB 구현의 내부 관리 작업이다. Redis 는 네이티브 TTL 로 만료 행이 스스로 사라져 필요 없다(04-4).

</br>

## 8. 만료 행 정리 스케줄러

RDB 는 만료 행을 스스로 지우지 않는다. `used_at` 보존 정책 때문에 소비된 토큰 행도 만료 전까지 쌓인다. 만료 시점이 지나면 재사용 탐지 창도 끝나 안전하게 지울 수 있으므로 주기 작업으로 처리한다.

### `modules/auth/token/RefreshTokenScheduler.java`

```java
package com.A.B.modules.auth.token;

import com.A.B.modules.auth.token.store.RdbRefreshTokenStore;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Slf4j
@Component
@EnableScheduling
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "rdb", matchIfMissing = true)
public class RefreshTokenScheduler {

    private final RdbRefreshTokenStore rdbRefreshTokenStore;

    @Scheduled(cron = "${app.refresh-token.purge-cron:0 0 * * * *}")
    public void purgeExpired() {
        int removed = rdbRefreshTokenStore.purgeExpired();
        if (removed > 0) {
            log.info("Purged {} expired refresh tokens", removed);
        }
    }
}
```

요구사항 (5) 를 충족한다.

`@EnableScheduling`: 스케줄링 인프라를 켠다. 이 애노테이션이 없으면 `@Scheduled` 메서드는 빈으로 등록만 되고 실행되지 않는다.

`@ConditionalOnProperty(havingValue = "rdb")`: RDB 저장소와 같은 조건. Redis 저장소를 쓰면 이 빈은 뜨지 않아, 만료 정리가 저장소 종류에 종속된 관심사임이 드러난다.

`@Scheduled(cron = "${app.refresh-token.purge-cron:0 0 * * * *}")`: 설정이 없으면 매시 정각에 돈다. 스케줄 표현식은 코드의 동작 상수라 인라인 기본값을 둔다.

</br>

## 9. 설정 추가

### `application.yml`

저장소를 켜는 키와 쿠키 값을 추가한다. 저장소 선택은 환경변수 `REFRESH_TOKEN_STORE` 로 주입한다.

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
```

`store: ${REFRESH_TOKEN_STORE}`: 폴백 기본값 없음. `.env` 무폴백·fail-fast 원칙(Part 01)에 따라 환경변수가 없으면 기동에 실패해 설정 누락을 조기에 드러낸다.

`cookie.path: /api/v1/auth`: Refresh Token 쿠키를 재발급·로그아웃 요청에만 싣도록 경로를 인증 엔드포인트로 좁힌다. 04-3 의 쿠키 발급과 맞물린다.

### `.env.example`

```bash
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
```

요구사항 (6) 을 충족한다.

`secure`·`sameSite`: 프로파일별로 다르므로 `application-local.yml`·`application-prod.yml` 에 나눠 두며, 04-3 에서 채운다.

</br>

## 10. 확인: RefreshTokenRepositoryTest

리포지토리 연산이 회전·재사용 탐지·정리가 요구하는 성질을 실 DB 에서 갖는지 검증한다. `markUsed` 의 조건부 UPDATE 가 두 번째 호출에서 0행을 반환하는지, 삭제·조회가 정확히 대상만 다루는지는 JPQL 과 DB 동작에 달려 Mock 으로 검증되지 않는다.

### `support/RepositoryTestSupport.java`

영속 계층 슬라이스 테스트의 공통 베이스. Part 01 의 `IntegrationTestSupport`(풀 컨텍스트 E2E)와 달리, 리포지토리 한 계층만 실 DB 에 붙여 검증하는 테스트가 이 클래스를 상속한다. 이번 테스트가 그 첫 사용처다.

```java
package com.A.B.support;

import com.A.B.config.JpaConfig;
import org.junit.jupiter.api.Tag;
import org.springframework.boot.test.autoconfigure.jdbc.AutoConfigureTestDatabase;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.context.annotation.Import;
import org.springframework.test.context.ActiveProfiles;

@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(JpaConfig.class)
@Tag("integration")
@ActiveProfiles("local")
public abstract class RepositoryTestSupport {
}
```

`@DataJpaTest`: JPA 관련 빈(리포지토리·`EntityManager`)만 올리는 슬라이스. 각 테스트는 트랜잭션 안에서 돌고 끝나면 롤백되어, 슬라이스 단위 검증은 요청 간 커밋 보존을 신경 쓸 필요가 없다.

`@AutoConfigureTestDatabase(replace = NONE)`: `@DataJpaTest` 는 기본으로 임베디드 DB 로 대체하려 한다. 이를 꺼서 실 Postgres 에 붙인다. `markUsed` 의 조건부 UPDATE 반환 행 수 같은 벤더 의존 동작을 실 엔진으로 확인하기 위해서다.

`@Import(JpaConfig.class)`: `@DataJpaTest` 슬라이스는 일반 `@Configuration` 을 로드하지 않아 Auditing 이 꺼진 채로 돈다. `JpaConfig` 를 명시로 포함하지 않으면 `@CreatedDate` 가 채워지지 않아 `created_at` NOT NULL 위반이 난다.

`@Tag("integration")`: 실 DB 가 필요한 테스트로 분류해 `integrationTest` 태스크에서만 실행한다.

### `modules/auth/repository/RefreshTokenRepositoryTest.java`

공통 애노테이션을 베이스로 옮겼으므로, 테스트는 `RepositoryTestSupport` 를 상속하고 검증만 담는다.

```java
package com.A.B.modules.auth.repository;

import com.A.B.modules.auth.domain.Member;
import com.A.B.modules.auth.domain.RefreshToken;
import com.A.B.support.RepositoryTestSupport;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;

import java.time.Instant;

import static org.assertj.core.api.Assertions.assertThat;

@DisplayName("RefreshToken 리포지토리 슬라이스 테스트")
class RefreshTokenRepositoryTest extends RepositoryTestSupport {

    @Autowired
    private RefreshTokenRepository refreshTokenRepository;

    @Autowired
    private MemberRepository memberRepository;

    private Long memberId;
    private Long otherMemberId;

    @BeforeEach
    void seedMembers() {
        memberId = memberRepository.save(Member.create(null, "member")).getId();
        otherMemberId = memberRepository.save(Member.create(null, "other")).getId();
    }

    private Instant future() {
        return Instant.now().plusSeconds(3600);
    }

    @Test
    @DisplayName("토큰 해시로 저장하고 다시 찾을 수 있다")
    void saveAndFindByTokenHash() {
        refreshTokenRepository.save(RefreshToken.create(memberId, "hash-1", future()));

        assertThat(refreshTokenRepository.findByTokenHash("hash-1")).isPresent();
        assertThat(refreshTokenRepository.findByTokenHash("missing")).isEmpty();
    }

    @Test
    @DisplayName("토큰 해시로 개별 삭제한다")
    void deleteByTokenHash() {
        refreshTokenRepository.save(RefreshToken.create(memberId, "hash-1", future()));

        refreshTokenRepository.deleteByTokenHash("hash-1");

        assertThat(refreshTokenRepository.findByTokenHash("hash-1")).isEmpty();
    }

    @Test
    @DisplayName("회원 단위 삭제는 다른 회원 토큰을 건드리지 않는다")
    void deleteByMemberId_removesOnlyThatMembersTokens() {
        refreshTokenRepository.save(RefreshToken.create(memberId, "h1", future()));
        refreshTokenRepository.save(RefreshToken.create(memberId, "h2", future()));
        refreshTokenRepository.save(RefreshToken.create(otherMemberId, "h3", future()));

        refreshTokenRepository.deleteByMemberId(memberId);

        assertThat(refreshTokenRepository.findByTokenHash("h1")).isEmpty();
        assertThat(refreshTokenRepository.findByTokenHash("h2")).isEmpty();
        assertThat(refreshTokenRepository.findByTokenHash("h3")).isPresent();
    }

    @Test
    @DisplayName("토큰 소비는 한 번만 성공한다")
    void markUsed_secondCallReturnsZero() {
        refreshTokenRepository.save(RefreshToken.create(memberId, "hash-1", future()));

        assertThat(refreshTokenRepository.markUsed("hash-1", Instant.now())).isEqualTo(1);
        assertThat(refreshTokenRepository.markUsed("hash-1", Instant.now())).isZero();
    }

    @Test
    @DisplayName("만료된 토큰만 삭제되어야 한다")
    void deleteByExpiresAtBefore_removesExpiredOnly() {
        refreshTokenRepository.save(RefreshToken.create(memberId, "expired", Instant.now().minusSeconds(10)));
        refreshTokenRepository.save(RefreshToken.create(memberId, "fresh", future()));

        long removed = refreshTokenRepository.deleteByExpiresAtBefore(Instant.now());

        assertThat(removed).isEqualTo(1);
        assertThat(refreshTokenRepository.findByTokenHash("expired")).isEmpty();
        assertThat(refreshTokenRepository.findByTokenHash("fresh")).isPresent();
    }
}
```

두 파일이 요구사항 (7) 을 충족한다.

`extends RepositoryTestSupport`: 슬라이스 애노테이션(`@DataJpaTest`·실 DB·`JpaConfig`·`integration` 태그)을 베이스에서 물려받는다.

`seedMembers`: `refresh_tokens.member_id` 는 `members` FK 다. 존재하지 않는 회원 ID 를 하드코딩하면 실행 순서·DB 상태에 따라 결과가 달라지므로, 각 테스트가 참조할 회원을 직접 만들어 그 ID 를 쓴다.

`markUsed_secondCallReturnsZero`: 원자적 소비의 근거. 첫 호출은 1행, 두 번째는 `used_at IS NULL` 조건에 걸려 0행. `consume` 이 영향 행 수로 소비 성공을 판정하는 근거다.

`deleteByMemberId_removesOnlyThatMembersTokens`: 재사용 탐지 폐기가 그 회원으로 한정됨을 확인.

`deleteByExpiresAtBefore_removesExpiredOnly`: 정리 스케줄러가 만료 행만 지움을 확인.

이 테스트는 `./gradlew integrationTest` 로 실행하며, `DB_URL`·`DB_USERNAME`·`DB_PASSWORD` 를 `.env.local` 에 채운 뒤 돌린다. 저장소가 갖춰졌으니, 04-3 에서는 이 위에 가입·로그인·재발급·탈퇴로 이어지는 인증 서비스와 API 를 추가한다.
