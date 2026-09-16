# daechul-spring-legacy 위키

이 위키는 `daechul-spring-legacy` 저장소에 실제로 사용된 기술 스택을 학습 자료로 정리한 문서 모음입니다. 각 문서는 저장소 안의 실제 파일과 코드를 인용하며, 그 기술이 무엇이고 왜 그렇게 설정되어 있는지 설명합니다.

이 프로젝트는 JSP/Servlet Model 2 구조로 작성된 게시판 시스템([daechul-project](https://github.com/every-git/daechul-project))을 Spring Framework 6 기반의 Spring Legacy 구조로 전환한 결과물입니다. 여기에서 "Spring Legacy"란 Spring Boot 를 사용하지 않고 XML 설정과 WAR 배포를 직접 구성하는 전통적인 Spring MVC 구성을 의미합니다.

---

## 이 위키를 읽는 순서

처음 읽는 사람은 [[학습 로드맵|Learning-Roadmap]]을 먼저 확인하시기 바랍니다. 로드맵은 아래 문서들을 어떤 순서로 읽어야 이해가 누적되는지 단계별로 안내합니다.

---

## 문서 목록

### 1. 전체 조망

| 문서 | 내용 |
| :--- | :--- |
| [[Learning-Roadmap]] | 단계별 학습 순서와 각 단계의 확인 질문 |
| [[Tech-Stack-Overview]] | `pom.xml` 에 선언된 모든 의존성의 버전과 역할 |
| [[Request-Flow]] | HTTP 요청 하나가 응답이 되기까지 거치는 전체 경로 |
| [[Configuration-Files-Reference]] | 설정 파일 네 개(`web.xml`, `root-context.xml`, `servlet-context.xml`, `security-context.xml`)의 전체 해부 |

### 2. 언어와 빌드

| 문서 | 내용 |
| :--- | :--- |
| [[Java-21]] | Java 21 언어 기능과 이 프로젝트에서의 사용 지점 |
| [[Maven-Build]] | `pom.xml` 구조, 빌드 라이프사이클, WAR 패키징 |
| [[Lombok]] | 어노테이션 프로세서 동작 원리와 `@RequiredArgsConstructor` 기반 의존성 주입 |

### 3. 웹 계층

| 문서 | 내용 |
| :--- | :--- |
| [[Jakarta-EE-and-Servlet]] | `javax` 에서 `jakarta` 로 바뀐 네임스페이스 전환과 Servlet 6.0 |
| [[Spring-Framework-Core]] | IoC 컨테이너, 의존성 주입, 루트 컨텍스트와 서블릿 컨텍스트의 분리 |
| [[Spring-Web-MVC]] | DispatcherServlet, 핸들러 매핑, 뷰 리졸버, 파라미터 바인딩 |
| [[JSP-and-JSTL]] | JSP 뷰 작성, JSTL 3.0 태그 라이브러리, Spring Security 태그 |
| [[REST-API-Reference]] | `ReplyController` 가 제공하는 REST 엔드포인트 명세 |

### 4. 데이터 계층

| 문서 | 내용 |
| :--- | :--- |
| [[MyBatis]] | 매퍼 인터페이스, XML 매핑, `resultMap`, 동적 SQL |
| [[HikariCP-and-DataSource]] | 커넥션 풀의 필요성과 설정값의 의미 |
| [[Transaction-Management]] | `@Transactional` 의 동작 원리와 적용 지점 |
| [[Database-Schema]] | 테이블 다섯 개의 구조와 제약 조건 |
| [[Paging-Implementation]] | `Criteria` 와 `PageDTO` 를 이용한 페이징 계산 |

### 5. 보안과 부가 기능

| 문서 | 내용 |
| :--- | :--- |
| [[Spring-Security]] | 필터 체인, 인증, 인가, CSRF, 자동 로그인, 비밀번호 해시 |
| [[Spring-AOP]] | 관점 지향 프로그래밍과 프록시 생성 방식 |
| [[Logging-Log4j2]] | SLF4J 파사드와 Log4j2 설정 |
| [[Jackson-JSON]] | 객체와 JSON 사이의 변환, `LocalDateTime` 직렬화 |

### 6. 검증과 배포

| 문서 | 내용 |
| :--- | :--- |
| [[Testing-JUnit-Spring-Test]] | JUnit 5 계열 테스트와 Spring TestContext 프레임워크 |
| [[Docker-and-Tomcat-Deployment]] | 멀티 스테이지 Docker 빌드와 Tomcat 10.1 배포 |

### 7. 참고 자료

| 문서 | 내용 |
| :--- | :--- |
| [[Troubleshooting]] | 버전 전환 과정에서 발생하는 오류와 해결 방법 |
| [[Glossary]] | 이 위키에서 사용하는 용어의 정의 |

---

## 프로젝트 한눈에 보기

| 항목 | 값 | 확인한 파일 |
| :--- | :--- | :--- |
| 그룹 ID / 아티팩트 ID | `dc-sf-spring` | `pom.xml` |
| 패키징 | `war` | `pom.xml` |
| Java 버전 | 21 | `pom.xml` 의 `java.version` |
| Spring Framework | 6.2.14 | `pom.xml` 의 `spring.version` |
| Spring Security | 6.2.5 | `pom.xml` 의 `spring-security.version` |
| 영속성 | MyBatis 3.5.19 + MyBatis-Spring 3.0.4 | `pom.xml` |
| 데이터베이스 | MySQL (드라이버 `mysql-connector-j` 9.4.0) | `pom.xml`, `root-context.xml` |
| 커넥션 풀 | HikariCP 7.0.2 | `pom.xml`, `root-context.xml` |
| 뷰 | JSP + JSTL 3.0.1 | `pom.xml`, `servlet-context.xml` |
| 서블릿 API | Jakarta Servlet 6.0.0 | `pom.xml`, `web.xml` |
| 런타임 | Tomcat 10.1 (JDK 21) | `Dockerfile` |
| 로깅 | Log4j2 2.25.2 | `pom.xml`, `log4j2.xml` |
| 테스트 | JUnit Jupiter 6.0.1 + spring-test | `pom.xml` |

`pom.xml` 에 선언된 의존성 버전이 모두 Maven Central 에 실제로 게시되어 있는지는 2026년 9월 기준으로 확인했습니다. 자세한 목록은 [[Tech-Stack-Overview]] 에 있습니다.

---

## 저장소 안의 다른 문서와의 관계

저장소의 `docs/` 디렉터리에도 문서가 있습니다. 이 위키는 `docs/` 를 대체하지 않고, 기술 스택 각각을 학습 관점에서 더 깊이 다루는 역할을 맡습니다. 다만 `docs/TECH_STACK.md` 는 Spring 5.x 와 JDK 1.8 을 사용한다고 기재하고 있는데, 이는 현재 `pom.xml` 의 실제 선언(Spring 6.2.14, Java 21)과 일치하지 않습니다. 버전 정보를 확인할 때에는 `pom.xml` 또는 이 위키의 [[Tech-Stack-Overview]] 를 기준으로 삼으시기 바랍니다.
