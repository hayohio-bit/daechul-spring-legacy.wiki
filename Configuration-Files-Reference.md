# 설정 파일 참조

이 문서는 이 프로젝트의 설정 파일 전체를 한 곳에 모아 항목별로 해설합니다.

---

## 설정 파일 목록

| 파일 | 위치 | 읽는 주체 | 역할 |
| :--- | :--- | :--- | :--- |
| `pom.xml` | 루트 | Maven | 의존성과 빌드 설정 |
| `Dockerfile` | 루트 | Docker | 이미지 빌드 |
| `web.xml` | `src/main/webapp/WEB-INF/` | 톰캣 | 리스너·필터·서블릿 등록 |
| `context.xml` | `src/main/webapp/META-INF/` | 톰캣 | TLD 스캔 억제 |
| `root-context.xml` | `src/main/webapp/WEB-INF/spring/` | `ContextLoaderListener` | 데이터·서비스 계층 빈 |
| `security-context.xml` | `src/main/webapp/WEB-INF/spring/` | `ContextLoaderListener` | 보안 설정 |
| `servlet-context.xml` | `src/main/webapp/WEB-INF/spring/` | `DispatcherServlet` | 웹 계층 빈 |
| `mybatis-config.xml` | `src/main/resources/` | MyBatis | 타입 별칭 |
| `log4j2.xml` | `src/main/resources/` | Log4j2 | 로그 출력 |
| `schema.sql` | `src/main/resources/db/` | Spring JDBC | 테이블 생성 |

---

## 1. web.xml

`src/main/webapp/WEB-INF/web.xml`

### 1.1 스키마 선언

```xml
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="https://jakarta.ee/xml/ns/jakartaee"
	xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
	id="WebApp_ID" version="6.0">

	<display-name>DCProject Spring Legacy Migration</display-name>
```

네임스페이스가 `jakarta.ee` 이고 버전이 6.0 입니다. 구 버전은 `http://xmlns.jcp.org/xml/ns/javaee` 를 사용했습니다. 이 값이 잘못되면 톰캣이 파일을 파싱하지 못해 배포 자체가 실패합니다.

### 1.2 루트 컨텍스트 로더

```xml
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>

<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
        /WEB-INF/spring/root-context.xml
        /WEB-INF/spring/security-context.xml
    </param-value>
</context-param>
```

`ContextLoaderListener` 는 웹 애플리케이션이 시작될 때 루트 스프링 컨텍스트를 만듭니다. 어느 파일을 읽을지는 `contextConfigLocation` 이라는 이름의 컨텍스트 파라미터로 지정합니다. 파라미터 이름은 고정되어 있으므로 바꿀 수 없습니다.

두 파일이 하나의 컨텍스트로 합쳐지므로, `security-context.xml` 이 `root-context.xml` 의 `dataSource` 빈을 참조할 수 있습니다.

```xml
<security:remember-me data-source-ref="dataSource" token-validity-seconds="604800" />
```

보안 설정이 루트 컨텍스트에 있어야 하는 이유는 필터가 `DispatcherServlet` 보다 먼저 초기화되기 때문입니다. 서블릿 컨텍스트에 두면 `DelegatingFilterProxy` 가 빈을 찾지 못합니다.

### 1.3 문자 인코딩 필터

```xml
<filter>
    <filter-name>characterEncodingFilter</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
    <init-param>
        <param-name>forceEncoding</param-name>
        <param-value>true</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>characterEncodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

요청 본문의 인코딩을 UTF-8 로 설정합니다. `forceEncoding=true` 는 요청에 인코딩이 명시되어 있어도 덮어쓰고, 응답 인코딩도 함께 설정합니다.

이 필터가 보안 필터보다 먼저 선언된 것이 중요합니다. 인코딩 설정은 요청 본문을 처음 읽기 전에 이루어져야 하며, 보안 필터가 로그인 폼의 값을 읽기 전에 적용되어야 합니다.

### 1.4 보안 필터 연결

```xml
<filter>
    <filter-name>springSecurityFilterChain</filter-name>
    <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
</filter>
<filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

`DelegatingFilterProxy` 는 톰캣이 만드는 얇은 필터이며, 실제 처리를 스프링 컨텍스트의 빈에 위임합니다. 찾는 빈의 이름은 `filter-name` 값과 같습니다.

