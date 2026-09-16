# HikariCP 와 데이터소스

이 문서는 커넥션 풀의 필요성과 HikariCP 7.0.2 의 설정값을 설명합니다.

---

## 1. 커넥션 풀이 필요한 이유

데이터베이스 연결을 맺는 과정은 다음 단계를 거칩니다.

1. TCP 연결 수립 (3-way handshake)
2. 데이터베이스 인증 (아이디와 비밀번호 검증)
3. 세션 초기화 (문자셋, 타임존, 격리 수준 설정)

이 과정은 네트워크 왕복을 여러 번 포함하므로 수십에서 수백 밀리초가 걸립니다. 요청마다 연결을 새로 맺으면 실제 쿼리 실행 시간보다 연결 시간이 더 길어집니다.

커넥션 풀은 연결을 미리 만들어 보관하고, 요청이 오면 그중 하나를 빌려주고 사용이 끝나면 돌려받는 구조입니다.

```
[커넥션 풀]
  연결1 (유휴)   ← 요청 A 가 빌려감
  연결2 (유휴)
  연결3 (사용 중)
  ...
```

연결을 "닫는다"(`connection.close()`)는 호출이 실제로는 풀에 반납하는 동작이 됩니다. 물리적 연결은 유지되므로 다음 요청이 즉시 사용할 수 있습니다.

---

## 2. 설정

`src/main/webapp/WEB-INF/spring/root-context.xml`:

```xml
<bean id="hikariConfig" class="com.zaxxer.hikari.HikariConfig">
    <property name="driverClassName" value="com.mysql.cj.jdbc.Driver" />
    <property name="jdbcUrl"
        value="${DB_URL:jdbc:mysql://localhost:3306/dcdb?serverTimezone=Asia/Seoul&amp;characterEncoding=UTF-8&amp;useUnicode=true}" />
    <property name="username" value="${DB_USERNAME:dcdb}" />
    <property name="password" value="${DB_PASSWORD:1234}" />
    <property name="connectionTimeout" value="30000" />
    <property name="minimumIdle" value="2" />
    <property name="maximumPoolSize" value="10" />
    <property name="connectionInitSql" value="SET time_zone = '+09:00'" />
</bean>

<bean id="dataSource"
      class="com.zaxxer.hikari.HikariDataSource"
      destroy-method="close">
    <constructor-arg ref="hikariConfig" />
</bean>
```

설정 객체(`HikariConfig`)와 데이터소스(`HikariDataSource`)를 분리하는 것이 HikariCP 의 권장 방식입니다. 설정을 먼저 완성한 뒤 데이터소스를 만들면, 데이터소스가 생성된 이후에 설정이 변경되는 상황을 막을 수 있습니다.

`destroy-method="close"` 는 스프링 컨텍스트가 종료될 때 `close()` 를 호출하라는 지시입니다. 이 호출이 풀이 보유한 물리적 연결을 모두 닫습니다. 이 설정이 없으면 애플리케이션을 재배포할 때마다 연결이 남아 데이터베이스의 최대 연결 수를 소진하게 됩니다.

---

## 3. 설정값의 의미

### 3.1 driverClassName

```xml
<property name="driverClassName" value="com.mysql.cj.jdbc.Driver" />
```

MySQL Connector/J 8.0 이상의 드라이버 클래스 이름입니다. 그 이전 버전은 `com.mysql.jdbc.Driver` 였습니다.

JDBC 4.0 이상에서는 드라이버가 자동으로 등록되므로 이 속성을 생략해도 동작하는 경우가 많습니다. 명시하면 드라이버를 찾지 못했을 때 오류가 시작 시점에 드러납니다.

### 3.2 jdbcUrl

```
jdbc:mysql://localhost:3306/dcdb?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true
```

| 구성 요소 | 값 | 의미 |
| :--- | :--- | :--- |
| 프로토콜 | `jdbc:mysql://` | MySQL JDBC 연결 |
| 호스트와 포트 | `localhost:3306` | 서버 주소 |
| 데이터베이스 이름 | `dcdb` | 접속할 스키마 |
| `serverTimezone` | `Asia/Seoul` | 서버 타임존 |
| `characterEncoding` | `UTF-8` | 문자 인코딩 |
| `useUnicode` | `true` | 유니코드 사용 |

`serverTimezone` 을 지정하지 않으면 MySQL 8 과 Connector/J 의 조합에서 다음 오류가 발생하는 경우가 있습니다.

```
java.sql.SQLException: The server time zone value 'KST' is unrecognized
or represents more than one time zone.
```

MySQL 서버가 보고하는 타임존 약어를 드라이버가 해석하지 못해 발생하며, URL 에 명시적으로 지정하면 해결됩니다.

`characterEncoding=UTF-8` 과 `useUnicode=true` 는 한글 데이터가 깨지지 않도록 보장합니다. 데이터베이스와 테이블의 문자셋도 함께 UTF-8 계열이어야 합니다. MySQL 에서는 이모지까지 저장하려면 `utf8mb4` 를 사용해야 합니다.

### 3.3 타임존 관련 설정 두 가지

