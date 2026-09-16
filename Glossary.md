# 용어집

이 위키에서 사용하는 용어를 가나다순으로 정리했습니다. 각 항목은 정의와 이 프로젝트에서의 사용 지점을 함께 밝힙니다.

---

## ㄱ

**검사 예외 (checked exception)**
컴파일러가 처리를 강제하는 예외입니다. `Exception` 의 하위이면서 `RuntimeException` 의 하위가 아닌 것들이며, `try-catch` 로 잡거나 `throws` 로 선언해야 컴파일됩니다. `@Transactional` 의 기본 설정은 검사 예외에 대해 롤백하지 않습니다. → [[Transaction-Management]]

**격리 수준 (isolation level)**
동시에 실행되는 트랜잭션이 서로의 변경을 얼마나 볼 수 있는지 정하는 설정입니다. MySQL InnoDB 의 기본값은 `REPEATABLE_READ` 입니다. → [[Transaction-Management]]

**관점 지향 프로그래밍 (AOP, Aspect-Oriented Programming)**
여러 클래스에 반복되는 공통 처리를 한 곳에 정의하고, 적용할 지점을 규칙으로 지정하는 기법입니다. 이 프로젝트에서는 트랜잭션과 메서드 보안이 AOP 로 동작합니다. → [[Spring-AOP]]

**논리 삭제 (soft delete)**
행을 실제로 지우지 않고 삭제 표시 컬럼만 변경하는 방식입니다. `board` 테이블의 `delflag` 가 그 컬럼입니다. → [[Database-Schema]]

---

## ㄷ

**동적 프록시 (dynamic proxy)**
실행 중에 생성되는 객체로, 인터페이스의 메서드 호출을 가로채 지정된 처리로 넘깁니다. MyBatis 의 매퍼 구현체와 스프링의 트랜잭션 프록시가 이 방식으로 만들어집니다. → [[Spring-AOP]], [[MyBatis]]

**디스패처 서블릿 (DispatcherServlet)**
Spring Web MVC 의 프런트 컨트롤러입니다. 모든 요청을 받아 적절한 컨트롤러 메서드로 분배하고, 결과를 뷰로 연결합니다. → [[Spring-Web-MVC]]

---

## ㄹ

**레코드 (record)**
Java 16 에서 정식 도입된, 데이터 보관 전용 클래스를 간결하게 선언하는 문법입니다. 생성자, 접근자, `equals()`, `hashCode()`, `toString()` 이 자동 생성되고 모든 필드가 불변입니다. → [[Java-21]]

**리스너 (listener)**
애플리케이션이나 세션의 생명주기 사건에 반응하는 서블릿 구성 요소입니다. `ContextLoaderListener` 가 스프링 루트 컨텍스트를 생성합니다. → [[Jakarta-EE-and-Servlet]]

---

## ㅁ

**매퍼 (mapper)**
MyBatis 에서 SQL 과 자바 메서드를 연결하는 인터페이스입니다. 구현 클래스를 작성하지 않으며 MyBatis 가 프록시를 생성합니다. → [[MyBatis]]

**메시지 컨버터 (message converter)**
HTTP 요청 본문과 응답 본문을 자바 객체로 변환하는 구성 요소입니다. `<mvc:annotation-driven/>` 이 등록하며, 클래스패스에 Jackson 이 있으면 JSON 컨버터가 포함됩니다. → [[Jackson-JSON]]

**멀티 스테이지 빌드 (multi-stage build)**
Docker 이미지를 여러 단계로 나누어 만들고, 최종 이미지에는 필요한 산출물만 복사하는 방식입니다. → [[Docker-and-Tomcat-Deployment]]

---

## ㅂ

**바인딩 (binding)**
SLF4J 의 호출을 특정 로깅 구현체로 전달하는 연결 계층입니다. 이 프로젝트는 `log4j-slf4j-impl` 을 사용합니다. → [[Logging-Log4j2]]