`springSecurityFilterChain` 이라는 이름은 Spring Security 의 XML 설정이 등록하는 빈 이름이므로 바꿀 수 없습니다.

### 1.5 DispatcherServlet

```xml
<servlet>
    <servlet-name>appServlet</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/spring/servlet-context.xml</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
    <multipart-config>
      <max-file-size>20971520</max-file-size>
      <max-request-size>41943040</max-request-size>
      <file-size-threshold>20971520</file-size-threshold>
    </multipart-config>
</servlet>
<servlet-mapping>
    <servlet-name>appServlet</servlet-name>
    <url-pattern>/</url-pattern>
</servlet-mapping>
```

| 항목 | 설명 |
| :--- | :--- |
| `contextConfigLocation` | 자식 컨텍스트를 만들 설정 파일 |
| `load-on-startup=1` | 애플리케이션 시작 시점에 초기화 |
| `url-pattern=/` | 다른 서블릿이 처리하지 않는 모든 요청 |
| `multipart-config` | 파일 업로드 크기 제한 |

`url-pattern` 이 `/` 인 것과 `/*` 인 것의 차이는 [[Spring-Web-MVC]] 에서 설명합니다. `/*` 를 쓰면 JSP 포워드까지 가로채 무한 루프가 발생합니다.

### 1.6 welcome-file-list

```xml
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

`src/main/webapp` 에 `index.jsp` 가 없으므로 이 설정은 사용되지 않습니다. 루트 경로는 `CommonController.index()` 가 처리합니다.

---

## 2. root-context.xml

`src/main/webapp/WEB-INF/spring/root-context.xml`

### 2.1 네임스페이스 선언

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xmlns:mybatis-spring="http://mybatis.org/schema/mybatis-spring"
	xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xmlns:jdbc="http://www.springframework.org/schema/jdbc"
	xsi:schemaLocation="... ">
```

사용할 태그 접두사마다 네임스페이스와 스키마 위치를 선언해야 합니다. 선언을 빠뜨리면 해당 태그를 인식하지 못해 컨텍스트 생성이 실패합니다.

`schemaLocation` 에 버전 번호 없는 URL(`spring-beans.xsd`)을 쓰면 클래스패스에 있는 스프링 버전의 스키마가 사용됩니다. 버전을 올릴 때 이 값을 고칠 필요가 없습니다.

### 2.2 프로퍼티 플레이스홀더

```xml
<context:property-placeholder />
```

XML 안의 `${...}` 표기를 시스템 프로퍼티와 환경 변수로 치환합니다. `location` 속성이 없으므로 외부 프로퍼티 파일은 사용하지 않습니다.

### 2.3 컴포넌트 스캔

```xml
<context:component-scan
    base-package="org.zerock.service,org.zerock.security,org.zerock.aop" />
```

세 패키지의 스테레오타입 어노테이션(`@Service` 등)이 붙은 클래스를 빈으로 등록합니다.

`org.zerock.aop` 는 저장소에 존재하지 않는 패키지입니다. 스캔 대상이 없어도 오류는 발생하지 않습니다.

`org.zerock.controller` 가 포함되지 않은 것이 중요합니다. 컨트롤러는 `servlet-context.xml` 이 스캔하므로, 양쪽에서 스캔하면 인스턴스가 두 개 생겨 설정이 한쪽에만 적용됩니다.

### 2.4 Spring Security 6 지원 빈

```xml
<bean id="mvcHandlerMappingIntrospector" class="org.springframework.web.servlet.handler.HandlerMappingIntrospector"/>
<bean id="webSecurityExpressionHandler" class="org.springframework.security.web.access.expression.DefaultWebSecurityExpressionHandler"/>
```

`HandlerMappingIntrospector` 는 요청 URL 이 어느 핸들러에 매핑되는지 조회하는 도구입니다. Spring Security 6 의 XML 설정이 `mvcHandlerMappingIntrospector` 라는 이름의 빈을 요구합니다. 빈 이름이 정확히 일치해야 합니다.

### 2.5 데이터소스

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

각 설정값의 의미는 [[HikariCP-and-DataSource]] 에 정리되어 있습니다.

XML 에서 `&` 를 `&amp;` 로 이스케이프한 점에 유의하시기 바랍니다. XML 파서가 `&` 를 엔티티 참조의 시작으로 해석하기 때문입니다.

