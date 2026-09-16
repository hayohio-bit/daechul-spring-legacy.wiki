# 로깅 (Log4j2)

이 문서는 SLF4J 와 Log4j2 의 관계, `log4j2.xml` 설정, 그리고 이 프로젝트의 로깅 사용 방식을 설명합니다.

---

## 1. 로깅 라이브러리의 구조

### 1.1 파사드와 구현체

자바에는 여러 로깅 라이브러리가 있습니다. 라이브러리마다 다른 API 를 쓰면, 여러 라이브러리를 조합한 애플리케이션에서 로그 설정이 제각각이 됩니다.

SLF4J(Simple Logging Facade for Java)는 이를 해결하는 공통 인터페이스입니다. 파사드(facade)란 여러 구현체 앞에 놓여 하나의 인터페이스를 제공하는 계층을 가리킵니다.

```
애플리케이션 코드 / 스프링 내부 코드
        ↓ (SLF4J API 호출)
     SLF4J
        ↓ (바인딩)
  log4j-slf4j-impl        ← 연결 계층
        ↓
     Log4j2 (log4j-core)  ← 실제 출력
        ↓
   콘솔 / 파일
```

### 1.2 이 프로젝트의 의존성

```xml
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>${log4j2.version}</version>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>${log4j2.version}</version>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j-impl</artifactId>
    <version>${log4j2.version}</version>
</dependency>
```

| 아티팩트 | 역할 |
| :--- | :--- |
| `log4j-api` | Log4j2 의 인터페이스 |
| `log4j-core` | Log4j2 의 구현체 |
| `log4j-slf4j-impl` | SLF4J 호출을 Log4j2 로 전달하는 바인딩 |

`log4j-slf4j-impl` 이 있으므로 스프링 내부의 SLF4J 호출도 Log4j2 로 넘어가고, 결과적으로 애플리케이션과 프레임워크의 로그가 같은 `log4j2.xml` 설정을 따릅니다.

이 바인딩이 없으면 SLF4J 가 다음 경고를 출력하고 로그를 버립니다.

```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation.
```

**바인딩이 둘 이상이면 안 됩니다.** `logback-classic` 과 `log4j-slf4j-impl` 이 함께 클래스패스에 있으면 SLF4J 가 어느 쪽을 쓸지 임의로 선택하고 다음 경고를 출력합니다.

```
SLF4J: Class path contains multiple SLF4J bindings.
```

이 상황에서는 `log4j2.xml` 설정이 적용되지 않을 수 있으므로, `mvn dependency:tree` 로 중복 바인딩을 확인하고 하나를 제외해야 합니다.

---

## 2. log4j2.xml 설정

`src/main/resources/log4j2.xml` 전문:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
	<Appenders>
    	<Console name="Console" target="SYSTEM_OUT">
        <PatternLayout
            pattern="[TEST] %d{HH:mm:ss} [%t] %-5level %c{1.} - %msg%n"/>
    	</Console>
	</Appenders>

	<Loggers>
	    <Logger name="org.zerock" level="INFO" additivity="false">
	        <AppenderRef ref="Console"/>
	    </Logger>

	        <Root level="INFO">
	            <AppenderRef ref="Console"/>
	        </Root>
    </Loggers>
</Configuration>
```

### 2.1 status 속성

```xml
<Configuration status="WARN">
```

Log4j2 자체의 내부 로그 레벨입니다. 설정 파일을 읽는 과정에서 발생한 문제를 이 레벨로 출력합니다. `DEBUG` 로 바꾸면 어떤 설정 파일이 어디에서 로드되었는지 확인할 수 있으므로, 설정이 반영되지 않을 때 원인을 찾는 데 쓸 수 있습니다.

### 2.2 Appender

어펜더는 로그를 어디로 보낼지 정의합니다.

```xml
<Console name="Console" target="SYSTEM_OUT">
```

`SYSTEM_OUT` 은 표준 출력입니다. 톰캣에서는 `catalina.out` 에 기록되고, Docker 컨테이너에서는 `docker logs` 로 확인할 수 있습니다.

컨테이너 환경에서는 표준 출력으로 내보내는 것이 권장되는 방식입니다. 컨테이너 안의 파일에 로그를 쓰면 컨테이너가 재시작될 때 사라지고, 로그 수집 도구가 읽기 어렵습니다.

### 2.3 PatternLayout

```
[TEST] %d{HH:mm:ss} [%t] %-5level %c{1.} - %msg%n
```

| 변환 문자 | 의미 | 출력 예 |
| :--- | :--- | :--- |
| `%d{HH:mm:ss}` | 시각 | `14:32:07` |
| `%t` | 스레드 이름 | `http-nio-8080-exec-3` |
| `%-5level` | 로그 레벨, 왼쪽 정렬 5자 | `INFO ` |
| `%c{1.}` | 로거 이름 축약 | `o.z.s.BoardServiceImpl` |
| `%msg` | 로그 메시지 | `register......BoardDTO(...)` |
| `%n` | 줄바꿈 | |

`%c{1.}` 의 `{1.}` 은 패키지 이름을 첫 글자로 줄이고 마지막 요소만 온전히 남기는 형식입니다. `org.zerock.service.BoardServiceImpl` 이 `o.z.s.BoardServiceImpl` 로 출력됩니다.

`%-5level` 의 `-5` 는 최소 5자 폭으로 왼쪽 정렬하라는 지정입니다. `INFO`(4자)와 `DEBUG`(5자)의 폭이 맞아 로그가 열을 이룹니다.

접두사로 `[TEST]` 가 고정되어 있습니다. 테스트 실행 중에 로그를 구분하려는 목적으로 보이지만, 이 설정 파일은 `src/main/resources` 에 있으므로 운영 실행에서도 같은 접두사가 붙습니다. 실행 환경과 무관하게 모든 로그에 `[TEST]` 가 나타납니다.

**예외 스택 트레이스 출력**: 현재 패턴에는 `%ex` 나 `%throwable` 이 없습니다. 다만 PatternLayout 은 패턴에 예외 변환 문자가 없으면 기본적으로 예외를 메시지 뒤에 출력하므로, `log.error("메시지", e)` 형태로 예외를 전달하면 스택 트레이스가 남습니다.

### 2.4 Logger 와 Root

```xml
<Logger name="org.zerock" level="INFO" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>

