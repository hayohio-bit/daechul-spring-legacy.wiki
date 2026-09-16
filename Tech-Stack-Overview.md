# 기술 스택 총람

이 문서는 `pom.xml` 에 선언된 모든 의존성과 플러그인을 정리합니다. 버전 값은 `pom.xml` 의 `<properties>` 블록에서 직접 읽은 값이며, 각 버전이 Maven Central 저장소에 실제로 게시되어 있는지 2026년 9월에 HTTP 응답 코드로 확인했습니다.

---

## 1. 버전 속성 정의

`pom.xml` 은 버전을 개별 의존성마다 적지 않고 `<properties>` 블록에 모아 두고, 각 `<dependency>` 에서 `${속성명}` 으로 참조합니다. 이 방식을 쓰면 버전을 올릴 때 한 곳만 고치면 됩니다.

```xml
<properties>
    <java.version>21</java.version>
    <spring.version>6.2.14</spring.version>
    <spring-security.version>6.2.5</spring-security.version>
    <lombok.version>1.18.34</lombok.version>
    <log4j2.version>2.25.2</log4j2.version>
    <hikari.version>7.0.2</hikari.version>
    <mysql.version>9.4.0</mysql.version>
    <h2.version>2.3.232</h2.version>
    <mybatis.version>3.5.19</mybatis.version>
    <mybatis-spring.version>3.0.4</mybatis-spring.version>
    <jackson.version>2.20.0</jackson.version>
    <aspectj.version>1.9.24</aspectj.version>
    <junit.version>6.0.1</junit.version>
    <jakarta.servlet.version>6.0.0</jakarta.servlet.version>
    <jstl.version>3.0.1</jstl.version>
</properties>
```

`h2.version` 속성은 정의되어 있지만 해당 의존성 블록이 주석으로 비활성화되어 있으므로 빌드에 반영되지 않습니다. `pom.xml` 안에 "H2 Database (테스트용) 추가 - 미사용" 이라는 주석이 그 사실을 명시하고 있습니다.

---

## 2. Spring Framework (6.2.14)

Spring Framework 는 자바 애플리케이션의 객체 생성과 연결을 대신 관리하는 프레임워크입니다. 이 프로젝트는 Spring Boot 를 쓰지 않으므로 필요한 모듈을 하나씩 직접 선언합니다.

| 아티팩트 | 역할 | 이 프로젝트에서 쓰이는 곳 |
| :--- | :--- | :--- |
| `spring-core` | 유틸리티와 리소스 추상화 등 다른 모듈의 기반 | 모든 모듈이 의존 |
| `spring-beans` | 빈(Bean) 정의 읽기와 인스턴스 생성 | `root-context.xml` 의 `<bean>` 선언 |
| `spring-context` | 애플리케이션 컨텍스트, 컴포넌트 스캔, 어노테이션 처리 | `<context:component-scan>` |
| `spring-web` | 웹 환경의 공통 기반, `ContextLoaderListener`, 필터 | `web.xml` 의 리스너와 인코딩 필터 |
| `spring-webmvc` | DispatcherServlet 과 MVC 구성 요소 | `web.xml` 의 `appServlet`, `servlet-context.xml` |
| `spring-jdbc` | `DataSource` 기반 트랜잭션 관리자와 SQL 스크립트 실행 | `DataSourceTransactionManager`, `<jdbc:initialize-database>` |
| `spring-tx` | 트랜잭션 추상화와 `@Transactional` 처리 | `<tx:annotation-driven>` |
| `spring-aop` | 관점 지향 프로그래밍 프록시 생성 | `<aop:aspectj-autoproxy>` |
| `spring-test` | 테스트에서 스프링 컨텍스트를 띄우는 지원 (scope 는 `test`) | `src/test/java` 전체 |

자세한 내용은 [[Spring-Framework-Core]] 와 [[Spring-Web-MVC]] 를 참고하시기 바랍니다.

---

## 3. Spring Security (6.2.5)

| 아티팩트 | 역할 |
| :--- | :--- |
| `spring-security-web` | 서블릿 필터 기반 보안 필터 체인 |
| `spring-security-config` | XML 및 자바 설정 파싱 |
| `spring-security-taglibs` | JSP 에서 인증 상태를 확인하는 `<sec:*>` 태그 |

`spring-security-taglibs` 의존성에는 `<exclusions>` 가 붙어 있습니다.

```xml
<exclusions>
    <exclusion>
        <groupId>javax.servlet</groupId>
        <artifactId>javax.servlet-api</artifactId>
    </exclusion>
    <exclusion>
        <groupId>javax.servlet.jsp</groupId>
        <artifactId>javax.servlet.jsp-api</artifactId>
    </exclusion>
</exclusions>
```

