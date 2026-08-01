## INTRO

Part 02 에서 `JwtTokenProvider` 로 요청마다 토큰을 검증하고 `SecurityContext` 에 인증을 저장하는 스테이트리스 HTTP 인증을 완성했다. 
그 인증은 서블릿 필터 체인 위에서만 동작한다. 서버가 클라이언트에게 먼저 말을 걸어야 하는 실시간 통신은 요청-응답 필터 범위 밖에 있다.

WebSocket 은 연결을 한 번 맺으면 양방향으로 프레임이 오가는 별도의 채널이며, 그 위에서 도는 STOMP 는 필터가 아니라 메시지 채널 인터셉터로 인증을 건다.
실시간 통신 구축을 위해 STOMP 프레임 모델을 정리하고, CONNECT 프레임에서 JWT 를 검증하는 채널 인터셉터와 브로커 설정을 만든다.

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
  class WSAUTH now
```

STOMP CONNECT 프레임에서 JWT 로 채널을 인증하는 자리를 만든다.

</br>

## 목차

- [1. WebSocket 위의 STOMP](#1-websocket-위의-stomp)
- [2. STOMP 채널에서의 인증](#2-stomp-채널에서의-인증)
- [3. 요구사항 정의](#3-요구사항-정의)
- [4. StompAuthChannelInterceptor](#4-stompauthchannelinterceptor)
- [5. StompErrorHandler](#5-stomperrorhandler)
- [6. WebSocketConfig](#6-websocketconfig)

</br>

## 1. WebSocket 위의 STOMP

WebSocket 은 HTTP 핸드셰이크로 시작해 연결을 TCP 수준의 양방향 채널로 승격시키는 전송 프로토콜이다. 한 번 연결되면 서버와 클라이언트가 서로 독립적으로 프레임을 보낸다.

### raw WebSocket

바이트를 주고받는 것 외에 아무 규약도 정하지 않는다. 어떤 메시지가 구독 요청인지, 어디로 보내는 메시지인지, 특정 사용자에게만 보내는 메시지인지 구분하는 문법이 없다.

### STOMP

raw WebSocket 위에 메시징 문법을 더한 프로토콜(Simple Text Oriented Messaging Protocol)이다. HTTP 처럼 명령(command) + 헤더 + 본문으로 이뤄진 텍스트 프레임을 정의한다. 주요 명령은 다음과 같다.

| 명령 | 방향 | 의미 |
|---|---|---|
| `CONNECT` | 클라이언트 → 서버 | STOMP 세션 시작. 인증 정보를 여기 싣는다 |
| `SUBSCRIBE` | 클라이언트 → 서버 | 특정 destination 구독 |
| `SEND` | 클라이언트 → 서버 | destination 으로 메시지 전송 |
| `MESSAGE` | 서버 → 클라이언트 | 구독한 destination 으로 도착한 메시지 |
| `ERROR` | 서버 → 클라이언트 | 처리 실패 통보(보통 연결 종료를 동반) |

### destination 과 브로커

destination 은 STOMP 의 주소 체계다. 클라이언트가 `/topic/room-1` 같은 destination 을 구독하면, 그 destination 으로 온 메시지를 브로커가 구독 중인 모든 세션에게 `MESSAGE` 프레임으로 전달한다. 발신자는 수신자가 몇 명인지, 누구인지 알 필요가 없다. destination 이 발신과 수신을 느슨하게 연결한다.

Spring 은 destination 을 세 갈래로 나눠 다룬다.

| 갈래 | 접두어 | 의미 |
|---|---|---|
| 브로커 destination | `/topic`, `/queue` | 브로커가 구독-발행을 관리하는 주소. 서버가 이리로 보내면 구독자에게 전달된다 |
| 애플리케이션 destination | `/app` | 클라이언트 `SEND` 를 서버 `@MessageMapping` 핸들러로 라우팅하는 접두어 |
| 유저 destination | `/user` | 특정 사용자 한 명에게만 보내는 주소. 브로커가 그 사용자의 세션 전용 destination 으로 변환한다 |

raw WebSocket 만으로 실시간 기능을 만들면 구독 관리, 유저별 전송, 연결 생존 확인(하트비트)을 전부 직접 구현해야 한다. STOMP 와 Spring 의 심플 브로커는 이 셋을 규약과 인프라로 제공한다. 구독은 `SUBSCRIBE`/`UNSUBSCRIBE` 명령으로, 유저별 전송은 `/user` destination 으로, 하트비트는 STOMP 헤더 협상으로 처리된다.

</br>

## 2. STOMP 채널에서의 인증

### HTTP 인증과의 차이

HTTP 인증은 매 요청 헤더에 `Authorization: Bearer ...` 를 실어 서블릿 필터가 검증한다. STOMP 는 CONNECT 로 연결을 한 번 맺고 나면 그 위에서 SUBSCRIBE/SEND 프레임이 오간다. 매 프레임이 독립된 HTTP 요청이 아니므로, 인증은 CONNECT 프레임에서 한 번 확인하고 그 결과를 세션에 붙여 둔다.

STOMP 메시지는 서블릿 필터 체인을 거치지 않고 메시지 채널을 통과한다. 클라이언트가 보낸 프레임은 클라이언트 인바운드 채널(client inbound channel)로 들어오며, 이 채널에 `ChannelInterceptor` 를 등록하면 프레임이 처리되기 직전에 가로챌 수 있다. 인증은 이 인터셉터의 `preSend` 에서 건다.

### 네이티브 헤더로 토큰을 받는 이유

WebSocket 핸드셰이크는 HTTP 로 시작하지만, 브라우저의 WebSocket API 는 핸드셰이크 요청에 임의의 헤더를 붙이는 것을 허용하지 않는다. HTTP `Authorization` 헤더에 토큰을 싣는 방법은 브라우저 클라이언트에서 쓸 수 없다. 대신 STOMP CONNECT 프레임 자체에 `Authorization` 헤더를 담아 보내면, 서버는 이를 네이티브 헤더(`getFirstNativeHeader`)로 꺼내 검증한다. 이 헤더는 HTTP 헤더가 아니라 STOMP 프레임 안의 헤더다.

CONNECT 에서 토큰을 검증하면 인증 주체(principal)를 세션에 저장하고, 이후 SUBSCRIBE/SEND 는 세션에 인증이 붙어 있는지만 확인한다. 인증이 없으면 프레임을 거부한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant Ch as 클라이언트 인바운드 채널
    participant I as StompAuthChannelInterceptor
    participant B as 심플 브로커

    C->>Ch: CONNECT (Authorization: Bearer ...)
    Ch->>I: preSend
    I->>I: JWT 검증 → accessor.setUser(인증)
    I-->>C: CONNECTED
    C->>Ch: SUBSCRIBE /topic/room-1
    Ch->>I: preSend
    I->>I: accessor.getUser() 확인
    I->>B: 구독 등록
    Note over I: 인증 없으면 MessageDeliveryException → ERROR 프레임
```

