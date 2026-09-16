# Spring Framework 핵심 개념

이 문서는 Spring Framework 6.2.14 의 핵심인 IoC 컨테이너와 의존성 주입을 설명하고, 이 프로젝트가 컨테이너를 어떻게 구성했는지 실제 설정 파일로 확인합니다.

---

## 1. IoC 와 DI 가 해결하는 문제

### 1.1 스프링을 쓰지 않을 때의 코드

기존 JSP/Servlet 프로젝트에서는 데이터 접근 객체를 다음과 같이 직접 얻었습니다.

```java
public class BoardListAction implements Action {
    public void execute(HttpServletRequest req, HttpServletResponse res) {
        BoardDAO dao = BoardDAO.getInstance();   // 직접 인스턴스를 가져옴
        List<BoardDTO> list = dao.getList();
        req.setAttribute("list", list);
    }
}
```

이 코드에는 두 가지 문제가 있습니다. 첫째, `BoardListAction` 이 `BoardDAO` 라는 구체적인 클래스 이름을 코드 안에 직접 적고 있으므로 다른 구현으로 교체하려면 소스를 고쳐야 합니다. 둘째, 테스트할 때 `BoardDAO` 대신 가짜 객체를 넣을 방법이 없습니다. `getInstance()` 가 항상 진짜 객체를 반환하기 때문입니다.

### 1.2 제어의 역전(IoC)

IoC(Inversion of Control, 제어의 역전)는 객체를 만들고 연결하는 제어권을 개발자 코드에서 프레임워크로 넘기는 설계 원칙입니다. 개발자는 "무엇이 필요한지"만 선언하고, "어떻게 만들어 넣을지"는 스프링 컨테이너가 결정합니다.

### 1.3 의존성 주입(DI)

DI(Dependency Injection, 의존성 주입)는 IoC 를 구현하는 구체적인 방법입니다. 객체가 필요로 하는 다른 객체(의존성)를 외부에서 넣어 주는 방식을 가리킵니다. 이 프로젝트에서 실제로 쓰이는 형태는 다음과 같습니다.

`src/main/java/org/zerock/service/BoardServiceImpl.java`:

```java
@Service
@Log4j2
@RequiredArgsConstructor
public class BoardServiceImpl implements BoardService {

	private final BoardMapper mapper;

	@Override
	public void register(BoardDTO board) {
		log.info("register......" + board);
		mapper.insertSelectKey(board);
	}
	// ...
}
```

이 코드에는 생성자가 보이지 않습니다. Lombok 의 `@RequiredArgsConstructor` 가 컴파일 시점에 `final` 필드를 매개변수로 받는 생성자를 생성하기 때문입니다. 컴파일 후의 코드는 다음과 같은 형태입니다.

```java
public BoardServiceImpl(BoardMapper mapper) {
    this.mapper = mapper;
}
```

스프링 컨테이너는 `BoardServiceImpl` 을 만들 때 이 생성자를 호출하며, 매개변수 타입인 `BoardMapper` 에 해당하는 빈을 컨테이너 안에서 찾아 전달합니다. 생성자가 하나뿐인 클래스는 `@Autowired` 를 붙이지 않아도 스프링이 그 생성자를 사용합니다.

### 1.4 생성자 주입을 사용하는 이유

이 프로젝트의 서비스와 컨트롤러는 모두 생성자 주입을 사용합니다. 필드에 직접 `@Autowired` 를 붙이는 방식과 비교하면 다음과 같은 차이가 있습니다.

| 항목 | 생성자 주입 | 필드 주입 |
| :--- | :--- | :--- |
| 필드를 `final` 로 선언 | 가능 | 불가능 |
| 의존성 없이 객체 생성 | 불가능(컴파일 단계에서 막힘) | 가능(실행 중 `NullPointerException` 발생) |
| 테스트에서 가짜 객체 주입 | 생성자로 바로 전달 | 리플렉션이나 별도 도구 필요 |
| 순환 참조 발견 시점 | 컨텍스트 시작 시점 | 실행 중 |

