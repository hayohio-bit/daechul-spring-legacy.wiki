# 학습 로드맵

이 문서는 `daechul-spring-legacy` 의 기술 스택을 처음 접하는 사람이 어떤 순서로 학습해야 이해가 누적되는지 안내합니다. 각 단계마다 읽어야 할 위키 문서, 직접 열어 볼 저장소 파일, 그리고 그 단계를 마쳤는지 스스로 확인할 질문을 제시합니다.

---

## 단계 0. 사전 지식 점검

이 프로젝트를 이해하려면 아래 항목을 알고 있어야 합니다. 모른다면 해당 항목을 먼저 학습하시기 바랍니다.

- 자바 클래스, 인터페이스, 어노테이션의 기본 문법
- HTTP 요청과 응답의 구조(메서드, 경로, 상태 코드, 헤더, 본문)
- SQL 의 `SELECT`, `INSERT`, `UPDATE`, `DELETE` 문
- HTML 폼이 서버로 데이터를 전송하는 방식

---

## 단계 1. 프로젝트가 무엇을 만드는지 파악합니다

**읽을 문서**: [[Tech-Stack-Overview]], [[Maven-Build]]

**열어 볼 파일**: `pom.xml`, `Dockerfile`

이 프로젝트의 최종 산출물은 `target/dc-sf-spring.war` 라는 WAR 파일 하나입니다. WAR(Web Application Archive)는 웹 애플리케이션에 필요한 클래스, 라이브러리, JSP, 설정 파일을 하나로 묶은 압축 파일이며, 톰캣 같은 서블릿 컨테이너가 이를 풀어서 실행합니다.

Maven 은 `pom.xml` 에 적힌 의존성 목록을 보고 필요한 JAR 파일을 인터넷 저장소에서 내려받은 다음, 소스를 컴파일하고 WAR 로 묶습니다.

**확인 질문**
1. `pom.xml` 의 `<packaging>` 값이 `jar` 가 아니라 `war` 인 이유는 무엇입니까?
2. `jakarta.servlet-api` 의존성의 scope 가 `provided` 인 이유는 무엇입니까?
3. `Dockerfile` 이 참조하는 WAR 파일 이름은 `pom.xml` 의 어떤 설정에서 결정됩니까?

---

## 단계 2. 서블릿 컨테이너가 애플리케이션을 시작하는 과정을 이해합니다

**읽을 문서**: [[Jakarta-EE-and-Servlet]], [[Configuration-Files-Reference]]

**열어 볼 파일**: `src/main/webapp/WEB-INF/web.xml`

톰캣은 WAR 를 배포할 때 `WEB-INF/web.xml` 을 읽고 그 안에 선언된 리스너, 필터, 서블릿을 순서대로 등록합니다. 이 프로젝트의 `web.xml` 은 다음을 등록합니다.

1. `ContextLoaderListener` — 루트 스프링 컨텍스트를 생성합니다.
2. `CharacterEncodingFilter` — 모든 요청의 문자 인코딩을 UTF-8 로 강제합니다.
3. `DelegatingFilterProxy` — Spring Security 의 필터 체인을 서블릿 필터로 연결합니다.
4. `DispatcherServlet` — 모든 요청(`/`)을 받는 프런트 컨트롤러입니다.

**확인 질문**
1. `web.xml` 의 `<listener>` 가 `<servlet>` 보다 먼저 실행되어야 하는 이유는 무엇입니까?
2. `CharacterEncodingFilter` 의 `forceEncoding` 파라미터가 `true` 일 때와 `false` 일 때의 차이는 무엇입니까?
3. `DispatcherServlet` 의 `url-pattern` 이 `/*` 가 아니라 `/` 인 이유는 무엇입니까?

---

## 단계 3. 스프링 컨테이너와 의존성 주입을 이해합니다

**읽을 문서**: [[Spring-Framework-Core]], [[Lombok]]

**열어 볼 파일**: `src/main/webapp/WEB-INF/spring/root-context.xml`, `src/main/java/org/zerock/service/BoardServiceImpl.java`

스프링의 핵심은 객체를 개발자가 `new` 로 직접 만들지 않고 컨테이너가 만들어서 주입한다는 점입니다. `BoardServiceImpl` 은 `BoardMapper` 를 필요로 하지만 어디에서도 `new` 를 호출하지 않습니다. Lombok 의 `@RequiredArgsConstructor` 가 `final` 필드를 받는 생성자를 만들어 주고, 스프링이 그 생성자를 호출하면서 `BoardMapper` 구현체를 전달합니다.