CONNECT 단계에서 던지는 예외는 연결을 거부한다. 이 예외는 `@MessageExceptionHandler` 로 처리되지 않는다. 인터셉터는 메시지 핸들러 앞단이라 핸들러의 예외 처리 범위 밖이다. 인터셉터에서 던진 예외는 별도의 STOMP 에러 핸들러가 ERROR 프레임으로 변환한다(03-2 에서 `@MessageExceptionHandler` 와의 역할 분담을 다룬다).

</br>

## 3. 요구사항 정의

이 글에서 만드는 것은 다음과 같다.

(1) CONNECT 프레임에서 STOMP 네이티브 `Authorization` 헤더의 JWT 를 검증하고, 통과하면 인증 주체를 세션에 저장하는 채널 인터셉터. Part 02 의 `JwtTokenProvider` 를 재사용한다.

(2) 같은 인터셉터에서 SUBSCRIBE/SEND 프레임은 세션에 인증이 있는지만 확인하고, 없으면 거부한다.

(3) 인터셉터가 던진 예외를 내부 원문 노출 없이 ERROR 프레임으로 표준화하는 에러 핸들러.

(4) 브로커·destination 접두어·엔드포인트·하트비트·전송 한도를 설정하는 WebSocket 설정. 하트비트 스케줄러는 `@Scheduled` 실행기와 섞이지 않도록 전용 빈으로 분리한다.

(5) `app.websocket.enabled` 토글로 위 구성 전체를 켜고 끌 수 있게 한다.

(6) `/ws/**` 핸드셰이크 경로의 허용 규칙을 02-2 의 `HttpSecurityCustomizer` 구현으로 기여한다. 토글이 꺼지면 경로 허용도 함께 사라진다.

</br>

## 4. StompAuthChannelInterceptor

### `websocket/security/StompAuthChannelInterceptor.java`