<Root level="INFO">
    <AppenderRef ref="Console"/>
</Root>
```

로거는 이름으로 계층을 이룹니다. `org.zerock.service.BoardServiceImpl` 이라는 로거는 `org.zerock.service`, `org.zerock`, `org`, 루트 순으로 상위를 갖습니다. 설정에서 가장 가까운 상위 로거의 레벨이 적용됩니다.

`additivity="false"` 는 상위 로거로 로그를 전파하지 않는다는 설정입니다. 이 값이 `true`(기본값)이면 `org.zerock` 로거와 `Root` 로거가 모두 같은 콘솔 어펜더로 출력하므로 로그가 두 번 찍힙니다.

`Root` 는 다른 로거에 해당하지 않는 모든 로그를 처리합니다. 현재 설정은 스프링, MyBatis, HikariCP 의 로그도 INFO 이상이면 출력합니다.

### 2.5 로그 레벨

```
TRACE < DEBUG < INFO < WARN < ERROR < FATAL
```

설정한 레벨 이상의 로그만 출력됩니다. `level="INFO"` 는 INFO, WARN, ERROR, FATAL 을 출력하고 DEBUG 와 TRACE 를 버립니다.

| 레벨 | 용도 |
| :--- | :--- |
| `TRACE` | 상세한 추적 정보 |
| `DEBUG` | 개발 중 확인용 정보 (SQL, 변수 값) |
| `INFO` | 정상 동작의 주요 사건 |
| `WARN` | 문제는 아니지만 확인이 필요한 상황 |
| `ERROR` | 처리에 실패한 오류 |
| `FATAL` | 애플리케이션을 중단시키는 오류 |

---

## 3. 코드에서의 로깅

### 3.1 @Log4j2

```java
@Service
@Log4j2
public class BoardServiceImpl implements BoardService {
    public void register(BoardDTO board) {
        log.info("register......" + board);
    }
}
```

Lombok 의 `@Log4j2` 가 다음 필드를 생성합니다.

```java
private static final org.apache.logging.log4j.Logger log =
        LogManager.getLogger(BoardServiceImpl.class);
```

로거 이름이 클래스의 전체 이름이므로 `log4j2.xml` 의 `<Logger name="org.zerock">` 설정이 적용됩니다.

### 3.2 문자열 연결과 파라미터 치환

이 프로젝트의 제품 코드는 대부분 문자열 연결을 사용합니다.

```java
log.info("register......" + board);
log.info("list: " + cri);
log.info("remove..." + seq);
```

테스트 코드는 파라미터 치환을 사용합니다.

```java
log.info("BoardMapper getList() 반환 개수: {}", list.size());
log.info("Datasource 클래스: {}", dataSource.getClass().getName());
```

두 방식에는 차이가 있습니다.

**문자열 연결**은 로그 레벨과 무관하게 `board.toString()` 을 호출하고 문자열을 만듭니다. 레벨이 WARN 으로 설정되어 INFO 로그가 출력되지 않는 상황에서도 문자열 생성 비용은 발생합니다.

**파라미터 치환**은 레벨 검사를 통과한 뒤에야 `{}` 자리를 채웁니다. 출력되지 않을 로그에서는 `toString()` 이 호출되지 않습니다.

호출 빈도가 높은 메서드에서 큰 객체를 로그에 남길 때 이 차이가 누적됩니다. 파라미터 치환 방식으로 통일하는 편이 낫습니다.

```java
log.info("register...... {}", board);
```

### 3.3 SLF4J 직접 사용

`CustomUserDetailsService` 는 Lombok 없이 SLF4J 를 직접 사용합니다.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger log = LoggerFactory.getLogger(CustomUserDetailsService.class);
```