### 2.6 MyBatis

```xml
<bean class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource" />
    <property name="mapperLocations" value="classpath:/mapper/*.xml" />
    <property name="configLocation" value="classpath:mybatis-config.xml" />
</bean>

<mybatis-spring:scan base-package="org.zerock.mapper" />
```

`SqlSessionFactoryBean` 은 SQL 실행의 기반이 되는 팩토리를 만들고, `<mybatis-spring:scan>` 은 매퍼 인터페이스의 프록시를 생성해 빈으로 등록합니다.

이 빈에는 `id` 가 없습니다. 타입으로만 참조되므로 이름이 필요하지 않습니다.

### 2.7 트랜잭션

```xml
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource" />
</bean>

<tx:annotation-driven transaction-manager="transactionManager" />
```

`SqlSessionFactoryBean` 과 `DataSourceTransactionManager` 가 같은 `dataSource` 를 참조해야 합니다. 서로 다르면 롤백이 적용되지 않습니다. 자세한 내용은 [[Transaction-Management]] 에 있습니다.

### 2.8 스키마 초기화

```xml
<jdbc:initialize-database data-source="dataSource" ignore-failures="ALL">
    <jdbc:script location="classpath:db/schema.sql" />
</jdbc:initialize-database>
```

컨텍스트 시작 시 `schema.sql` 을 실행하고, 발생하는 모든 오류를 무시합니다. 테이블이 이미 존재하는 재실행에서 오류가 나기 때문입니다.

모든 오류를 무시하므로 실제 문제도 함께 감춰진다는 점에 유의해야 합니다. 자세한 내용은 [[Database-Schema]] 에 있습니다.

### 2.9 AOP

```xml
<aop:aspectj-autoproxy />
```

`@Aspect` 어노테이션이 붙은 클래스를 찾아 프록시를 생성합니다. 현재 저장소에는 해당 클래스가 없습니다.

---

## 3. servlet-context.xml

`src/main/webapp/WEB-INF/spring/servlet-context.xml`

```xml
<mvc:annotation-driven />

<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/" />
    <property name="suffix" value=".jsp" />
</bean>

<mvc:resources location="/resources/" mapping="/resources/**" />
<mvc:resources location="/images/" mapping="/images/**" />
<bean id="multipartResolver" class="org.springframework.web.multipart.support.StandardServletMultipartResolver" />

<context:component-scan base-package="org.zerock.controller" />

<security:global-method-security pre-post-annotations="enabled" />
```

| 선언 | 역할 |
| :--- | :--- |
| `<mvc:annotation-driven/>` | 핸들러 매핑·어댑터·메시지 컨버터 등록 |
| `InternalResourceViewResolver` | 뷰 이름을 JSP 경로로 변환 |
| `<mvc:resources>` | 정적 파일 직접 응답 |
| `multipartResolver` | 파일 업로드 처리 |
| `<context:component-scan>` | 컨트롤러 등록 |
| `<security:global-method-security>` | `@PreAuthorize` 활성화 |

`/images/**` 매핑이 선언되어 있으나 `src/main/webapp/images` 디렉터리는 없습니다. 이미지는 `resources/img/` 에 있으며 `/resources/img/...` 로 참조됩니다.

`multipartResolver` 라는 빈 이름은 고정되어 있습니다. `DispatcherServlet` 이 그 이름으로 빈을 찾습니다.

`<security:global-method-security>` 는 Spring Security 공식 문서(6.5 기준)에서 사용 중단으로 표시된 요소이며 `<security:method-security />` 로 대체되었습니다. 자세한 내용은 [[Spring-Security]] 의 "메서드 보안 설정" 절에 있습니다.

메서드 보안 설정이 `root-context.xml` 이 아니라 이 파일에 있어야 하는 이유는, 프록시가 대상 빈이 등록된 컨테이너에서 생성되기 때문입니다. 컨트롤러의 `@PreAuthorize` 를 동작시키려면 컨트롤러와 같은 컨텍스트에 선언해야 합니다.

---

## 4. security-context.xml

`src/main/webapp/WEB-INF/spring/security-context.xml`