다만 `CustomUserDetailsService` 는 예외적으로 세터 주입을 사용합니다.

`src/main/java/org/zerock/security/CustomUserDetailsService.java`:

```java
private MemberMapper memberMapper;

@Autowired
public void setMemberMapper(MemberMapper memberMapper) {
    this.memberMapper = memberMapper;
}
```

세터 주입은 스프링이 객체를 먼저 만든 다음 세터 메서드를 호출해 의존성을 넣는 방식입니다. 보안 관련 빈은 컨텍스트 초기화 순서가 얽히기 쉬우므로 객체 생성과 의존성 주입 시점을 분리하는 이 방식이 순환 참조를 피하는 데 유리합니다.

---

## 2. 빈(Bean)과 컨테이너

### 2.1 빈의 정의

빈(Bean)은 스프링 컨테이너가 생성하고 생명주기를 관리하는 객체입니다. 컨테이너에 빈을 등록하는 방법은 이 프로젝트에서 두 가지가 쓰입니다.

**방법 1: XML 에 직접 선언**

`root-context.xml`:

```xml
<bean id="dataSource"
      class="com.zaxxer.hikari.HikariDataSource"
      destroy-method="close">
    <constructor-arg ref="hikariConfig" />
</bean>
```

`id` 는 빈의 이름, `class` 는 만들 클래스, `<constructor-arg>` 는 생성자에 전달할 값입니다. `ref="hikariConfig"` 는 같은 컨테이너 안에 있는 `hikariConfig` 라는 이름의 빈을 전달하라는 의미입니다. `destroy-method="close"` 는 컨테이너가 종료될 때 `close()` 를 호출하라는 지시이며, 커넥션 풀이 보유한 연결을 반납하게 합니다.

**방법 2: 어노테이션과 컴포넌트 스캔**

```xml
<context:component-scan
    base-package="org.zerock.service,org.zerock.security,org.zerock.aop" />
```

`<context:component-scan>` 은 지정한 패키지 아래의 클래스를 훑어서 스테레오타입 어노테이션이 붙은 클래스를 빈으로 등록합니다. 스테레오타입 어노테이션이란 클래스의 역할을 표시하는 어노테이션을 가리키며, 이 프로젝트에서는 다음이 쓰입니다.

| 어노테이션 | 의미 | 사용 위치 |
| :--- | :--- | :--- |
| `@Controller` | 웹 요청을 처리하는 클래스 | `BoardController`, `MemberController`, `CommonController` |
| `@RestController` | JSON 등 데이터를 직접 반환하는 컨트롤러 | `ReplyController` |
| `@Service` | 비즈니스 로직을 담당하는 클래스 | `BoardServiceImpl`, `MemberServiceImpl`, `ReplyServiceImpl`, `CustomUserDetailsService` |

네 개는 모두 `@Component` 를 기반으로 하며, 스캔 대상이 된다는 점에서는 동일합니다. 서로 다른 이름을 쓰는 이유는 코드를 읽는 사람에게 역할을 알리고, 스프링이 계층별로 다른 처리를 적용할 수 있게 하기 위해서입니다.

참고로 `root-context.xml` 의 스캔 대상에 `org.zerock.aop` 가 포함되어 있으나 저장소에는 해당 패키지가 존재하지 않습니다. 스캔 대상 패키지가 없어도 오류는 발생하지 않으며, AOP 를 추가할 자리를 미리 지정해 둔 설정으로 보입니다.

### 2.2 빈의 기본 범위는 싱글턴입니다

스프링 컨테이너는 기본적으로 빈을 하나만 만들고 재사용합니다. `BoardServiceImpl` 인스턴스는 애플리케이션 전체에서 하나이며, 모든 요청이 같은 객체를 공유합니다.