그리고 조회 결과를 `warn` 레벨로 기록합니다.

```java
log.warn("Load User By UserName : " + userName);
MemberDTO vo = memberMapper.read(userName);
log.warn("queried by member mapper: " + vo);
```

`warn` 은 확인이 필요한 상황에 쓰는 레벨인데, 정상적인 로그인 처리 과정을 기록하고 있습니다. 개발 중 로그를 확실히 보기 위해 레벨을 올린 것으로 보이며, `debug` 나 `info` 로 낮추는 것이 레벨의 의미에 맞습니다.

`MemberDTO` 가 `toString()` 을 재정의하지 않았으므로 `queried by member mapper:` 뒤에는 클래스 이름과 해시 코드가 출력됩니다. 결과적으로 비밀번호 해시는 로그에 남지 않습니다. `MemberDTO` 에 `@Data` 나 `@ToString` 을 추가하면 이 로그에 비밀번호 해시가 포함되므로 주의해야 합니다.

---

## 4. 설정 개선 제안

### 4.1 SQL 로그 출력

MyBatis 는 매퍼 인터페이스의 전체 이름을 로거 이름으로 사용합니다. 다음 설정을 추가하면 실행되는 SQL 과 파라미터를 볼 수 있습니다.

```xml
<Logger name="org.zerock.mapper" level="DEBUG" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

출력 형태는 다음과 같습니다.

```
==>  Preparing: SELECT * FROM board WHERE delflag = false ORDER BY seq DESC LIMIT ?, ?
==> Parameters: 0(Integer), 10(Integer)
<==      Total: 10
```

현재 `org.zerock` 로거가 INFO 로 설정되어 있어 DEBUG 로그가 걸러집니다. 위 설정은 더 구체적인 이름이므로 `org.zerock` 설정보다 우선 적용됩니다.

### 4.2 파일 출력

콘솔 출력만으로는 과거 로그를 조회할 수 없습니다. 파일 어펜더를 추가하면 보관할 수 있습니다.

```xml
<RollingFile name="File" fileName="logs/app.log"
             filePattern="logs/app-%d{yyyy-MM-dd}.log.gz">
    <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss} [%t] %-5level %c{1.} - %msg%n"/>
    <Policies>
        <TimeBasedTriggeringPolicy interval="1"/>
    </Policies>
    <DefaultRolloverStrategy max="30"/>
</RollingFile>
```

`RollingFile` 은 조건에 따라 파일을 교체합니다. 위 설정은 하루 단위로 교체하고 압축하며 30일분을 보관합니다.

다만 컨테이너 환경에서는 파일이 컨테이너와 함께 사라지므로, 볼륨을 연결하거나 로그 수집 시스템으로 전송하는 구성이 필요합니다.

### 4.3 환경별 레벨 분리

현재 설정 파일 하나가 개발과 운영에 모두 사용됩니다. 운영 환경에서 DEBUG 로그를 켜면 디스크와 성능에 부담이 되므로 분리하는 것이 일반적입니다.

Log4j2 는 시스템 프로퍼티를 설정 파일에서 참조할 수 있습니다.

```xml
<Root level="${sys:log.level:-INFO}">
```

`-Dlog.level=DEBUG` 로 실행하면 DEBUG 가, 지정하지 않으면 INFO 가 적용됩니다.

### 4.4 [TEST] 접두사 제거

패턴의 `[TEST]` 접두사는 운영 로그에도 그대로 출력됩니다. 테스트 전용 설정이 필요하다면 `src/test/resources/log4j2.xml` 을 따로 두는 것이 표준적인 방법입니다. 테스트 실행 시에는 테스트 클래스패스가 우선하므로 그 파일이 사용됩니다.

---

## 5. Log4Shell 취약점에 관하여

2021년 Log4j2 에서 원격 코드 실행 취약점(CVE-2021-44228, 통칭 Log4Shell)이 발견되었습니다. 로그 메시지 안의 `${jndi:ldap://...}` 형태 문자열을 Log4j2 가 해석하여 외부 서버의 코드를 실행하는 문제였습니다.

영향을 받는 버전은 2.0-beta9 부터 2.14.1 까지이며, 2.15.0 에서 기본 동작이 변경되고 2.17.1 에서 관련 문제가 정리되었습니다.

이 프로젝트는 2.25.2 를 사용하므로 해당 취약점의 영향 범위 밖입니다.

이 사례가 남긴 교훈은 사용자 입력을 로그에 남길 때 그 내용이 해석될 가능성을 고려해야 한다는 점입니다. 이 프로젝트는 게시글 제목과 내용을 로그에 출력하므로, 로깅 라이브러리의 보안 공지를 확인하고 버전을 유지하는 것이 필요합니다.

---

## 6. 관련 문서

- [[Lombok]] — `@Log4j2` 어노테이션
- [[MyBatis]] — SQL 로그 설정
- [[Tech-Stack-Overview]] — 로깅 의존성 구성
- [[Docker-and-Tomcat-Deployment]] — 컨테이너 로그 확인