```xml
<bean id="bcryptPasswordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />

<security:http request-matcher="ant">
    <security:intercept-url pattern="/resources/**" access="permitAll()" />
    <security:intercept-url pattern="/customLogin" access="permitAll()" />
    <security:intercept-url pattern="/member/join" access="permitAll()" />
    <security:intercept-url pattern="/board/list" access="permitAll()" />
    <security:intercept-url pattern="/board/get" access="permitAll()" />
    <security:intercept-url pattern="/" access="permitAll()" />

    <security:intercept-url pattern="/board/register" access="isAuthenticated()" />
    <security:intercept-url pattern="/board/modify" access="isAuthenticated()" />
    <security:intercept-url pattern="/board/remove" access="isAuthenticated()" />
    <security:intercept-url pattern="/member/update" access="isAuthenticated()" />

    <security:intercept-url pattern="/**" access="permitAll()" />

    <security:form-login login-page="/customLogin" />
    <security:logout logout-url="/customLogout" invalidate-session="true"
                     delete-cookies="remember-me,JSESSION_ID" />

    <security:remember-me data-source-ref="dataSource" token-validity-seconds="604800" />

    <security:csrf disabled="false"/>
</security:http>

<security:authentication-manager>
    <security:authentication-provider user-service-ref="customUserDetailsService">
        <security:password-encoder ref="bcryptPasswordEncoder" />
    </security:authentication-provider>
</security:authentication-manager>
```

`<intercept-url>` 은 위에서부터 순서대로 검사하며 처음 일치하는 규칙을 적용합니다. 순서가 바뀌면 동작이 달라집니다.

마지막의 `/**` = `permitAll()` 은 명시되지 않은 모든 경로를 공개합니다. 새 경로를 추가할 때 규칙을 함께 추가하지 않으면 인증 없이 접근할 수 있게 됩니다.

각 항목의 상세한 설명은 [[Spring-Security]] 에 있습니다.

---

## 5. mybatis-config.xml

`src/main/resources/mybatis-config.xml` 전문:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
	<typeAliases>
		<package name="org.zerock.dto" />
	</typeAliases>
</configuration>
```

`org.zerock.dto` 패키지의 클래스를 짧은 이름으로 참조할 수 있게 합니다. 다만 매퍼 XML 들은 전체 이름을 사용하고 있으므로 이 설정이 활용되지는 않습니다.

데이터소스와 트랜잭션 설정이 없는 것은 정상입니다. `SqlSessionFactoryBean` 의 `dataSource` 속성이 그 역할을 대신합니다.

추가할 만한 설정이 몇 가지 있습니다.

```xml
<settings>
    <!-- board_title 같은 컬럼을 boardTitle 로 자동 매핑 -->
    <setting name="mapUnderscoreToCamelCase" value="true"/>
    <!-- 조회된 컬럼 값이 null 이어도 세터를 호출 -->
    <setting name="callSettersOnNulls" value="true"/>
</settings>
```

`<settings>` 는 `<typeAliases>` 보다 앞에 와야 합니다. DTD 가 요소의 순서를 강제하므로, 순서를 지키지 않으면 파싱 오류가 발생합니다.

---

## 6. log4j2.xml

`src/main/resources/log4j2.xml`

```xml
<Configuration status="WARN">
	<Appenders>
    	<Console name="Console" target="SYSTEM_OUT">
        <PatternLayout pattern="[TEST] %d{HH:mm:ss} [%t] %-5level %c{1.} - %msg%n"/>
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

패턴의 `[TEST]` 접두사는 운영 실행에서도 출력됩니다.

`org.zerock` 이 INFO 레벨이므로 MyBatis 의 SQL 로그(DEBUG)는 출력되지 않습니다. 자세한 내용은 [[Logging-Log4j2]] 에 있습니다.

---

## 7. META-INF/context.xml

`src/main/webapp/META-INF/context.xml`

```xml
<Context>
    <JarScanner>
        <JarScanFilter defaultTldScan="false" defaultPluggabilityScan="false"
                       tldScan="jstl*.jar,jakarta.servlet.jsp.jstl*.jar,spring-webmvc*.jar,spring-security-taglibs*.jar" />
    </JarScanner>
</Context>
```

톰캣이 애플리케이션 시작 시 수행하는 TLD 스캔을 제한하여 시작 시간을 줄입니다.

새 태그 라이브러리를 추가할 때 `tldScan` 목록에 JAR 이름 패턴을 넣지 않으면 taglib URI 를 해석하지 못합니다.