이 프로젝트는 스프링 컨테이너를 두 개 사용합니다. 루트 컨텍스트는 서비스와 데이터베이스 관련 빈을 담고, 서블릿 컨텍스트는 컨트롤러와 뷰 리졸버를 담습니다. 두 컨테이너의 관계는 [[Spring-Framework-Core]] 에서 설명합니다.

**확인 질문**
1. `BoardServiceImpl` 에 생성자가 보이지 않는데 의존성 주입이 되는 이유는 무엇입니까?
2. 서블릿 컨텍스트의 빈은 루트 컨텍스트의 빈을 참조할 수 있지만 그 반대는 불가능합니다. 이유는 무엇입니까?
3. `root-context.xml` 의 `<context:component-scan>` 이 `org.zerock.controller` 를 포함하지 않는 이유는 무엇입니까?

---

## 단계 4. 요청이 처리되는 전체 경로를 따라갑니다

**읽을 문서**: [[Spring-Web-MVC]], [[Request-Flow]]

**열어 볼 파일**: `src/main/java/org/zerock/controller/BoardController.java`, `src/main/webapp/WEB-INF/spring/servlet-context.xml`

브라우저가 `/board/list?pageNum=2&amount=10` 을 요청했을 때 어떤 객체가 어떤 순서로 호출되는지 추적합니다. 이 단계를 마치면 URL 하나를 보고 어느 자바 메서드가 실행되는지 즉시 찾을 수 있게 됩니다.

**확인 질문**
1. `BoardController.list()` 메서드의 반환 타입이 `void` 인데도 JSP 가 렌더링되는 이유는 무엇입니까?
2. `Criteria cri` 라는 파라미터에 쿼리 스트링의 값이 채워지는 원리는 무엇입니까?
3. `return "redirect:/board/list";` 와 `return "board/list";` 의 차이는 무엇입니까?

---

## 단계 5. 데이터베이스 접근 계층을 이해합니다

**읽을 문서**: [[MyBatis]], [[HikariCP-and-DataSource]], [[Database-Schema]]

**열어 볼 파일**: `src/main/java/org/zerock/mapper/BoardMapper.java`, `src/main/resources/mapper/BoardMapper.xml`, `src/main/resources/db/schema.sql`

`BoardMapper` 는 인터페이스일 뿐이고 구현 클래스가 저장소 어디에도 없습니다. MyBatis 가 실행 시점에 프록시 객체를 만들어서 인터페이스의 메서드 이름과 XML 의 SQL 문 id 를 연결합니다.

**확인 질문**
1. `BoardMapper` 인터페이스의 구현체는 누가 언제 만듭니까?
2. `BoardMapper.xml` 의 `namespace` 값이 인터페이스의 전체 이름과 같아야 하는 이유는 무엇입니까?
3. MyBatis 의 `#{}` 와 `${}` 의 차이는 무엇이며, `${}` 를 피해야 하는 이유는 무엇입니까?

---

## 단계 6. 트랜잭션과 AOP 를 이해합니다

**읽을 문서**: [[Transaction-Management]], [[Spring-AOP]]

**열어 볼 파일**: `src/main/java/org/zerock/service/ReplyServiceImpl.java`

`ReplyServiceImpl.register()` 는 게시글의 댓글 수를 1 증가시킨 다음 댓글을 삽입합니다. 두 작업 중 하나만 성공하면 데이터가 어긋나므로 `@Transactional` 로 묶여 있습니다.

**확인 질문**
1. `@Transactional` 어노테이션 하나로 롤백이 동작하는 원리는 무엇입니까?
2. 같은 클래스 안의 메서드가 `@Transactional` 메서드를 직접 호출하면 트랜잭션이 적용되지 않습니다. 이유는 무엇입니까?
3. `BoardServiceImpl.get()` 에 `@Transactional` 이 붙어 있는 이유는 무엇입니까?

---

## 단계 7. 보안 계층을 이해합니다

**읽을 문서**: [[Spring-Security]]

**열어 볼 파일**: `src/main/webapp/WEB-INF/spring/security-context.xml`, `src/main/java/org/zerock/security/CustomUserDetailsService.java`

Spring Security 는 서블릿 필터로 동작하므로 요청이 `DispatcherServlet` 에 도달하기 전에 먼저 검사합니다. 인증되지 않은 사용자가 보호된 경로를 요청하면 로그인 페이지로 보내고, 인증된 사용자라도 권한이 없으면 접근을 거부합니다.

**확인 질문**
1. `CustomUserDetailsService.loadUserByUsername()` 은 누가 언제 호출합니까?
2. 비밀번호를 BCrypt 로 해시하여 저장하는 이유는 무엇이며, 같은 비밀번호를 두 번 해시하면 결과가 같습니까?
3. `@PreAuthorize("principal.username == #board.writer")` 라는 표현식은 무엇을 검사합니까?

---