```xml
<property name="connectionInitSql" value="SET time_zone = '+09:00'" />
```

`connectionInitSql` 은 풀이 새 연결을 만들 때마다 실행하는 SQL 입니다. 이 설정은 MySQL 세션의 타임존을 한국 시간(UTC+9)으로 고정합니다.

URL 의 `serverTimezone` 과 역할이 다릅니다.

| 설정 | 적용 대상 | 효과 |
| :--- | :--- | :--- |
| `serverTimezone=Asia/Seoul` | JDBC 드라이버 | 드라이버가 시간 값을 변환할 때 사용하는 기준 |
| `SET time_zone = '+09:00'` | MySQL 세션 | `NOW()` 등 서버 함수가 반환하는 시각 |

두 설정이 모두 필요한 이유는 시각이 결정되는 지점이 두 곳이기 때문입니다. `schema.sql` 의 `regdate TIMESTAMP DEFAULT NOW()` 는 서버가 시각을 결정하므로 세션 타임존을 따르고, 자바의 `LocalDateTime` 과 데이터베이스 값을 변환하는 것은 드라이버가 담당합니다.

`Dockerfile` 에도 같은 목적의 설정이 있습니다.

```dockerfile
ENV TZ=Asia/Seoul
ENV CATALINA_OPTS="... -Duser.timezone=Asia/Seoul"
```

컨테이너의 시스템 타임존과 JVM 의 기본 타임존을 함께 지정합니다. 세 곳(컨테이너, JVM, 데이터베이스 세션)이 모두 일치해야 화면에 표시되는 시각이 어긋나지 않습니다.

### 3.4 풀 크기 설정

```xml
<property name="minimumIdle" value="2" />
<property name="maximumPoolSize" value="10" />
```

| 속성 | 값 | 의미 |
| :--- | :--- | :--- |
| `minimumIdle` | 2 | 유휴 상태로 유지할 최소 연결 수 |
| `maximumPoolSize` | 10 | 풀이 보유할 수 있는 최대 연결 수 |

**`maximumPoolSize` 를 무작정 키우면 안 되는 이유**: 데이터베이스가 동시에 처리할 수 있는 쿼리 수는 CPU 코어 수와 디스크 성능에 의해 제한됩니다. 연결 수를 늘려도 동시 실행 능력은 늘지 않고, 컨텍스트 전환 비용만 증가하여 전체 처리량이 떨어집니다.

HikariCP 문서는 `코어 수 × 2 + 디스크 수` 를 출발점으로 제시합니다. 4코어 서버라면 10 전후가 적절합니다.

또한 MySQL 서버의 `max_connections` 설정을 초과하면 연결 획득이 실패합니다. 여러 애플리케이션 인스턴스가 같은 데이터베이스를 사용한다면 (인스턴스 수 × `maximumPoolSize`)가 그 한도 안에 들어와야 합니다.

`minimumIdle` 을 `maximumPoolSize` 와 같게 설정하는 방식도 있습니다. 풀 크기를 고정하면 연결 생성과 제거가 일어나지 않아 응답 시간이 일정해집니다. HikariCP 문서는 이 방식을 권장합니다.

### 3.5 connectionTimeout

```xml
<property name="connectionTimeout" value="30000" />
```

풀에서 연결을 얻기까지 기다리는 최대 시간(밀리초)입니다. 30초 안에 사용 가능한 연결이 나오지 않으면 예외가 발생합니다.

```
java.sql.SQLTransientConnectionException:
  HikariPool-1 - Connection is not available, request timed out after 30000ms.
```

이 예외가 반복된다면 원인은 대개 다음 중 하나입니다.

- 풀 크기가 동시 요청 수에 비해 작습니다.
- 연결이 반납되지 않고 새어 나가고 있습니다(connection leak).
- 특정 쿼리가 오래 걸려 연결을 점유하고 있습니다.

MyBatis-Spring 을 사용하면 연결 반납이 자동으로 처리되므로 두 번째 원인은 발생하기 어렵습니다. 다만 `@Transactional` 메서드 안에서 외부 API 호출처럼 오래 걸리는 작업을 수행하면 그동안 연결이 점유됩니다.

30초는 기본값과 같으며 대기 시간으로는 긴 편입니다. 사용자가 30초를 기다리는 것보다 빨리 오류를 받는 편이 나은 경우가 많으므로, 서비스 성격에 따라 낮추는 것을 검토할 수 있습니다.

---

## 4. 설정하지 않은 값

다음 속성들은 명시되어 있지 않으므로 HikariCP 의 기본값이 적용됩니다.

| 속성 | 기본값 | 의미 |
| :--- | :--- | :--- |
| `idleTimeout` | 600000 (10분) | 유휴 연결을 제거하기까지의 시간 |
| `maxLifetime` | 1800000 (30분) | 연결의 최대 수명 |
| `validationTimeout` | 5000 (5초) | 연결 유효성 검사의 제한 시간 |
| `leakDetectionThreshold` | 0 (비활성) | 이 시간을 넘겨 반납되지 않은 연결을 경고 |