이 파일은 톰캣 전용이며 `WEB-INF` 가 아니라 `META-INF` 에 놓입니다. 자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

---

## 8. 설정 사이의 의존 관계

설정 파일들은 이름 문자열로 서로를 참조합니다. 한쪽을 바꾸면 다른 쪽도 고쳐야 하는 지점을 정리하면 다음과 같습니다.

| 참조하는 쪽 | 참조되는 값 | 정의하는 쪽 | 일치하지 않으면 |
| :--- | :--- | :--- | :--- |
| `web.xml` 의 `filter-name` | `springSecurityFilterChain` | Spring Security XML | 필터가 위임 대상을 찾지 못함 |
| `security-context.xml` 의 `user-service-ref` | `customUserDetailsService` | `@Service("customUserDetailsService")` | 인증 제공자 생성 실패 |
| `security-context.xml` 의 `data-source-ref` | `dataSource` | `root-context.xml` | 자동 로그인 설정 실패 |
| `servlet-context.xml` 의 `multipartResolver` | 빈 이름 | 같은 파일 | 파일 업로드가 동작하지 않음 |
| `root-context.xml` 의 `mvcHandlerMappingIntrospector` | 빈 이름 | 같은 파일 | Spring Security 6 컨텍스트 생성 실패 |
| `Dockerfile` | `dc-sf-spring.war` | `pom.xml` 의 `<finalName>` | Docker 빌드에서 파일을 찾지 못함 |
| 매퍼 XML 의 `namespace` | `org.zerock.mapper.*` | 매퍼 인터페이스의 전체 이름 | SQL 문을 찾지 못함 |
| `root-context.xml` 의 `mapperLocations` | `classpath:/mapper/*.xml` | `src/main/resources/mapper/` | 매퍼 XML 을 읽지 못함 |
| `servlet-context.xml` 의 `prefix`/`suffix` | `/WEB-INF/views/`, `.jsp` | JSP 파일의 실제 위치 | 뷰를 찾지 못함 |

---

## 9. 자바 설정으로 전환한다면

이 프로젝트는 XML 설정을 사용하지만, 같은 구성을 자바 코드로 작성할 수도 있습니다.

```java
@Configuration
@EnableTransactionManagement
@ComponentScan(basePackages = {"org.zerock.service", "org.zerock.security"})
@MapperScan("org.zerock.mapper")
public class RootConfig {

    @Bean
    public DataSource dataSource() {
        HikariConfig config = new HikariConfig();
        config.setDriverClassName("com.mysql.cj.jdbc.Driver");
        config.setJdbcUrl(System.getenv().getOrDefault("DB_URL", "jdbc:mysql://localhost:3306/dcdb"));
        // ...
        return new HikariDataSource(config);
    }

    @Bean
    public SqlSessionFactory sqlSessionFactory(DataSource dataSource) throws Exception {
        SqlSessionFactoryBean factory = new SqlSessionFactoryBean();
        factory.setDataSource(dataSource);
        factory.setMapperLocations(
            new PathMatchingResourcePatternResolver().getResources("classpath:/mapper/*.xml"));
        return factory.getObject();
    }

    @Bean
    public PlatformTransactionManager transactionManager(DataSource dataSource) {
        return new DataSourceTransactionManager(dataSource);
    }
}
```

자바 설정의 이점은 컴파일 시점에 타입 오류가 드러나고 IDE 의 자동 완성과 리팩터링을 사용할 수 있다는 점입니다. XML 은 빈 클래스 이름을 문자열로 적으므로 오타가 실행 시점에야 발견됩니다.

`web.xml` 도 `AbstractAnnotationConfigDispatcherServletInitializer` 를 상속한 클래스로 대체할 수 있습니다.

다만 이 프로젝트는 레거시 전환을 학습 목적으로 하므로, XML 설정을 그대로 유지하는 것이 기존 Spring Legacy 구조를 이해하는 데에는 더 적합합니다.

---

## 10. 관련 문서

- [[Request-Flow]] — 설정이 실제로 작동하는 순서
- [[Spring-Framework-Core]] — 컨테이너 계층
- [[Spring-Web-MVC]] — 웹 계층 설정
- [[Spring-Security]] — 보안 설정
- [[MyBatis]] — 매퍼 설정
- [[Troubleshooting]] — 설정 오류 진단