**비정규화 (denormalization)**
조회 성능을 위해 계산으로 구할 수 있는 값을 컬럼으로 중복 저장하는 설계입니다. `board.replyCnt` 가 그 예입니다. → [[Database-Schema]]

**빈 (Bean)**
스프링 컨테이너가 생성하고 생명주기를 관리하는 객체입니다. 기본 범위는 싱글턴이며 애플리케이션 전체에서 하나만 만들어집니다. → [[Spring-Framework-Core]]

---

## ㅅ

**서블릿 (servlet)**
HTTP 요청을 받아 응답을 만드는 자바 클래스입니다. 서블릿 컨테이너가 인스턴스를 하나만 만들고 모든 요청이 공유하므로, 인스턴스 필드에 요청별 상태를 저장해서는 안 됩니다. → [[Jakarta-EE-and-Servlet]]

**서블릿 컨테이너 (servlet container)**
서블릿의 생명주기를 관리하고 HTTP 통신을 처리하는 서버입니다. 이 프로젝트는 Tomcat 10.1 을 사용합니다. → [[Docker-and-Tomcat-Deployment]]

**솔트 (salt)**
비밀번호를 해시할 때 덧붙이는 무작위 값입니다. 같은 비밀번호라도 솔트가 다르면 해시 결과가 달라지므로, 미리 계산해 둔 대조표로 원문을 찾는 공격을 막습니다. BCrypt 는 솔트를 결과 문자열에 포함합니다. → [[Spring-Security]]

**스레드 로컬 (ThreadLocal)**
스레드마다 독립된 값을 저장하는 자바의 기능입니다. 트랜잭션 관리자가 커넥션을 여기에 보관하여 같은 요청의 모든 SQL 이 같은 커넥션을 쓰게 합니다. → [[Transaction-Management]]

**스코프 (scope, Maven)**
의존성이 어느 단계에서 클래스패스에 포함되는지 정하는 설정입니다. `compile`, `provided`, `runtime`, `test` 가 있습니다. → [[Maven-Build]]

**스테레오타입 어노테이션 (stereotype annotation)**
클래스의 역할을 표시하며 컴포넌트 스캔의 대상이 되게 하는 어노테이션입니다. `@Controller`, `@Service`, `@Component` 등이 해당합니다. → [[Spring-Framework-Core]]

**스크립틀릿 (scriptlet)**
JSP 안에 `<% ... %>` 로 자바 코드를 직접 넣는 문법입니다. 이 프로젝트는 사용하지 않습니다. → [[JSP-and-JSTL]]

---

## ㅇ

**어노테이션 프로세서 (annotation processor)**
자바 컴파일 과정에 끼어들어 소스를 읽고 새 코드를 만드는 도구입니다. Lombok 이 이 방식으로 동작합니다. → [[Lombok]]

**어펜더 (appender)**
Log4j2 에서 로그를 어디로 보낼지 정의하는 구성 요소입니다. 이 프로젝트는 콘솔 어펜더 하나를 사용합니다. → [[Logging-Log4j2]]

**역직렬화 (deserialization)**
JSON 같은 문자열을 자바 객체로 변환하는 과정입니다. `@RequestBody` 가 붙은 파라미터에서 일어납니다. → [[Jackson-JSON]]

**의존성 주입 (DI, Dependency Injection)**
객체가 필요로 하는 다른 객체를 외부에서 넣어 주는 방식입니다. 이 프로젝트는 주로 생성자 주입을 사용합니다. → [[Spring-Framework-Core]]

---

## ㅈ

**제어의 역전 (IoC, Inversion of Control)**
객체를 만들고 연결하는 제어권을 개발자 코드에서 프레임워크로 넘기는 설계 원칙입니다. → [[Spring-Framework-Core]]