`ChannelInterceptor` 를 구현하고 `preSend` 에서 프레임 명령별로 분기하는 인증 인터셉터.

```java
package com.A.B.websocket.security;

import com.A.B.common.security.JwtTokenProvider;
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.ExpiredJwtException;
import io.jsonwebtoken.JwtException;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.lang.Nullable;
import org.springframework.messaging.Message;
import org.springframework.messaging.MessageChannel;
import org.springframework.messaging.MessageDeliveryException;
import org.springframework.messaging.simp.stomp.StompHeaderAccessor;
import org.springframework.messaging.support.ChannelInterceptor;
import org.springframework.messaging.support.MessageHeaderAccessor;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.websocket.enabled", havingValue = "true")
public class StompAuthChannelInterceptor implements ChannelInterceptor {

    private static final String BEARER_PREFIX = "Bearer ";

    private final JwtTokenProvider jwtTokenProvider;

    @Nullable
    @Override
    public Message<?> preSend(Message<?> message, MessageChannel channel) {
        StompHeaderAccessor accessor = MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);
        if (accessor == null || accessor.getCommand() == null) return message;

        switch (accessor.getCommand()) {
            case CONNECT -> handleConnect(accessor);
            case SUBSCRIBE, SEND -> requireAuthenticated(accessor);
            default -> {}
        }

        return message;
    }

    private void handleConnect(StompHeaderAccessor accessor) {
        String header = accessor.getFirstNativeHeader("Authorization");
        if (header == null || !header.startsWith(BEARER_PREFIX)) {
            throw new MessageDeliveryException("인증이 필요합니다.");
        }

        String token = header.substring(BEARER_PREFIX.length());
        Claims claims;
        try {
            claims = jwtTokenProvider.parse(token);
        } catch (ExpiredJwtException ex) {
            throw new MessageDeliveryException("만료된 토큰입니다.");
        } catch (JwtException | IllegalArgumentException ex) {
            throw new MessageDeliveryException("유효하지 않은 토큰입니다.");
        }

        String subject = jwtTokenProvider.getSubject(claims);
        List<SimpleGrantedAuthority> authorities = jwtTokenProvider.getRoles(claims).stream()
                .map(SimpleGrantedAuthority::new)
                .toList();

        Authentication authentication = new UsernamePasswordAuthenticationToken(subject, null, authorities);
        accessor.setUser(authentication);
    }

    private void requireAuthenticated(StompHeaderAccessor accessor) {
        if (accessor.getUser() == null) {
            throw new MessageDeliveryException("인증이 필요합니다.");
        }

        // Destination 별 인가 규칙은 이 지점에서 추가.
    }


}
```

요구사항 (1)·(2)를 충족한다.

`preSend`: 프레임이 채널을 통과하기 직전 호출된다. STOMP 헤더 접근자를 얻어 명령별로 분기하고, 명령이 없는 프레임(하트비트 등)은 그대로 흘려보낸다. `case CONNECT -> handleConnect(accessor)` 는 화살표 switch 문법으로, 매칭된 경우 화살표 오른쪽 하나만 실행하며 `break` 가 필요 없다(Java 14+).

`handleConnect`: 네이티브 헤더 `Authorization` 에서 `Bearer ` 접두어를 확인하고 `JwtTokenProvider.parse` 로 토큰을 검증한다. 통과하면 subject(회원 ID)·roles 로 만든 `UsernamePasswordAuthenticationToken` 을 `accessor.setUser` 로 세션에 저장한다. 이 principal 은 이후 세션의 모든 프레임에서 `accessor.getUser()` 로 조회되며, `/user` destination 전송 시 대상 식별자가 된다.

`ExpiredJwtException`: 만료된 토큰. 클라이언트가 재발급 후 재연결할 수 있다.

`JwtException`·`IllegalArgumentException`: 서명 불일치·형식 오류. 만료와 그 외를 나눠 `MessageDeliveryException` 의 문구로 원인을 구분한다.

`requireAuthenticated`: SUBSCRIBE/SEND 는 CONNECT 에서 저장한 인증이 세션에 있는지만 확인하고, 없으면 거부한다. destination 별 인가가 필요하면 이 지점에 규칙을 더한다.

`@ConditionalOnProperty(name = "app.websocket.enabled", havingValue = "true")`: `app.websocket.enabled` 가 명시적으로 `true` 일 때만 빈을 등록한다. WebSocket 관련 빈 전체에 같은 조건을 걸어 토글 한 값으로 묶음을 켜고 끈다(6절).

</br>