## 단계 8. 뷰 계층과 REST API 를 이해합니다

**읽을 문서**: [[JSP-and-JSTL]], [[REST-API-Reference]], [[Jackson-JSON]]

**열어 볼 파일**: `src/main/webapp/WEB-INF/views/board/list.jsp`, `src/main/java/org/zerock/controller/ReplyController.java`, `src/main/webapp/resources/js/reply.js`

게시판 목록은 서버가 JSP 로 HTML 을 만들어서 보내지만, 댓글은 자바스크립트가 REST API 를 호출해 JSON 을 받아 화면을 갱신합니다. 한 프로젝트 안에서 두 가지 방식이 함께 쓰이는 구조를 확인합니다.

**확인 질문**
1. `@Controller` 와 `@RestController` 의 차이는 무엇입니까?
2. JSP 에서 `${board.title}` 대신 `<c:out value="${board.title}"/>` 를 쓰는 이유는 무엇입니까?
3. `ReplyDTO` 의 `LocalDateTime` 필드에 `@JsonFormat` 이 붙어 있는 이유는 무엇입니까?

---

## 단계 9. 페이징 계산을 이해합니다

**읽을 문서**: [[Paging-Implementation]]

**열어 볼 파일**: `src/main/java/org/zerock/dto/Criteria.java`, `src/main/java/org/zerock/dto/PageDTO.java`

페이징은 단순해 보이지만 계산 실수가 잦은 부분입니다. `PageDTO` 의 생성자에 있는 네 줄의 계산식이 각각 무엇을 구하는지 손으로 따라가 보시기 바랍니다.

**확인 질문**
1. 전체 글이 47개이고 한 페이지에 10개씩 보여줄 때 마지막 페이지 번호는 몇입니까? `PageDTO` 의 어느 식이 이를 계산합니까?
2. `Criteria.getSkip()` 이 반환하는 값은 SQL 의 어느 부분에 사용됩니까?
3. 현재 페이지가 15일 때 화면에 표시되는 페이지 번호의 범위는 얼마입니까?

---

## 단계 10. 테스트와 배포를 이해합니다

**읽을 문서**: [[Testing-JUnit-Spring-Test]], [[Docker-and-Tomcat-Deployment]]

**열어 볼 파일**: `src/test/java/org/zerock/db/DBTests.java`, `Dockerfile`

테스트 클래스는 `@ContextConfiguration` 으로 `root-context.xml` 을 직접 지정해 스프링 컨테이너를 띄웁니다. 웹 계층 없이 서비스와 매퍼만 검증하는 구성입니다.

**확인 질문**
1. `@ExtendWith(SpringExtension.class)` 가 하는 일은 무엇입니까?
2. `Dockerfile` 이 두 단계(build, 실행)로 나뉘어 있는 이유는 무엇입니까?
3. 최종 이미지에 Maven 이 포함되지 않는 이유는 무엇입니까?

---

## 단계 11. 마이그레이션의 맥락을 이해합니다

**읽을 문서**: [[Troubleshooting]], 저장소의 `docs/MIGRATION_GUIDE.md`

이 프로젝트는 처음부터 스프링으로 만든 것이 아니라 기존 JSP/Servlet 코드를 전환한 결과물입니다. 어떤 구조가 어떤 구조로 바뀌었는지 이해하면 스프링이 해결하려는 문제가 무엇인지 분명해집니다.

**확인 질문**
1. 기존 구조의 `ActionFactory` 가 담당하던 역할을 스프링에서는 무엇이 대신합니까?
2. JDBC 를 직접 사용할 때 반복해서 작성해야 했던 코드는 MyBatis 도입 후 어디로 사라졌습니까?
3. 서비스 계층을 별도로 두는 것의 이점은 무엇입니까?

---

## 실습 제안

문서를 읽는 것만으로는 이해가 정착하지 않습니다. 아래 과제를 직접 수행해 보시기 바랍니다.

1. `BoardMapper` 에 제목으로 검색하는 메서드를 추가하고 XML 에 동적 SQL 을 작성합니다.
2. `BoardController` 에 검색 파라미터를 받는 처리를 추가하고 `list.jsp` 에 검색 폼을 넣습니다.
3. 추가한 매퍼 메서드에 대한 테스트를 `BoardMapperTests` 에 작성하고 실행합니다.
4. 전역 예외 처리 클래스(`@ControllerAdvice`)를 만들어 예외가 발생했을 때 오류 페이지를 보여 주도록 합니다.
5. `<security:global-method-security>` 를 `<security:method-security>` 로 교체하고 동작에 변화가 없는지 확인합니다. 자세한 배경은 [[Spring-Security]] 의 "메서드 보안 설정" 절에 있습니다.
