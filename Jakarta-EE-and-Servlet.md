# Jakarta EE 와 서블릿

이 문서는 `javax` 에서 `jakarta` 로 바뀐 네임스페이스 전환의 배경과, 이 프로젝트가 사용하는 Jakarta Servlet 6.0 의 설정을 설명합니다.

---

## 1. 네임스페이스 전환의 배경

Java EE(Java Platform, Enterprise Edition)는 서블릿, JSP, JPA 등 서버용 자바 표준의 모음이었습니다. 2017년 오라클이 이 표준의 관리를 Eclipse 재단에 이관하면서 이름이 Jakarta EE 로 바뀌었습니다.

이때 상표권 문제가 발생했습니다. 오라클은 "Java" 상표의 사용을 허용하지 않았으므로, 패키지 이름의 `javax.*` 접두사를 계속 쓸 수 없었습니다. 그 결과 Jakarta EE 9 부터 모든 패키지가 `jakarta.*` 로 바뀌었습니다.

```java
// Java EE 8 이하
import javax.servlet.http.HttpServletRequest;
import javax.servlet.Filter;

// Jakarta EE 9 이상
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.Filter;
```

클래스 이름과 메서드 시그니처는 그대로이고 패키지 이름만 달라졌습니다. 그러나 자바에서 패키지가 다른 클래스는 완전히 별개의 타입이므로, 한 애플리케이션에서 두 네임스페이스를 섞어 쓸 수 없습니다.

---

## 2. 호환성 경계

이 전환은 연쇄적인 버전 요구 사항을 만듭니다.

| 구성 요소 | `javax` 사용 | `jakarta` 사용 |
| :--- | :--- | :--- |
| 서블릿 API | 4.0 이하 | 5.0 이상 |
| Tomcat | 9.x 이하 | **10.0 이상** |
| Spring Framework | 5.x 이하 | **6.0 이상** |
| Spring Security | 5.x 이하 | **6.0 이상** |
| JSTL | 1.2 이하 | 2.0 이상 |

이 프로젝트의 선택이 서로 맞물려 있는지 확인해 보겠습니다.

| 구성 요소 | 이 프로젝트의 버전 | 근거 파일 |
| :--- | :--- | :--- |
| `jakarta.servlet-api` | 6.0.0 | `pom.xml` |
| Tomcat | 10.1 | `Dockerfile` |
| Spring Framework | 6.2.14 | `pom.xml` |
| Spring Security | 6.2.5 | `pom.xml` |
| JSTL | 3.0.1 | `pom.xml` |

모두 `jakarta` 계열이므로 일관됩니다.

**Tomcat 9 에 배포하면 어떻게 되는가**: 애플리케이션이 `jakarta.servlet.http.HttpServlet` 을 상속한 클래스를 등록하려 하지만, Tomcat 9 는 `javax.servlet.http.HttpServlet` 만 서블릿으로 인식합니다. 배포 단계에서 실패하거나 요청 처리 시 `ClassNotFoundException` 이 발생합니다.

이 종류의 오류는 원인이 드러나지 않는 예외 메시지로 나타나는 경우가 많습니다. "왜 이 클래스를 못 찾는가"보다 "톰캣 버전이 맞는가"를 먼저 확인하는 편이 빠릅니다.

---

## 3. web.xml 의 스키마 선언

`src/main/webapp/WEB-INF/web.xml`:

```xml
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns="https://jakarta.ee/xml/ns/jakartaee"
	xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd"
	id="WebApp_ID" version="6.0">
```

`xmlns` 값이 `https://jakarta.ee/xml/ns/jakartaee` 입니다. 구 버전은 `http://xmlns.jcp.org/xml/ns/javaee` 였습니다.

`version="6.0"` 은 Servlet 6.0 명세를 따른다는 선언입니다. 이 값이 낮으면 톰캣이 하위 호환 모드로 동작하여 일부 기능이 비활성화될 수 있습니다.

스키마 선언이 잘못되면 톰캣이 `web.xml` 을 파싱하지 못하고 애플리케이션 배포 자체가 실패합니다. 오류 메시지는 XML 파싱 오류로 나타나므로 스키마 URL 을 먼저 확인해야 합니다.

---

## 4. 서블릿의 기본 개념

### 4.1 서블릿이란

서블릿은 HTTP 요청을 받아 응답을 만드는 자바 클래스입니다. 서블릿 컨테이너(톰캣)가 다음을 담당합니다.

- 네트워크 연결 수립과 HTTP 메시지 파싱
- 요청을 처리할 서블릿 선택
- 서블릿 인스턴스의 생명주기 관리
- 요청마다 스레드 할당

개발자는 요청을 받아 응답을 만드는 로직만 작성합니다.

