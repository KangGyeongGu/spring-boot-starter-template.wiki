## INTRO

04-2 에서 Refresh Token 저장소를 만들 때 구현을 `RefreshTokenStore` 인터페이스 뒤에 감췄고, RDB 구현에는 `@ConditionalOnProperty` 로 `rdb` 값에 걸리는 조건을 달았다. 그때는 조건에 걸리는 구현이 하나뿐이라 조건의 의미가 절반만 드러났다.

이 문서에서 나머지 절반을 채운다. 같은 인터페이스를 Redis 로 구현하고 `redis` 값에 걸어, 설정 한 줄로 저장소를 교체한다. 상위 계층(`AuthTokenService`·`AuthService`)은 인터페이스에만 의존하므로 한 글자도 바뀌지 않는다. Refresh Token 처럼 짧게 살고 만료되는 데이터는 Redis 의 만료 관리와 원자 연산이 RDB 보다 자연스럽게 맞물린다.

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

같은 저장소 자리를 토글로 Redis 구현으로 바꾼다.

</br>

## 목차

- [1. 조건부 빈으로 저장소를 토글하는 구조](#1-조건부-빈으로-저장소를-토글하는-구조)
- [2. Redis 네이티브 TTL 과 RDB purge 스케줄러](#2-redis-네이티브-ttl-과-rdb-purge-스케줄러)
- [3. GETDEL 원자 소비와 tombstone](#3-getdel-원자-소비와-tombstone)
- [4. 요구사항 정의](#4-요구사항-정의)
- [5. 의존성 추가](#5-의존성-추가)
- [6. Redis 자동 구성 제외](#6-redis-자동-구성-제외)
- [7. AuthRedis 구성](#7-authredis-구성)
- [8. RedisRefreshTokenStore](#8-redisrefreshtokenstore)
- [9. 설정 추가](#9-설정-추가)

</br>

## 1. 조건부 빈으로 저장소를 토글하는 구조

저장소 교체의 축은 `@ConditionalOnProperty` 다. 이 애노테이션은 지정한 설정 값이 특정 값일 때만 빈을 등록한다. 04-2 의 `RdbRefreshTokenStore` 는 이렇게 걸려 있었다.

```java
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "rdb")
```

이제 만들 Redis 구현에는 같은 키에 다른 값을 건다.

```java
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "redis")
```

`app.refresh-token.store` 가 `rdb` 면 RDB 구현이, `redis` 면 Redis 구현이 컨텍스트에 뜬다. 값은 `.env` 로 반드시 주입한다. 둘은 배타적이라 `RefreshTokenStore` 빈은 어느 순간에도 정확히 하나만 존재한다. 상위 계층은 인터페이스 하나를 주입받으므로 어느 구현이 들어왔는지 알 필요가 없다.

부속 컴포넌트도 같은 조건에 건다. RDB 저장소에만 필요한 만료 정리 스케줄러(`RefreshTokenScheduler`)와 Redis 저장소에만 필요한 연결·설정(`AuthRedisConfig`)을 각각 조건에 걸어, 쓰이지 않는 저장소의 부속은 뜨지 않게 한다.

```mermaid
flowchart TB
    SVC["AuthTokenService"]
    IF["RefreshTokenStore 인터페이스"]
    SVC --> IF

    subgraph RDB_ON["store=rdb (기본)"]
        RDB["RdbRefreshTokenStore"]
        SCHED["RefreshTokenScheduler"]
    end

    subgraph REDIS_ON["store=redis"]
        REDIS["RedisRefreshTokenStore"]
        CFG["AuthRedisConfig"]
    end

    IF -.->|"@ConditionalOnProperty rdb"| RDB
    IF -.->|"@ConditionalOnProperty redis"| REDIS
```

</br>

## 2. Redis 네이티브 TTL 과 RDB purge 스케줄러

두 저장소는 만료를 누가 관리하느냐가 근본적으로 다르다.

### RDB 만료 vs Redis TTL

RDB 는 만료를 스스로 처리하지 못한다. `expires_at` 컬럼을 두고, 그 시점이 지난 행을 스케줄러(`RefreshTokenScheduler`)가 주기적으로 지운다(04-2). 스케줄러가 없으면 만료 행이 계속 쌓인다.

Redis 는 만료가 기본 기능이다. 키에 TTL(Time To Live)을 걸면 그 시간이 지난 키를 Redis 가 스스로 제거한다. 저장 시 남은 수명을 TTL 로 설정하면 만료된 토큰은 조회 시점에 이미 사라져 있어, 별도 정리 작업이 필요 없다. 그래서 Redis 저장소를 쓰면 `RefreshTokenScheduler` 는 뜨지 않는다(1절의 조건).

Refresh Token 은 발급 순간부터 수명이 정해지고 그 뒤엔 무의미해지는, 만료 관리가 핵심인 데이터다. RDB 는 이를 컬럼+스케줄러로 흉내 내지만 Redis 는 저장 시 TTL 한 번으로 끝난다.

</br>

## 3. GETDEL 원자 소비와 tombstone

회전의 원자적 1회 소비도 저장소마다 다르게 보장한다.

### 조건부 UPDATE vs GETDEL

RDB 는 `used_at IS NULL` 조건부 UPDATE 로 경쟁을 걸렀다(04-2). Redis 는 **GETDEL** 로 같은 성질을 얻는다. GETDEL 은 키의 값을 읽는 동시에 삭제하는 원자 명령이다. 하나의 토큰 키에 동시에 두 요청이 GETDEL 을 보내도 값을 받는 것은 하나뿐이고 나머지는 이미 지워진 키에서 `null` 을 받는다. 별도 락 없이 명령 하나가 원자성을 보장한다.

### tombstone 으로 재사용 탐지

재사용 탐지에는 흔적이 필요하다. RDB 는 소비된 행을 `used_at` 으로 보존했으나, Redis 는 GETDEL 로 토큰 키를 지워 흔적이 남지 않는다. 그래서 소비 시 **tombstone** 을 별도 키(`refresh:used:*`)에 원래 만료 시점까지 남긴다. 소비된 토큰이 다시 오면 원래 키는 없지만 tombstone 이 남아 재사용임을 안다. tombstone 도 TTL 로 원래 만료 시점에 사라지므로, 재사용 탐지 창은 RDB 와 똑같이 "만료 전까지"로 정렬된다.

> **🔧 개념: tombstone**
> 데이터를 물리적으로 삭제한 자리에 "여기 있던 것이 삭제됐다"는 표식을 남기는 기법이다. 값 자체는 지우되 삭제됐다는 사실은 보존해, 이후 그 자리를 참조하는 요청이 삭제 이력을 알 수 있게 한다. 여기서는 소비된 Refresh Token 의 표식을 남겨 재사용 탐지에 쓴다.

### Redis 저장 구조

지금까지의 TTL·GETDEL·tombstone 을 Redis 키 세 갈래로 옮긴다.

- `refresh:token:<해시> → memberId`: 토큰 하나를 회원에 매핑한다. 토큰별 TTL 을 여기에 건다.
- `refresh:member:<id> → 해시 Set`: 한 회원이 가진 토큰 해시들의 색인. 회원 단위 폐기(`deleteByMemberId`)에 쓴다.
- `refresh:used:<해시> → memberId`: 소비된 토큰의 tombstone.

**왜 토큰을 키로 두는가.** 재발급 요청이 들고 오는 것은 Refresh Token 하나뿐이고, 그 시점에 서버는 회원이 누구인지 아직 모른다. 토큰을 키로 두어야 토큰만으로 회원을 찾을 수 있다. 또 만료가 토큰 단위로 걸리므로, TTL 을 거는 대상 자체가 토큰 키여야 한다. 회원을 키로 두면 이 두 성질을 모두 잃는다.

`refresh:member:<id>` 색인에도 `save` 가 매번 EXPIRE 로 TTL 을 다시 건다. 이 EXPIRE 는 색인 줄의 수명을 방금 저장한 최신 토큰의 수명으로 갱신하는 의미다. 회원이 로그인을 이어 가는 동안 색인은 가장 나중 토큰이 살아 있는 한 유지되고, 모든 토큰이 만료되면 색인도 함께 사라진다.

</br>

## 4. 요구사항 정의

이 문서에서 만드는 것은 다음과 같다.

(1) Redis 클라이언트 의존성 추가(`build.gradle`).

(2) Redis 자동 구성을 껐다 켜지도록 기본 제외(`BApplication`).

(3) `store=redis` 일 때만 Redis 연결과 템플릿을 구성하는 `AuthRedis` 한 벌(한정자 애노테이션·프로퍼티·구성). 문자열 전용 템플릿과 함께, 이후 프로젝트가 객체를 캐싱할 때 쓸 JSON `RedisTemplate` 도 제공한다.

(4) `RefreshTokenStore` 의 Redis 구현(`RedisRefreshTokenStore`). GETDEL 원자 소비와 tombstone 재사용 탐지를 담는다.

(5) Redis 접속 환경변수 추가(`.env.example`).

</br>

## 5. 의존성 추가

### `build.gradle`

Redis 클라이언트를 추가한다. Spring Data Redis 스타터 한 줄이다.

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

// 실 DB(Postgres/MySQL) + Flyway 로 컨텍스트·스키마를 검증하는 통합 테스트.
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

요구사항 (1) 을 충족한다.

`spring-boot-starter-data-redis`: Lettuce 클라이언트와 `RedisTemplate` 을 딸려 온다. 이 의존이 있으면 Spring Boot 가 Redis 자동 구성을 시도하는데, 토글로 켜고 끄는 이 템플릿에서는 자동 구성이 항상 도는 것이 곤란하다. 다음 절에서 막는다.

</br>

## 6. Redis 자동 구성 제외

`spring-boot-starter-data-redis` 를 추가하면 `RedisAutoConfiguration` 이 활성화되어 앱 기동 시 Redis 연결을 구성하려 든다. Redis 가 선택 기능인 이 템플릿에서는 `store=rdb` 로 Redis 없이 도는 환경에서도 자동 구성이 연결을 시도해 불필요한 의존이 생긴다. 자동 구성을 기본에서 제외하고 `store=redis` 일 때만 직접 구성한다(다음 절).

### `BApplication.java` (수정)

```java
package com.A.B;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration;
import org.springframework.boot.context.properties.ConfigurationPropertiesScan;

@SpringBootApplication(exclude = RedisAutoConfiguration.class)
@ConfigurationPropertiesScan
public class BApplication {

    public static void main(String[] args) {
        SpringApplication.run(BApplication.class, args);
    }

}
```

요구사항 (2) 를 충족한다.

`@SpringBootApplication(exclude = RedisAutoConfiguration.class)`: 자동 구성을 끈다. Redis 연결은 `store=redis` 조건이 켜질 때만 `RedisConfig` 가 명시적으로 만든다.

### Redis 레포지토리 자동설정 끄기

`RedisAutoConfiguration` 을 exclude 하면 그것이 주던 `redisTemplate` 빈이 사라진다. 그런데 `spring-boot-starter-data-redis` 는 Redis 레포지토리 자동설정도 함께 켜고, 이 자동설정은 `redisTemplate` 빈을 **이름으로** 요구한다. 이 템플릿은 Redis 레포지토리 기능을 쓰지 않으므로, 이 자동설정을 꺼 두지 않으면 컨텍스트 기동이 "`redisTemplate` 빈을 찾을 수 없음"으로 실패한다. `application.yaml` 에서 해당 자동설정을 끈다.

```yaml
spring:
  data:
    redis:
      repositories:
        enabled: false
```

`store=rdb` 로 Redis 없이 도는 환경까지 포함해, Redis 레포지토리 자동설정은 이 프로젝트에서 항상 불필요하므로 프로파일과 무관한 공통 `application.yaml` 에 둔다.

</br>

## 7. AuthRedis 구성

Redis 연결·템플릿 빈은 용도 한정자 방식으로 만든다. 이 템플릿의 Redis 인스턴스는 인증 계열 휘발 데이터(refresh token, 이후 블랙리스트·로그인 시도 등이 합류할 수 있는 부류)를 담는 용도이므로 한정자 이름을 `AuthRedis` 로 둔다. 기본값(`@Primary`)은 두지 않는다. 기본값이 있으면 한정자를 빠뜨린 주입이 조용히 기본 인스턴스에 붙지만, 기본값이 없으면 파생 프로젝트가 두 번째 Redis 를 추가하는 순간 한정 없는 주입이 기동 시점에 즉시 실패해 드러난다.

한정자는 문자열(`@Qualifier("...")`)이 아니라 커스텀 애노테이션으로 만든다. 문자열은 오타가 기동 전까지 드러나지 않지만 애노테이션은 오타가 컴파일 오류다.

### `config/AuthRedis.java`

```java
package com.A.B.config;

import org.springframework.beans.factory.annotation.Qualifier;

import java.lang.annotation.Retention;
import java.lang.annotation.Target;

import static java.lang.annotation.ElementType.*;
import static java.lang.annotation.RetentionPolicy.*;

@Qualifier
@Retention(RUNTIME)
@Target({FIELD, PARAMETER, METHOD, TYPE})
public @interface AuthRedis {
}
```

`@Qualifier` 메타 애노테이션: 이 선언으로 Spring 한정자로 동작한다. 본문 없는 마커이며 매칭은 오토와이어링에 내장되어 있다.

### `config/AuthRedisProperties.java`

```java
package com.A.B.config;

import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties(prefix = "app.redis.auth")
public record AuthRedisProperties(
        String host,
        int port
) {
}
```

`app.redis.auth.*`: 9절에서 추가하는 yaml 키에 바인딩된다. 접속 정보가 `@Value` 로 흩어지지 않고 인스턴스별 record 하나에 모인다.

### `config/AuthRedisConfig.java`

```java
package com.A.B.config;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "redis")
public class AuthRedisConfig {

    @Bean
    @AuthRedis
    public RedisConnectionFactory authRedisConnectionFactory(AuthRedisProperties properties) {
        return new LettuceConnectionFactory(new RedisStandaloneConfiguration(properties.host(), properties.port()));
    }

    @Bean
    @AuthRedis
    public StringRedisTemplate authStringRedisTemplate(@AuthRedis RedisConnectionFactory connectionFactory) {
        return new StringRedisTemplate(connectionFactory);
    }

    @Bean
    @AuthRedis
    public RedisTemplate<String, Object> authRedisTemplate(@AuthRedis RedisConnectionFactory connectionFactory) {
        StringRedisSerializer keySerializer = new StringRedisSerializer();
        GenericJackson2JsonRedisSerializer valueSerializer = new GenericJackson2JsonRedisSerializer();

        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(keySerializer);
        template.setHashKeySerializer(keySerializer);
        template.setValueSerializer(valueSerializer);
        template.setHashValueSerializer(valueSerializer);

        return template;
    }
}
```

요구사항의 Redis 연결 부분을 충족한다.

`@ConditionalOnProperty(store=redis)`: 현재 이 인스턴스의 유일한 소비자가 refresh token 저장소이므로 그 토글에 수명을 묶는다. 다른 인증 데이터가 합류하면 조건을 그에 맞게 넓힌다.

세 빈: 연결 팩토리, 문자열 템플릿, 객체 템플릿(키 String·값 JSON 직렬화)을 한 벌로 제공한다. 전부 `@AuthRedis` 가 붙고, 구성 내부의 팩토리 주입도 한정자로 지목한다. 파생 프로젝트가 다른 용도의 Redis 를 추가할 때는 같은 형태(애노테이션·프로퍼티·구성 한 벌)를 하나 더 만든다.

### `lombok.config`

프로젝트 루트에 둔다.

```
config.stopBubbling = true
lombok.copyableAnnotations += org.springframework.beans.factory.annotation.Qualifier
lombok.copyableAnnotations += com.A.B.config.AuthRedis
```

`copyableAnnotations`: `@RequiredArgsConstructor` 가 생성자를 만들 때 필드의 한정자 애노테이션을 생성자 매개변수로 복사하게 한다. Spring 은 생성자 매개변수의 한정자를 보고 주입하므로, 이 등록이 있어야 필드에 `@AuthRedis` 한 줄만 붙이는 방식이 성립한다. `com.A.B` 문자열은 IDE 패키지 리팩터링이 바꾸지 않으므로 프로젝트 전환 시 수기로 바꾼다.

</br>

## 8. RedisRefreshTokenStore

### `modules/auth/token/store/RedisRefreshTokenStore.java`

`RefreshTokenStore` 인터페이스를 Redis 로 구현한다. RDB 구현과 같은 계약을 TTL·GETDEL·tombstone 으로 옮긴다.

```java
package com.A.B.modules.auth.token.store;

import com.A.B.config.AuthRedis;
import com.A.B.modules.auth.token.RefreshTokenHasher;
import com.A.B.modules.auth.token.RefreshTokenStore;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.Set;
import java.util.concurrent.TimeUnit;

@Slf4j
@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.refresh-token.store", havingValue = "redis")
public class RedisRefreshTokenStore implements RefreshTokenStore {

    private static final String TOKEN_KEY_PREFIX = "refresh:token:";
    private static final String MEMBER_KEY_PREFIX = "refresh:member:";
    private static final String USED_KEY_PREFIX = "refresh:used:";

    @AuthRedis private final StringRedisTemplate stringRedisTemplate;

    @Override
    public void save(String memberId, String rawToken, Instant expiresAt) {
        Duration ttl = Duration.between(Instant.now(), expiresAt);
        if (ttl.isZero() || ttl.isNegative()) return;

        String tokenHash = RefreshTokenHasher.hash(rawToken);
        stringRedisTemplate.opsForValue().set(tokenKey(tokenHash), memberId, ttl);
        stringRedisTemplate.opsForSet().add(memberKey(memberId), tokenHash);
        stringRedisTemplate.expire(memberKey(memberId), ttl);
    }


    @Override
    public Optional<Long> consume(String rawToken) {
        String tokenHash = RefreshTokenHasher.hash(rawToken);

        long remainingSeconds = stringRedisTemplate.getExpire(tokenKey(tokenHash), TimeUnit.SECONDS);
        String memberId = stringRedisTemplate.opsForValue().getAndDelete(tokenKey(tokenHash));

        if (memberId != null) {
            stringRedisTemplate.opsForSet().remove(memberKey(memberId), tokenHash);

            if (remainingSeconds > 0) {
                stringRedisTemplate.opsForValue().set(useKey(tokenHash), memberId, Duration.ofSeconds(remainingSeconds));
            }
            return Optional.of(Long.valueOf(memberId));
        }

        String reusedMemberId = stringRedisTemplate.opsForValue().get(useKey(tokenHash));

        if (reusedMemberId != null) {
            log.warn("Refresh Token reuse detected: memberId={}", reusedMemberId);
            deleteByMemberId(reusedMemberId);
        }

        return Optional.empty();
    }

    @Override
    public void delete(String rawToken) {
        String tokenHash = RefreshTokenHasher.hash(rawToken);
        String memberId = stringRedisTemplate.opsForValue().get(tokenKey(tokenHash));
        stringRedisTemplate.delete(tokenKey(tokenHash));

        if (memberId != null) {
            stringRedisTemplate.opsForSet().remove(memberKey(memberId), tokenHash);
        }
    }

    @Override
    public void deleteByMemberId(String memberId) {
        Set<String> tokenHashes = stringRedisTemplate.opsForSet().members(memberKey(memberId));

        List<String> keys = new ArrayList<>();
        if (tokenHashes != null) {
            tokenHashes.forEach(hash -> keys.add(tokenKey(hash)));
        }
        keys.add(memberKey(memberId));

        stringRedisTemplate.delete(keys);
    }

    private String tokenKey(String tokenHash) {
        return TOKEN_KEY_PREFIX + tokenHash;
    }

    private String memberKey(String memberId) {
        return MEMBER_KEY_PREFIX + memberId;
    }

    private String useKey(String tokenHash) {
        return USED_KEY_PREFIX + tokenHash;
    }
}
```

요구사항 (4) 를 충족한다. 04-2 의 RDB 구현과 완전히 같은 계약(`save`·`consume`·`delete`·`deleteByMemberId`)을 채우므로, `AuthTokenService` 는 어느 쪽이 주입됐는지 모른 채 동일하게 동작한다.

키 구조는 세 갈래다.

| 키 | 값 | 용도 |
|---|---|---|
| `refresh:token:{해시}` | 회원 ID | 토큰 하나를 회원에 매핑. TTL 보유. |
| `refresh:member:{회원ID}` | 토큰 해시 집합(Set) | 회원 단위 폐기(`deleteByMemberId`). |
| `refresh:used:{해시}` | 회원 ID | tombstone. |

`save`: 남은 수명을 TTL 로 계산해 토큰 키에 건다(2절 네이티브 TTL). 이미 만료됐으면 저장하지 않는다. 회원 집합에도 해시를 넣고 같은 TTL 을 걸어, 미소비 토큰이 만료되면 집합에서도 사라지게 한다.

`consume`: 3절의 핵심. 소비 전 남은 TTL 을 읽어 두고, GETDEL(`getAndDelete`)로 토큰 키를 원자적으로 읽고 지운다.

1. 값을 받았으면 소비 성공. 회원 집합에서 해시를 빼고 남은 TTL 만큼 tombstone(`refresh:used:`)을 남긴 뒤 회원 ID 를 반환한다.
2. 값이 `null` 이면 토큰이 이미 없다. tombstone 이 있으면 소비됐던 토큰의 재제시이므로 재사용으로 판정해 회원의 전 토큰을 폐기하고 `empty`.
3. tombstone 도 없으면 존재하지 않은 토큰이라 `empty`.

`deleteByMemberId`: 회원 집합에 든 토큰 해시로 토큰 키들을 모으고 마지막에 회원 집합 키까지 한 리스트에 담아, `stringRedisTemplate.delete(keys)` 다중 키 DEL 한 번으로 지운다. 토큰마다 왕복하면 삭제할 토큰이 N 개일 때 왕복이 N+2(집합 조회 1 + 토큰 N + 집합 삭제 1)까지 늘지만, 다중 키 DEL 로 묶으면 왕복이 2(집합 조회 1 + 일괄 삭제 1)로 고정된다.

</br>

## 9. 설정 추가

### `application.yaml` (수정)

`AuthRedisProperties` 가 바인딩할 접속 키를 추가한다. 값은 `.env` 로 주입한다.

```yaml
app:

  redis:
    auth:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT}
```

이 키는 항상 바인딩되므로, RDB 저장소를 쓰는 구성에서도 `REDIS_HOST`/`REDIS_PORT` 는 `.env` 에 주입되어야 한다(전 항목 fail-fast 원칙 그대로).

### `.env.example`

Redis 접속 정보를 추가한다. `REFRESH_TOKEN_STORE=redis` 로 바꿀 때 쓴다.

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
AUTH_LOCAL_ENABLED=true

# Redis (REFRESH_TOKEN_STORE=redis 일 때 사용)
REDIS_HOST=localhost
REDIS_PORT=6379
```

요구사항 (5) 를 충족한다.

`REFRESH_TOKEN_STORE`: `rdb` 또는 `redis` 를 명시 주입한다. `redis` 면 `AuthRedisConfig`·`RedisRefreshTokenStore` 가 뜨고 RDB 저장소·스케줄러가 내려간다. 저장소 교체에 필요한 것은 이 환경변수와 Redis 접속 정보뿐이며 애플리케이션 코드는 그대로다.

### `scripts/local/docker-compose.yml` (수정)

로컬 의존 서비스에 redis 를 추가한다.

```yaml
name: spring-template-local

services:
  postgres:
    image: postgres:16-alpine
    container_name: spring-template-postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: template
      POSTGRES_USER: mydatabase
      POSTGRES_PASSWORD: mydatabase
    volumes:
      - ./.data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mydatabase -d template"]
      interval: 5s
      timeout: 3s
      retries: 10

  # REFRESH_TOKEN_STORE=redis 일 때만 필요. rdb 모드면 postgres만 띄워도 된다.
  redis:
    image: redis:7-alpine
    container_name: spring-template-redis
    ports:
      - "6379:6379"
    volumes:
      - ./.data/redis:/data
```

요구사항 (5) 를 충족한다.

`./.data/redis`: postgres 와 같은 방식으로 데이터를 `scripts/local/.data/` 아래에 바인드 마운트한다.

이로써 Part 04 가 끝난다. 회원 모델과 자사 인증, Refresh Token 저장소, 그리고 그 저장소를 RDB 와 Redis 사이에서 토글하는 구조까지 갖췄다. 자사 로그인 경로는 완결됐고, 남은 것은 같은 `Member` 허브로 합류하는 소셜 로그인이다.