**`maxLifetime` 이 중요한 이유**: MySQL 서버에는 `wait_timeout` 설정이 있어서, 일정 시간 사용되지 않은 연결을 서버 쪽에서 끊습니다. 풀은 그 사실을 모르므로 이미 끊긴 연결을 빌려주게 되고, 그 연결로 쿼리를 실행하면 통신 오류가 발생합니다.

`maxLifetime` 을 MySQL 의 `wait_timeout` 보다 짧게 설정하면 풀이 먼저 연결을 교체하므로 이 상황을 피할 수 있습니다. HikariCP 문서는 몇 초 정도의 여유를 두라고 안내합니다.

**`leakDetectionThreshold` 의 활용**: 값을 설정하면(예: 60000) 그 시간 동안 반납되지 않은 연결에 대해 스택 트레이스를 로그로 남깁니다. 연결 누수를 의심할 때 원인 코드를 찾는 데 유용합니다. 다만 추적 비용이 있으므로 운영 환경에서 상시 활성화하지는 않습니다.

---

## 5. 환경 변수 기반 설정

```xml
<property name="jdbcUrl" value="${DB_URL:jdbc:mysql://localhost:3306/dcdb?...}" />
<property name="username" value="${DB_USERNAME:dcdb}" />
<property name="password" value="${DB_PASSWORD:1234}" />
```

`${변수명:기본값}` 형식이며, 환경 변수나 시스템 프로퍼티에 해당 이름이 있으면 그 값을, 없으면 콜론 뒤의 기본값을 씁니다. 이 치환은 `root-context.xml` 상단의 다음 선언으로 활성화됩니다.

```xml
<context:property-placeholder />
```

이 구조 덕분에 로컬 개발에서는 설정 없이 기본값으로 동작하고, 배포 환경에서는 환경 변수만 지정하면 됩니다.

**보안상의 주의**: 기본값에 실제 비밀번호(`1234`)가 소스 코드에 적혀 있습니다. 로컬 개발용 값이라 하더라도 공개 저장소에 비밀번호 형태의 문자열을 남기는 것은 권장되지 않습니다. 기본값을 두지 않고 환경 변수가 없으면 시작이 실패하도록 구성하면, 설정 누락을 배포 시점에 발견할 수 있습니다.

---

## 6. 데이터소스를 사용하는 곳

```xml
<!-- MyBatis -->
<bean class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource" />
    ...
</bean>

<!-- 트랜잭션 관리자 -->
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource" />
</bean>

<!-- 스키마 초기화 -->
<jdbc:initialize-database data-source="dataSource" ignore-failures="ALL">
    <jdbc:script location="classpath:db/schema.sql" />
</jdbc:initialize-database>
```

`security-context.xml` 에서도 참조합니다.

```xml
<security:remember-me data-source-ref="dataSource" token-validity-seconds="604800" />
```

네 곳이 모두 같은 `dataSource` 빈을 가리킵니다. 특히 `SqlSessionFactoryBean` 과 `DataSourceTransactionManager` 가 같은 데이터소스를 참조하는 것이 트랜잭션 동작의 전제 조건입니다. 서로 다른 데이터소스를 지정하면 트랜잭션 관리자가 시작한 트랜잭션과 MyBatis 가 SQL 을 실행하는 연결이 달라져 롤백이 적용되지 않습니다.

`security-context.xml` 이 `dataSource` 를 참조할 수 있는 것은 두 파일이 모두 루트 컨텍스트에 로드되기 때문입니다. `web.xml` 의 `contextConfigLocation` 에 두 파일이 함께 지정되어 있습니다.

---

## 7. 연결 확인 테스트

`src/test/java/org/zerock/db/DBTests.java`:

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
@Log4j2
class DBTests {

	@Autowired
	private DataSource dataSource;

	@Test
	void testConnection() {
		assertNotNull(dataSource);
		log.info("✅ HikariCP DataSource 연결 성공");
		log.info("Datasource 클래스: {}", dataSource.getClass().getName());
	}
}
```

이 테스트는 `DataSource` 빈이 주입되었는지만 확인하며 실제 데이터베이스 연결을 시도하지는 않습니다. 로그 메시지가 "연결 성공"이라고 적혀 있으나, 검증하는 내용은 빈의 존재입니다.

실제 연결을 확인하려면 커넥션을 얻어 보아야 합니다.

```java
@Test
void testConnection() throws SQLException {
    try (Connection con = dataSource.getConnection()) {
        assertNotNull(con);
        log.info("연결 성공: {}", con.getMetaData().getURL());
    }
}
```

try-with-resources 로 감싸면 블록을 벗어날 때 `close()` 가 호출되어 연결이 풀에 반납됩니다.

---

## 8. 관련 문서

- [[MyBatis]] — 데이터소스를 사용하는 SQL 실행
- [[Transaction-Management]] — 트랜잭션 관리자
- [[Database-Schema]] — 테이블 구조
- [[Docker-and-Tomcat-Deployment]] — 배포 환경의 환경 변수
- [[Troubleshooting]] — 연결 관련 오류