이 사실에는 중요한 결과가 따릅니다. 싱글턴 빈에 요청별로 달라지는 상태를 필드로 저장하면 여러 요청이 서로의 값을 덮어쓰게 됩니다. 이 프로젝트의 서비스 클래스가 `final` 필드로 매퍼만 보관하고 다른 상태를 두지 않는 것은 그래서입니다.

---

## 3. 이 프로젝트의 컨테이너 계층 구조

### 3.1 컨테이너가 두 개인 이유

이 프로젝트는 스프링 컨테이너를 두 개 만듭니다.

```
[루트 컨텍스트 (Root ApplicationContext)]
  생성 주체: ContextLoaderListener
  설정 파일: root-context.xml, security-context.xml
  담긴 빈: DataSource, SqlSessionFactory, TransactionManager,
           Mapper 프록시, Service 구현체, 보안 필터 체인
        ▲
        │ 부모-자식 관계 (자식이 부모를 참조)
        │
[서블릿 컨텍스트 (WebApplicationContext)]
  생성 주체: DispatcherServlet
  설정 파일: servlet-context.xml
  담긴 빈: Controller, ViewResolver, MultipartResolver, 정적 리소스 핸들러
```

자식 컨테이너(서블릿 컨텍스트)의 빈은 부모 컨테이너(루트 컨텍스트)의 빈을 참조할 수 있습니다. 그래서 `BoardController` 는 루트 컨텍스트에 있는 `BoardService` 를 주입받을 수 있습니다. 반대 방향은 불가능하므로 루트 컨텍스트의 서비스는 컨트롤러를 참조할 수 없습니다.

이렇게 나누는 이유는 웹 계층과 비웹 계층을 분리하기 위해서입니다. 서비스와 데이터 접근 계층은 웹이 아닌 환경(배치 작업, 단위 테스트)에서도 그대로 사용할 수 있어야 하므로 웹 관련 빈과 섞이지 않는 편이 좋습니다. 실제로 이 프로젝트의 테스트 클래스는 `root-context.xml` 만 지정해 컨텍스트를 띄웁니다.

`src/test/java/org/zerock/db/DBTests.java`:

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
@Log4j2
class DBTests {
	@Autowired
	private DataSource dataSource;
	// ...
}
```

### 3.2 컴포넌트 스캔 대상이 나뉘어 있는 이유

`root-context.xml` 과 `servlet-context.xml` 의 스캔 대상은 겹치지 않습니다.

| 설정 파일 | 스캔 대상 패키지 |
| :--- | :--- |
| `root-context.xml` | `org.zerock.service`, `org.zerock.security`, `org.zerock.aop` |
| `servlet-context.xml` | `org.zerock.controller` |

두 파일이 같은 패키지를 스캔하면 같은 클래스가 양쪽 컨테이너에 각각 빈으로 등록되어 인스턴스가 두 개 생깁니다. 그 상태에서는 트랜잭션이나 보안 설정이 한쪽 인스턴스에만 적용되어 원인을 찾기 어려운 오류가 발생합니다. 스캔 범위를 명확히 나누는 것이 이 구조의 전제입니다.

### 3.3 컨테이너가 만들어지는 순서

`web.xml` 에 선언된 순서에 따라 다음과 같이 진행됩니다.

1. 톰캣이 WAR 를 배포하고 `web.xml` 을 읽습니다.
2. `ContextLoaderListener` 가 `contextConfigLocation` 컨텍스트 파라미터에 적힌 `root-context.xml` 과 `security-context.xml` 을 읽어 루트 컨텍스트를 생성합니다.
3. 필터들이 등록됩니다. `DelegatingFilterProxy` 는 이름이 `springSecurityFilterChain` 인 빈을 루트 컨텍스트에서 찾아 실제 필터 처리를 위임합니다.
4. `DispatcherServlet` 이 `load-on-startup=1` 설정에 따라 애플리케이션 시작 시점에 초기화되며, `servlet-context.xml` 을 읽어 자식 컨텍스트를 생성합니다.

`load-on-startup` 값이 없으면 서블릿은 첫 요청이 들어올 때 초기화됩니다. 그 경우 첫 사용자가 컨텍스트 생성 시간만큼 기다리게 되고, 설정 오류도 배포 시점이 아니라 첫 요청 시점에야 드러납니다. `1` 을 지정하면 배포 직후에 초기화되므로 오류를 빨리 발견할 수 있습니다.

---

## 4. 프로퍼티 플레이스홀더

`root-context.xml` 의 첫 부분에 다음 선언이 있습니다.

```xml
<context:property-placeholder />
```

이 선언은 XML 안의 `${...}` 표기를 외부 값으로 치환하는 기능을 활성화합니다. `location` 속성으로 프로퍼티 파일을 지정하지 않았으므로, 스프링의 `Environment` 가 제공하는 값, 즉 시스템 프로퍼티와 환경 변수에서 값을 찾습니다.

실제 사용 지점은 데이터소스 설정입니다.

```xml
<property name="jdbcUrl"
    value="${DB_URL:jdbc:mysql://localhost:3306/dcdb?serverTimezone=Asia/Seoul&amp;characterEncoding=UTF-8&amp;useUnicode=true}" />