## 5. StompErrorHandler

### `websocket/exception/StompErrorHandler.java`

인터셉터가 던진 예외와 STOMP 프레임 처리 중 발생한 예외를 클라이언트에게 ERROR 프레임으로 돌려주는 핸들러. `StompSubProtocolErrorHandler` 를 상속한다.

```java
package com.A.B.websocket.exception;

import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.lang.Nullable;
import org.springframework.messaging.Message;
import org.springframework.messaging.simp.stomp.StompCommand;
import org.springframework.messaging.simp.stomp.StompHeaderAccessor;
import org.springframework.messaging.support.MessageBuilder;
import org.springframework.stereotype.Component;
import org.springframework.web.socket.messaging.StompSubProtocolErrorHandler;

@Component
@ConditionalOnProperty(name = "app.websocket.enabled", havingValue = "true")
public class StompErrorHandler extends StompSubProtocolErrorHandler {

    @Nullable
    @Override
    public Message<byte[]> handleClientMessageProcessingError(@Nullable Message<byte[]> clientMessage, Throwable ex) {
        Throwable cause = ex.getCause() != null ? ex.getCause() : ex;
        String message = cause.getMessage() != null ? cause.getMessage() : "요청을 처리할 수 없습니다.";

        StompHeaderAccessor accessor = StompHeaderAccessor.create(StompCommand.ERROR);
        accessor.setMessage(message);
        return MessageBuilder.createMessage(new byte[0], accessor.getMessageHeaders());
    }
}
```

요구사항 (3)을 충족한다.

`handleClientMessageProcessingError`: 프레임 처리 중 예외가 났을 때 보낼 ERROR 프레임을 조립한다. `MessageDeliveryException` 은 보통 원래 예외를 `getCause` 로 감싸므로 cause 가 있으면 cause 를, 없으면 예외 자체의 메시지를 `message` 헤더에 담는다.

스택 트레이스나 내부 원문은 노출하지 않고, 인터셉터가 던질 때 정한 사용자용 문구("인증이 필요합니다.", "만료된 토큰입니다." 등)만 전달한다. 4절에서 예외 문구를 사용자 관점으로 다듬은 이유가 여기에 있다.

</br>

## 6. WebSocketConfig

### `websocket/config/WebSocketConfig.java`

브로커·엔드포인트·인터셉터·에러 핸들러를 배선하는 설정.

```java
package com.A.B.websocket.config;

import com.A.B.common.config.CorsProperties;
import com.A.B.websocket.exception.StompErrorHandler;
import com.A.B.websocket.security.StompAuthChannelInterceptor;
import lombok.RequiredArgsConstructor;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.ChannelRegistration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.scheduling.concurrent.ThreadPoolTaskScheduler;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketTransportRegistration;

@Configuration
@EnableWebSocketMessageBroker
@RequiredArgsConstructor
@ConditionalOnProperty(name = "app.websocket.enabled", havingValue = "true")
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    private final StompAuthChannelInterceptor stompAuthChannelInterceptor;
    private final StompErrorHandler stompErrorHandler;
    private final CorsProperties corsProperties;

    @Bean
    public ThreadPoolTaskScheduler wsHeartbeatScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setPoolSize(1);
        scheduler.setThreadNamePrefix("ws-heartbeat-");
        scheduler.initialize();
        return scheduler;
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic", "/queue")
                .setHeartbeatValue(new long[]{10000, 10000})
                .setTaskScheduler(wsHeartbeatScheduler());
        registry.setApplicationDestinationPrefixes("/app");
        registry.setUserDestinationPrefix("/user");
    }

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.setErrorHandler(stompErrorHandler);
        registry.addEndpoint("/ws")
                .setAllowedOrigins(corsProperties.allowedOrigins().toArray(String[]::new));
    }

    @Override
    public void configureClientInboundChannel(ChannelRegistration registration) {
        registration.interceptors(stompAuthChannelInterceptor);
    }

    @Override
    public void configureWebSocketTransport(WebSocketTransportRegistration registry) {
        registry.setMessageSizeLimit(64 * 1024)
                .setSendTimeLimit(20 * 1000)
                .setSendBufferSizeLimit(512 * 1024);
    }
}
```

요구사항 (4)·(5)를 충족한다.

`@EnableWebSocketMessageBroker`: STOMP 메시지 브로커 활성화.

`enableSimpleBroker("/topic", "/queue")`: 내장 심플 브로커가 관리할 브로커 destination 등록.