이 배제 설정이 필요한 이유는 다음과 같습니다. 이 프로젝트는 Jakarta EE 9 이후의 `jakarta.servlet` 네임스페이스를 사용하는데, `spring-security-taglibs` 가 구 네임스페이스인 `javax.servlet` API 를 함께 끌어오면 두 API 가 클래스패스에 동시에 존재하게 됩니다. 그 상태에서는 실행 시점에 어느 쪽 클래스가 로드될지 확정할 수 없으므로 `NoClassDefFoundError` 나 `ClassCastException` 이 발생할 수 있습니다. `<exclusion>` 은 특정 의존성이 다시 끌어오는 하위 의존성을 빌드 경로에서 제외하는 설정입니다. 자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

Spring Security 의 동작은 [[Spring-Security]] 에서 다룹니다.

---

## 4. Jakarta EE

| 아티팩트 | 버전 | scope | 설명 |
| :--- | :--- | :--- | :--- |
| `jakarta.servlet:jakarta.servlet-api` | 6.0.0 | `provided` | 서블릿 API. 톰캣이 제공하므로 WAR 에 포함하지 않음 |
| `jakarta.servlet.jsp:jakarta.servlet.jsp-api` | 3.1.1 | `provided` | JSP API. 톰캣이 제공 |
| `jakarta.servlet.jsp.jstl:jakarta.servlet.jsp.jstl-api` | 3.0.0 | (기본 `compile`) | JSTL 인터페이스 정의 |
| `org.glassfish.web:jakarta.servlet.jsp.jstl` | 3.0.1 | (기본 `compile`) | JSTL 구현체 |

`provided` 스코프는 컴파일할 때에는 클래스패스에 포함하지만 최종 산출물(WAR)에는 넣지 않는다는 의미입니다. 서블릿 API 를 WAR 에 함께 넣으면 톰캣이 제공하는 같은 API 와 충돌하므로 반드시 `provided` 를 사용합니다.

JSTL 은 인터페이스(`*-api`)와 구현체가 분리되어 있으므로 두 개를 모두 선언해야 합니다. 자세한 내용은 [[JSP-and-JSTL]] 을 참고하시기 바랍니다.

---

## 5. 영속성 계층

| 아티팩트 | 버전 | 설명 |
| :--- | :--- | :--- |
| `com.zaxxer:HikariCP` | 7.0.2 | JDBC 커넥션 풀 구현체 |
| `com.mysql:mysql-connector-j` | 9.4.0 | MySQL JDBC 드라이버 |
| `org.mybatis:mybatis` | 3.5.19 | SQL 매퍼 프레임워크 본체 |
| `org.mybatis:mybatis-spring` | 3.0.4 | MyBatis 를 스프링 빈으로 등록하고 트랜잭션과 연동 |

`mysql-connector-j` 의 그룹 ID 가 `com.mysql` 이라는 점에 유의해야 합니다. 과거 버전은 `mysql:mysql-connector-java` 라는 좌표를 사용했으나 MySQL Connector/J 8.0.31 부터 `com.mysql:mysql-connector-j` 로 변경되었습니다. 오래된 예제를 참고할 때 이 차이 때문에 의존성을 찾지 못하는 경우가 있습니다.

세부 내용은 [[MyBatis]] 와 [[HikariCP-and-DataSource]] 에 있습니다.

---

## 6. JSON 처리 (Jackson 2.20.0)

| 아티팩트 | 설명 |
| :--- | :--- |
| `jackson-core` | JSON 토큰 단위 읽기와 쓰기 |
| `jackson-databind` | 자바 객체와 JSON 사이의 변환 |
| `jackson-datatype-jsr310` | `LocalDateTime` 등 `java.time` 타입의 직렬화 지원 |

`jackson-datatype-jsr310` 이 없으면 `ReplyDTO` 의 `LocalDateTime` 필드를 JSON 으로 변환할 때 예외가 발생하거나 의도하지 않은 형태로 출력됩니다. 자세한 내용은 [[Jackson-JSON]] 에 있습니다.

---

## 7. AspectJ (1.9.24)

| 아티팩트 | scope | 설명 |
| :--- | :--- | :--- |
| `aspectjweaver` | `runtime` | 포인트컷 표현식 해석과 위빙 |
| `aspectjrt` | (기본 `compile`) | AspectJ 런타임 |