<property name="username" value="${DB_USERNAME:dcdb}" />
<property name="password" value="${DB_PASSWORD:1234}" />
```

`${DB_URL:기본값}` 형식에서 콜론 뒤의 문자열은 기본값입니다. `DB_URL` 이라는 환경 변수가 정의되어 있으면 그 값을 쓰고, 없으면 콜론 뒤의 로컬 주소를 씁니다. 이 구조 덕분에 소스를 고치지 않고 환경 변수만 바꿔서 로컬 개발과 배포 환경을 전환할 수 있습니다.

XML 안에서 `&` 를 그대로 쓸 수 없으므로 `&amp;` 로 이스케이프한 점에 유의하시기 바랍니다. XML 파서는 `&` 를 엔티티 참조의 시작으로 해석하기 때문입니다.

---

## 5. 데이터베이스 초기화

```xml
<jdbc:initialize-database data-source="dataSource" ignore-failures="ALL">
    <jdbc:script location="classpath:db/schema.sql" />
</jdbc:initialize-database>
```

이 설정은 컨텍스트가 시작될 때 `src/main/resources/db/schema.sql` 을 실행합니다. `ignore-failures="ALL"` 은 스크립트 실행 중 발생하는 모든 오류를 무시하라는 뜻입니다.

`schema.sql` 은 `CREATE TABLE` 문만 담고 있으므로 테이블이 이미 존재하면 두 번째 실행부터는 오류가 발생합니다. `ignore-failures="ALL"` 이 그 오류를 무시하기 때문에 애플리케이션은 정상적으로 시작됩니다. 배포 환경에서 테이블을 미리 만들지 않아도 첫 실행에서 자동으로 생성되게 하려는 설정입니다.

이 방식에는 한 가지 주의점이 있습니다. 모든 오류를 무시하므로 스크립트에 문법 오류가 있어도 애플리케이션이 조용히 시작되고, 테이블이 만들어지지 않은 사실은 첫 쿼리 실행 시점에야 드러납니다. 운영 환경에서는 스키마 변경을 별도의 마이그레이션 도구로 관리하는 편이 안전합니다.

---

## 6. 관련 문서

- [[Spring-Web-MVC]] — 서블릿 컨텍스트에 등록되는 웹 계층 빈
- [[Transaction-Management]] — `<tx:annotation-driven>` 과 트랜잭션 프록시
- [[Lombok]] — `@RequiredArgsConstructor` 가 생성자를 만드는 과정
- [[Configuration-Files-Reference]] — 설정 파일 전체 해부