`setApplicationDestinationPrefixes("/app")`: 클라이언트 SEND 를 서버 핸들러로 라우팅할 접두어.

`setUserDestinationPrefix("/user")`: 유저별 destination 접두어.

`setHeartbeatValue(new long[]{10000, 10000})`: 서버-클라이언트 양방향 하트비트 주기를 10초로 협상. 하트비트는 연결 생존을 주기적으로 확인해 죽은 연결을 정리하는 STOMP 의 생존 신호이며, 이를 보내려면 스케줄러가 필요하다.

`wsHeartbeatScheduler`: 하트비트 전용 스케줄러. 빈 이름을 `taskScheduler` 로 두면 `@Scheduled` 실행기가 이 빈을 자기 실행기로 채택해, 모든 `@Scheduled` 작업이 하트비트용 단일 스레드 풀에서 돌게 된다. 간섭을 막기 위해 이름을 `wsHeartbeatScheduler` 로 두고 풀 크기 1의 전용 스케줄러로 격리한다.

`registerStompEndpoints`: 클라이언트가 접속할 `/ws` 엔드포인트를 등록하고 5절의 에러 핸들러를 붙인다. `setAllowedOrigins` 에는 `CorsProperties.allowedOrigins()` 를 넘겨, HTTP CORS 와 WebSocket 핸드셰이크의 허용 오리진을 같은 값 하나로 관리한다.

`configureClientInboundChannel`: 4절의 인증 인터셉터를 클라이언트 인바운드 채널에 등록한다. 클라이언트가 보낸 프레임은 이 채널을 지나며 `preSend` 로 가로채진다.

`configureWebSocketTransport`: 메시지 크기 한도(64KB)·전송 타임아웃(20초)·송신 버퍼 한도(512KB). 과도한 프레임이나 느린 클라이언트가 서버 자원을 잠식하지 못하게 하는 안전 한도다.

### `websocket/security/WebSocketSecurityCustomizer.java`

STOMP 핸드셰이크는 `/ws` HTTP 요청으로 시작하므로, 이 경로가 Security 인가에서 허용되어야 한다. 02-2 에서 정한 대로 이 허용은 중앙 설정이 아니라 WebSocket 기능이 스스로 기여한다.

```java
package com.A.B.websocket.security;

import com.A.B.common.security.HttpSecurityCustomizer;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.stereotype.Component;

@Component
@ConditionalOnProperty(name = "app.websocket.enabled", havingValue = "true")
public class WebSocketSecurityCustomizer implements HttpSecurityCustomizer {

    @Override
    public void customize(HttpSecurity httpSecurity) throws Exception {
        httpSecurity.authorizeHttpRequests(auth -> auth
                .requestMatchers("/ws/**").permitAll());
    }
}
```

요구사항 (6)을 충족한다.

`customize`: `/ws/**` 를 허용 규칙으로 등록한다. 02-2 의 체인에서 기능 기여 구간에 적용되므로 최종 잠금(`denyAll`)보다 앞선다.

같은 토글 조건: 이 빈도 `app.websocket.enabled` 에 걸려 있어, WebSocket 을 끄면 핸드셰이크 경로 허용까지 함께 사라져 `/ws/**` 는 최종 잠금에 걸린다. 기능과 그 기능의 보안 예외가 항상 같이 움직인다.

네 클래스(`StompAuthChannelInterceptor`·`StompErrorHandler`·`WebSocketConfig`·`WebSocketSecurityCustomizer`)에 같은 `@ConditionalOnProperty` 가 걸려, `app.websocket.enabled` 값 하나로 WebSocket 구성 전체가 함께 등록되거나 함께 빠진다. 이 값은 `application.yaml` 의 키로 노출되며 `.env` 의 `WEBSOCKET_ENABLED` 로 주입한다.

```yaml
app:
  websocket:
    enabled: ${WEBSOCKET_ENABLED}
```

실시간 기능이 필요 없는 프로젝트는 `WEBSOCKET_ENABLED=false` 로 두면 WebSocket 관련 빈이 전혀 뜨지 않는다. 이 토글이 WebSocket 을 `core` 브랜치에 포함하면서도 부담 없이 끌 수 있게 한다.

연결 인증과 브로커 구성이 갖춰졌다. 03-2 에서 서버가 클라이언트로 내보내는 이벤트의 공통 Envelope 와 `StompEventPublisher`, 그리고 인터셉터가 다루지 못하는 핸들러 단계 예외를 다룬다.