Spring AOP 는 포인트컷 표현식을 해석할 때 AspectJ 의 파서를 사용합니다. 프록시 생성 자체는 스프링이 담당하므로 AspectJ 의 컴파일 타임 위빙을 쓰지 않더라도 표현식 해석을 위해 `aspectjweaver` 가 필요합니다. 자세한 내용은 [[Spring-AOP]] 에 있습니다.

---

## 8. 로깅 (Log4j2 2.25.2)

| 아티팩트 | 설명 |
| :--- | :--- |
| `log4j-api` | 로깅 호출 인터페이스 |
| `log4j-core` | 실제 로그를 출력하는 구현체 |
| `log4j-slf4j-impl` | SLF4J 호출을 Log4j2 로 전달하는 연결 계층 |

스프링 내부는 SLF4J 라는 로깅 파사드(여러 로깅 구현체 앞에 놓이는 공통 인터페이스)를 사용합니다. `log4j-slf4j-impl` 이 그 호출을 Log4j2 로 넘겨 주므로, 애플리케이션 코드와 스프링 내부 로그가 같은 설정(`log4j2.xml`)으로 제어됩니다. 자세한 내용은 [[Logging-Log4j2]] 에 있습니다.

---

## 9. Lombok (1.18.34)

`provided` 스코프로 선언되어 있습니다. Lombok 은 컴파일 시점에 코드를 생성하고 나면 실행 시점에는 필요하지 않기 때문입니다.

커밋 이력에는 Lombok 버전을 내린 기록(`chore: downgrade lombok version to 1.18.34 in pom.xml`)과 어노테이션 프로세서 경로를 명시적으로 설정한 기록(`chore: configure lombok annotation processor path in maven compiler plugin`)이 남아 있습니다. 두 조치 모두 Java 21 과 Lombok 의 호환 문제를 다루기 위한 것입니다. 자세한 내용은 [[Lombok]] 에 있습니다.

---

## 10. 테스트 (JUnit Jupiter 6.0.1)

| 아티팩트 | scope | 설명 |
| :--- | :--- | :--- |
| `junit-jupiter-api` | `test` | `@Test`, `@DisplayName` 등 테스트 작성용 API |
| `junit-jupiter-engine` | `test` | 테스트를 실제로 실행하는 엔진 |

`org.junit.jupiter` 그룹의 6.0.1 버전이 Maven Central 에 게시되어 있음을 확인했습니다. 프로젝트는 `@ExtendWith(SpringExtension.class)` 를 사용하여 스프링 컨텍스트를 테스트에 결합합니다. 자세한 내용은 [[Testing-JUnit-Spring-Test]] 에 있습니다.

---

## 11. 빌드 플러그인

| 플러그인 | 버전 | 설정 내용 |
| :--- | :--- | :--- |
| `maven-compiler-plugin` | 3.13.0 | `release` 21, `-parameters` 컴파일 인자, Lombok 어노테이션 프로세서 경로 |
| `maven-war-plugin` | 3.4.0 | `failOnMissingWebXml=false`, `warSourceDirectory=src/main/webapp` |
| `maven-resources-plugin` | 3.3.1 | 리소스 인코딩 UTF-8 |
| `maven-surefire-plugin` | 3.2.5 | 테스트 실행 |

`<finalName>dc-sf-spring</finalName>` 설정 때문에 빌드 산출물의 이름은 `target/dc-sf-spring.war` 로 고정됩니다. `Dockerfile` 이 이 경로를 그대로 참조하므로 `finalName` 을 바꾸면 `Dockerfile` 도 함께 고쳐야 합니다.

자세한 내용은 [[Maven-Build]] 에 있습니다.

---

## 12. 버전 실존 확인 결과

아래 좌표는 Maven Central(`repo1.maven.org`)에서 HTTP 200 응답을 확인한 것입니다.

| 좌표 | 버전 |
| :--- | :--- |
| `org.junit.jupiter:junit-jupiter-api` | 6.0.1 |
| `org.springframework:spring-webmvc` | 6.2.14 |
| `org.springframework.security:spring-security-web` | 6.2.5 |
| `com.zaxxer:HikariCP` | 7.0.2 |
| `com.mysql:mysql-connector-j` | 9.4.0 |
| `org.mybatis:mybatis` | 3.5.19 |
| `org.mybatis:mybatis-spring` | 3.0.4 |
| `com.fasterxml.jackson.core:jackson-databind` | 2.20.0 |
| `org.apache.logging.log4j:log4j-core` | 2.25.2 |
| `org.aspectj:aspectjweaver` | 1.9.24 |
| `org.projectlombok:lombok` | 1.18.34 |