**서블릿 인스턴스는 하나입니다.** 톰캣은 서블릿 클래스당 인스턴스를 하나만 만들고 모든 요청이 공유합니다. 요청마다 스레드가 다르므로, 서블릿의 인스턴스 필드에 요청별 데이터를 저장하면 다른 요청이 그 값을 덮어씁니다. `DispatcherServlet` 도 인스턴스가 하나이며, 이 때문에 컨트롤러 빈도 상태를 갖지 않아야 합니다.

### 4.2 필터

필터는 서블릿보다 앞에서 요청과 응답을 가로채는 구성 요소입니다. 인코딩 설정, 인증 검사, 로깅처럼 여러 서블릿에 공통으로 적용할 처리를 담습니다.

```
요청 → 필터1 → 필터2 → 서블릿 → 필터2 → 필터1 → 응답
```

필터는 요청 방향과 응답 방향 양쪽에서 처리할 수 있습니다. `chain.doFilter()` 호출 전의 코드는 요청 처리 전에, 그 뒤의 코드는 응답 반환 전에 실행됩니다.

`web.xml` 에 선언된 순서가 필터 실행 순서를 결정합니다.

```xml
<filter-mapping>
    <filter-name>characterEncodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>

<filter-mapping>
    <filter-name>springSecurityFilterChain</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

인코딩 필터가 보안 필터보다 먼저 선언되어 있습니다. 이 순서가 중요합니다. 로그인 폼에 한글 아이디를 사용하는 경우, 인코딩이 먼저 적용되지 않으면 보안 필터가 깨진 문자열로 인증을 시도하게 됩니다.

### 4.3 리스너

리스너는 애플리케이션이나 세션의 생명주기 사건에 반응하는 구성 요소입니다.

```xml
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```

`ContextLoaderListener` 는 웹 애플리케이션이 시작될 때 스프링 루트 컨텍스트를 만들고, 종료될 때 정리합니다. 리스너는 필터와 서블릿보다 먼저 초기화되므로, 이들이 참조할 스프링 빈이 준비된 상태가 됩니다.

---

## 5. 문자 인코딩 필터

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
```

### 5.1 이 필터가 필요한 이유

HTTP 요청 본문에는 인코딩 정보가 포함되지 않는 경우가 많습니다. 브라우저가 `Content-Type` 헤더에 `charset` 을 명시하지 않으면 서블릿 컨테이너가 기본 인코딩(과거에는 ISO-8859-1)으로 해석합니다. 한글이 포함된 POST 데이터가 깨지는 원인입니다.

`request.setCharacterEncoding("UTF-8")` 을 호출하면 해결되지만, 이 호출은 **요청 본문을 처음 읽기 전에** 이루어져야 합니다. 한 번 읽고 나면 인코딩을 바꿀 수 없습니다. 필터는 서블릿보다 먼저 실행되므로 이 조건을 만족합니다.

### 5.2 forceEncoding 의 의미

| 값 | 동작 |
| :--- | :--- |
| `false` (기본) | 요청에 인코딩이 지정되어 있지 않을 때만 설정합니다 |
| `true` | 요청에 인코딩이 지정되어 있어도 덮어쓰고, 응답 인코딩도 함께 설정합니다 |

`true` 로 설정하면 요청과 응답 양쪽이 UTF-8 로 고정되므로 예측 가능한 동작을 얻습니다.

### 5.3 GET 요청의 한글 처리

이 필터는 요청 **본문**의 인코딩만 처리합니다. URL 쿼리 스트링의 인코딩은 서블릿 컨테이너 수준의 설정입니다.

Tomcat 8 이상은 URI 인코딩 기본값이 UTF-8 이므로 별도 설정 없이 동작합니다. 그보다 낮은 버전에서는 `server.xml` 의 `<Connector>` 에 `URIEncoding="UTF-8"` 을 지정해야 했습니다.

---

## 6. JSTL 의존성 구조

```xml
<dependency>
    <groupId>jakarta.servlet.jsp.jstl</groupId>
    <artifactId>jakarta.servlet.jsp.jstl-api</artifactId>
    <version>3.0.0</version>
</dependency>
<dependency>
    <groupId>org.glassfish.web</groupId>
    <artifactId>jakarta.servlet.jsp.jstl</artifactId>
    <version>${jstl.version}</version>
</dependency>
```

JSTL 은 API 와 구현체가 분리되어 있습니다. API 만 선언하면 컴파일은 되지만 실행 시점에 구현 클래스를 찾지 못합니다. 두 개를 모두 선언해야 합니다.

taglib 지시자의 URI 도 버전에 따라 다릅니다.