**직렬화 (serialization)**
자바 객체를 JSON 같은 형식의 문자열로 변환하는 과정입니다. `@ResponseBody` 나 `@RestController` 의 반환값에서 일어납니다. → [[Jackson-JSON]]

---

## ㅊ

**추이적 의존성 (transitive dependency)**
선언한 의존성이 다시 필요로 하는 라이브러리입니다. Maven 이 자동으로 가져오며, 원하지 않는 것은 `<exclusion>` 으로 제외합니다. → [[Maven-Build]]

---

## ㅋ

**커넥션 풀 (connection pool)**
데이터베이스 연결을 미리 만들어 보관하고 빌려주는 구조입니다. 요청마다 연결을 새로 맺는 비용을 없앱니다. 이 프로젝트는 HikariCP 를 사용합니다. → [[HikariCP-and-DataSource]]

**컨텍스트 경로 (context path)**
웹 애플리케이션이 배포된 기준 경로입니다. WAR 를 `ROOT.war` 로 배포하면 빈 문자열이 됩니다. → [[Docker-and-Tomcat-Deployment]]

**콜드스타트 (cold start)**
일정 시간 요청이 없어 중지된 컨테이너가 다음 요청에서 다시 시작되는 현상입니다. 이 프로젝트의 배포 환경에서 30~50초가 소요됩니다. → [[Docker-and-Tomcat-Deployment]]

---

## ㅌ

**타입 별칭 (type alias)**
MyBatis 에서 클래스의 전체 이름 대신 쓸 짧은 이름입니다. `mybatis-config.xml` 에 설정되어 있으나 매퍼 XML 들은 전체 이름을 사용합니다. → [[MyBatis]]

**트랜잭션 (transaction)**
여러 데이터베이스 작업을 하나의 단위로 묶어 전부 성공하거나 전부 취소되게 하는 장치입니다. → [[Transaction-Management]]

---

## ㅍ

**파사드 (facade)**
여러 구현체 앞에 놓여 하나의 인터페이스를 제공하는 계층입니다. SLF4J 가 로깅 파사드에 해당합니다. → [[Logging-Log4j2]]

**포인트컷 (pointcut)**
AOP 에서 어드바이스를 적용할 지점을 선별하는 조건입니다. AspectJ 의 표현식 문법을 사용합니다. → [[Spring-AOP]]

**프런트 컨트롤러 (front controller)**
모든 요청을 하나의 진입점에서 받아 적절한 처리기로 분배하는 패턴입니다. Spring 에서는 `DispatcherServlet` 이 담당합니다. → [[Spring-Web-MVC]]

**프로퍼티 플레이스홀더 (property placeholder)**
XML 안의 `${...}` 표기를 외부 값으로 치환하는 기능입니다. `${DB_URL:기본값}` 형식으로 환경 변수를 읽습니다. → [[Spring-Framework-Core]]

**필터 (filter)**
서블릿보다 앞에서 요청과 응답을 가로채는 구성 요소입니다. 인코딩 설정과 보안 검사에 사용됩니다. → [[Jakarta-EE-and-Servlet]]

---

## ㅎ

**횡단 관심사 (cross-cutting concern)**
여러 모듈에 걸쳐 반복되는 관심사입니다. 트랜잭션, 보안, 로깅이 대표적이며 AOP 로 분리합니다. → [[Spring-AOP]]

---

## 영문 약어

**ACID**
트랜잭션의 네 가지 성질인 Atomicity(원자성), Consistency(일관성), Isolation(격리성), Durability(지속성)의 머리글자입니다. → [[Transaction-Management]]

**AJAX (Asynchronous JavaScript and XML)**
페이지 전체를 다시 불러오지 않고 서버와 데이터를 주고받아 화면 일부만 갱신하는 방식입니다. 이 프로젝트는 댓글 기능에 사용합니다. → [[REST-API-Reference]]