```jsp
<%-- JSTL 1.2 (javax 계열) --%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<%-- JSTL 3.0 (jakarta 계열) - 이 프로젝트가 사용 --%>
<%@ taglib uri="jakarta.tags.core" prefix="c" %>
```

`src/main/webapp/WEB-INF/views/includes/header.jsp` 에서 확인할 수 있습니다.

```jsp
<%@ taglib uri="jakarta.tags.core" prefix="c" %>
```

구 URI 를 쓰면 톰캣이 태그 라이브러리를 찾지 못해 JSP 컴파일이 실패합니다. 오래된 예제를 그대로 옮길 때 자주 발생하는 오류입니다. 자세한 내용은 [[JSP-and-JSTL]] 에 있습니다.

---

## 7. 톰캣의 TLD 스캔 억제

`src/main/webapp/META-INF/context.xml`:

```xml
<Context>
    <!-- Tomcat 시작 속도를 높이기 위해 불필요한 TLD 스캔을 방지합니다.
         JSTL 및 Spring WebMVC 등 필수 JAR만 스캔하도록 설정합니다. -->
    <JarScanner>
        <JarScanFilter defaultTldScan="false" defaultPluggabilityScan="false"
                       tldScan="jstl*.jar,jakarta.servlet.jsp.jstl*.jar,spring-webmvc*.jar,spring-security-taglibs*.jar" />
    </JarScanner>
</Context>
```

### 7.1 TLD 스캔이란

TLD(Tag Library Descriptor)는 JSP 태그 라이브러리의 정의 파일입니다. 톰캣은 애플리케이션 시작 시 `WEB-INF/lib` 의 모든 JAR 를 열어 TLD 파일이 있는지 확인합니다. 이는 서블릿 명세가 요구하는 동작으로, 태그 라이브러리를 자동으로 발견하기 위해서입니다.

문제는 이 프로젝트의 `WEB-INF/lib` 에 수십 개의 JAR 가 들어 있고, 그중 TLD 를 가진 것은 JSTL 과 Spring 관련 몇 개뿐이라는 점입니다. 나머지를 여는 시간이 시작 시간을 늘립니다.

### 7.2 설정의 효과

| 속성 | 의미 |
| :--- | :--- |
| `defaultTldScan="false"` | TLD 기본 스캔을 끕니다 |
| `defaultPluggabilityScan="false"` | 웹 프래그먼트(`web-fragment.xml`) 스캔을 끕니다 |
| `tldScan="..."` | 지정한 패턴의 JAR 만 스캔합니다 |

무료 호스팅에서는 컨테이너가 일정 시간 요청이 없으면 중지되고, 다음 요청에서 다시 시작합니다. README 가 언급하는 "첫 접속 시 30~50초의 로딩"이 그 재시작 시간이며, TLD 스캔 억제는 그 시간을 줄이려는 조치입니다.

**주의점**: 새 태그 라이브러리를 추가할 때 `tldScan` 패턴에 그 JAR 이름을 넣지 않으면 톰캣이 태그를 찾지 못합니다. 오류 메시지는 taglib URI 를 해석할 수 없다는 내용으로 나타나며, 원인이 이 설정이라는 것을 알아채기 어렵습니다.

### 7.3 context.xml 의 위치

`META-INF/context.xml` 은 톰캣 전용 설정 파일이며, `WEB-INF` 가 아니라 `META-INF` 에 놓입니다. 이 파일은 톰캣에서만 의미가 있고 다른 서블릿 컨테이너(Jetty, WildFly)에서는 무시됩니다.

커밋 `d865e6c chore: add context.xml and configure Dockerfile for web application deployment` 가 이 파일을 추가한 기록입니다.

---

## 8. welcome-file-list

```xml
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

welcome file 은 디렉터리 경로로 요청이 들어왔을 때 대신 제공할 파일을 지정합니다. 그러나 이 프로젝트의 `src/main/webapp` 에는 `index.jsp` 가 없습니다.

루트 경로 요청은 `CommonController` 가 처리합니다.

```java
@GetMapping("/")
public String index() {
    log.info("home view");
    return "home";
}
```

`DispatcherServlet` 이 `/` 로 매핑되어 있고 컨트롤러가 `/` 를 처리하므로, welcome file 설정은 실제로 사용되지 않습니다.

---

## 9. 관련 문서

- [[Configuration-Files-Reference]] — `web.xml` 전체 해부
- [[Spring-Web-MVC]] — `DispatcherServlet` 설정
- [[JSP-and-JSTL]] — taglib URI
- [[Docker-and-Tomcat-Deployment]] — Tomcat 10.1 배포
- [[Troubleshooting]] — 네임스페이스 혼용으로 발생하는 오류