**BCrypt**
비밀번호 저장을 위해 설계된 해시 함수입니다. 솔트를 자동으로 포함하고 의도적으로 느리게 동작합니다. → [[Spring-Security]]

**CDATA**
XML 에서 파서가 마크업으로 해석하지 않고 문자 그대로 취급할 구간을 표시하는 문법입니다. SQL 의 부등호를 담을 때 사용합니다. → [[MyBatis]]

**CGLIB**
인터페이스가 없는 클래스에 프록시를 만들 때 사용하는 방식입니다. 대상 클래스를 상속하므로 `final` 클래스에는 적용할 수 없습니다. → [[Spring-AOP]]

**CSRF (Cross-Site Request Forgery)**
사용자가 로그인한 상태를 악용해 의도하지 않은 요청을 보내게 하는 공격입니다. Spring Security 가 토큰으로 방어합니다. → [[Spring-Security]]

**DTO (Data Transfer Object)**
계층 사이에 데이터를 전달하기 위한 객체입니다. `org.zerock.dto` 패키지에 정의되어 있습니다.

**EL (Expression Language)**
JSP 에서 `${...}` 형식으로 값을 출력하는 문법입니다. → [[JSP-and-JSTL]]

**IIFE (Immediately Invoked Function Expression)**
정의와 동시에 실행되는 자바스크립트 함수입니다. `reply.js` 가 이 방식으로 모듈을 구성합니다. → [[REST-API-Reference]]

**JDBC (Java Database Connectivity)**
자바에서 데이터베이스에 접근하는 표준 API 입니다. MyBatis 가 이 위에서 동작합니다.

**JSR-310**
`java.time` 패키지를 정의한 자바 명세의 번호입니다. Jackson 의 `jackson-datatype-jsr310` 모듈이 이 타입들의 직렬화를 지원합니다. → [[Jackson-JSON]]

**JSTL (JavaServer Pages Standard Tag Library)**
JSP 에서 반복, 조건, 출력 등을 태그로 표현하는 표준 라이브러리입니다. 이 프로젝트는 3.0 을 사용합니다. → [[JSP-and-JSTL]]

**OGNL (Object-Graph Navigation Language)**
MyBatis 의 `<if test="...">` 조건을 평가하는 표현 언어입니다. → [[MyBatis]]

**ORM (Object-Relational Mapping)**
객체 조작을 SQL 로 변환해 주는 기법입니다. MyBatis 는 ORM 이 아니라 SQL 매퍼입니다. → [[MyBatis]]

**POST-Redirect-GET**
POST 처리 후 리다이렉트하여 새로 고침에 의한 중복 전송을 막는 패턴입니다. → [[Spring-Web-MVC]]

**REST (Representational State Transfer)**
자원을 URL 로 식별하고 동작을 HTTP 메서드로 표현하는 설계 방식입니다. → [[REST-API-Reference]]

**SLF4J (Simple Logging Facade for Java)**
여러 로깅 구현체 앞에 놓이는 공통 인터페이스입니다. → [[Logging-Log4j2]]

**TLD (Tag Library Descriptor)**
JSP 태그 라이브러리의 정의 파일입니다. 톰캣이 시작 시 JAR 들을 열어 이 파일을 찾습니다. → [[Jakarta-EE-and-Servlet]]

**WAR (Web Application Archive)**
웹 애플리케이션에 필요한 클래스, 라이브러리, JSP, 설정을 하나로 묶은 압축 파일입니다. → [[Maven-Build]]

**XSS (Cross-Site Scripting)**
사용자 입력에 포함된 스크립트가 다른 사용자의 브라우저에서 실행되는 취약점입니다. `<c:out>` 이 이스케이프로 방어합니다. → [[JSP-and-JSTL]], [[Troubleshooting]]

---

## 관련 문서

- [[Home]] — 위키 전체 목차
- [[Learning-Roadmap]] — 학습 순서
- [[Tech-Stack-Overview]] — 기술 스택 총람
