# Spring Security

이 문서는 Spring Security 6.2.5 의 동작 구조와, 이 프로젝트가 `security-context.xml` 및 `org.zerock.security` 패키지로 구성한 인증·인가 체계를 설명합니다.

---

## 1. 필터 기반 구조

Spring Security 는 서블릿 필터로 동작합니다. 필터는 서블릿보다 앞에서 요청을 가로채는 구성 요소이므로, 보안 검사가 `DispatcherServlet` 에 도달하기 전에 이루어집니다.

```
브라우저 요청
   ↓
CharacterEncodingFilter          (web.xml)
   ↓
springSecurityFilterChain        (web.xml → DelegatingFilterProxy)
   ↓  인증·인가 검사 통과 시에만 다음으로 진행
DispatcherServlet                (web.xml)
   ↓
Controller
```

### 1.1 DelegatingFilterProxy

`src/main/webapp/WEB-INF/web.xml`:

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

여기에 문제가 하나 있습니다. 필터는 서블릿 컨테이너(톰캣)가 생성하므로 스프링 빈이 아니며, 따라서 스프링이 관리하는 객체를 주입받을 수 없습니다. 그런데 Spring Security 의 실제 보안 로직은 스프링 빈으로 만들어집니다.

`DelegatingFilterProxy` 가 이 간극을 잇습니다. 톰캣이 만드는 얇은 필터이면서, 요청이 들어오면 스프링 루트 컨텍스트에서 자신의 `filter-name` 과 같은 이름의 빈을 찾아 실제 처리를 넘깁니다. 그래서 `<filter-name>` 값이 반드시 `springSecurityFilterChain` 이어야 합니다. Spring Security 의 XML 설정이 그 이름으로 빈을 등록하기 때문입니다.

`url-pattern` 이 `/*` 인 것도 의도적입니다. 정적 리소스를 포함한 모든 요청이 보안 필터를 거쳐야 접근 제어를 빠짐없이 적용할 수 있습니다.

### 1.2 보안 설정이 루트 컨텍스트에 있는 이유

`web.xml` 의 `contextConfigLocation` 을 보면 `security-context.xml` 이 루트 컨텍스트에 포함되어 있습니다.

```xml
<context-param>
    <param-name>contextConfigLocation</param-name>
    <param-value>
        /WEB-INF/spring/root-context.xml
        /WEB-INF/spring/security-context.xml
    </param-value>
</context-param>
```

필터는 `DispatcherServlet` 보다 먼저 초기화되고 먼저 실행되므로, 서블릿 컨텍스트가 아니라 루트 컨텍스트에 보안 빈이 있어야 `DelegatingFilterProxy` 가 찾을 수 있습니다.

---

## 2. security-context.xml 해부

`src/main/webapp/WEB-INF/spring/security-context.xml` 전문을 절별로 봅니다.

### 2.1 비밀번호 인코더

```xml
<bean id="bcryptPasswordEncoder" class="org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder" />
```

BCrypt 는 비밀번호를 저장하기 위해 설계된 해시 함수입니다. 일반 해시 함수와 구분되는 특징이 두 가지 있습니다.

**솔트(salt)를 자동으로 포함합니다.** 솔트란 해시를 계산할 때 비밀번호에 덧붙이는 무작위 값입니다. BCrypt 는 해시할 때마다 새 솔트를 만들어 결과 문자열 안에 함께 저장합니다. 그 결과 같은 비밀번호를 두 번 해시해도 결과 문자열이 서로 다릅니다. 미리 계산해 둔 해시 대조표(레인보우 테이블)로 원문을 역추적하는 공격이 무력해집니다.

**의도적으로 느립니다.** BCrypt 는 반복 횟수를 조절하는 비용 인자를 가지며, 기본값은 계산을 수백 밀리초 수준으로 만듭니다. 정상 로그인에서는 문제가 되지 않지만, 초당 수백만 번 시도해야 하는 무차별 대입 공격에는 큰 제약이 됩니다.

해시 결과는 다음과 같은 형태입니다.

```
$2a$10$N9qo8uLOickgx2ZMRZoMye.IjPeQEi2eGGEeP5BbCLxvCHOh8Jl6C
 │   │  └─ 솔트 22자 + 해시 31자
 │   └─ 비용 인자 (2^10 = 1024회 반복)
 └─ 알고리즘 식별자
```

솔트가 결과 안에 들어 있으므로 검증할 때 별도로 솔트를 보관할 필요가 없습니다. `matches(원문, 저장된해시)` 는 저장된 해시에서 솔트를 꺼내 원문을 같은 방식으로 해시한 뒤 비교합니다.

`schema.sql` 의 `password VARCHAR(200)` 은 60자인 BCrypt 해시를 담기에 충분한 길이입니다. 평문 비밀번호 길이에 맞춰 컬럼을 좁게 잡으면 해시가 잘려서 저장되어 로그인이 영구히 실패하므로, 해시 저장을 전제로 컬럼 길이를 정해야 합니다.

### 2.2 URL 별 접근 제어

```xml
<security:http request-matcher="ant">
    <!-- 공개 경로 -->
    <security:intercept-url pattern="/resources/**" access="permitAll()" />
    <security:intercept-url pattern="/customLogin" access="permitAll()" />
    <security:intercept-url pattern="/member/join" access="permitAll()" />
    <security:intercept-url pattern="/board/list" access="permitAll()" />
    <security:intercept-url pattern="/board/get" access="permitAll()" />
    <security:intercept-url pattern="/" access="permitAll()" />

    <!-- 인증 필요 경로 -->
    <security:intercept-url pattern="/board/register" access="isAuthenticated()" />
    <security:intercept-url pattern="/board/modify" access="isAuthenticated()" />
    <security:intercept-url pattern="/board/remove" access="isAuthenticated()" />
    <security:intercept-url pattern="/member/update" access="isAuthenticated()" />

    <!-- 나머지 전부 허용 -->
    <security:intercept-url pattern="/**" access="permitAll()" />
    ...
</security:http>
```

`<intercept-url>` 은 **위에서부터 순서대로** 검사하며 처음 일치하는 규칙을 적용하고 멈춥니다. 이 순서 의존성이 핵심입니다. 맨 아래의 `/**` = `permitAll()` 규칙을 맨 위로 옮기면 모든 요청이 그 규칙에 먼저 걸려서 아래의 인증 규칙이 전혀 적용되지 않습니다.

`request-matcher="ant"` 는 패턴을 Ant 스타일 경로 패턴으로 해석하라는 지정입니다. Spring Security 6 은 기본 매처를 변경했으므로, 기존 Ant 패턴 동작을 유지하려면 이 속성을 명시해야 합니다.

**이 설정의 보안상 특성**: 마지막의 `<intercept-url pattern="/**" access="permitAll()" />` 은 위의 규칙에 해당하지 않는 모든 경로를 공개합니다. XML 의 주석은 404 페이지와 파비콘 요청에서 로그인 페이지로 무한 리다이렉트되는 현상을 막기 위한 조치라고 밝히고 있습니다.

이 방식은 새로 추가하는 경로가 기본적으로 공개된다는 의미이기도 합니다. 보호가 필요한 경로를 추가할 때 `<intercept-url>` 규칙을 함께 추가하는 것을 잊으면 인증 없이 접근할 수 있게 됩니다. 기본값을 `authenticated()` 로 두고 공개 경로를 명시하는 방식이 실수에 더 강하지만, 이 프로젝트는 반대 방향을 선택했습니다. 그 대신 컨트롤러의 `@PreAuthorize` 가 두 번째 방어선을 형성합니다.

### 2.3 표현식의 의미

| 표현식 | 의미 |
| :--- | :--- |
| `permitAll()` | 인증 여부와 무관하게 허용합니다 |
| `isAuthenticated()` | 로그인한 사용자만 허용합니다. 자동 로그인(remember-me)으로 인증된 사용자도 포함됩니다 |
| `isAnonymous()` | 로그인하지 않은 사용자만 허용합니다 |
| `hasRole('MEMBER')` | `ROLE_MEMBER` 권한을 가진 사용자만 허용합니다 |

`hasRole` 은 인자에 `ROLE_` 접두사를 붙이지 않지만, 실제 권한 문자열에는 접두사가 있어야 합니다. `MemberServiceImpl` 이 가입 시 `ROLE_MEMBER` 를 저장하는 것은 그 규약에 맞춘 것입니다.

### 2.4 로그인과 로그아웃

```xml
<security:form-login login-page="/customLogin" />
<security:logout logout-url="/customLogout" invalidate-session="true"
                 delete-cookies="remember-me,JSESSION_ID" />
```

`login-page="/customLogin"` 은 기본 로그인 화면 대신 직접 만든 JSP 를 사용하겠다는 설정입니다. 인증되지 않은 사용자가 보호된 경로를 요청하면 이 주소로 리다이렉트됩니다.

주의할 점은 로그인 폼의 **제출 대상 주소는 `/login` 으로 유지된다**는 것입니다. `login-page` 는 화면을 보여 줄 주소만 바꾸며, 아이디와 비밀번호를 받아 인증을 처리하는 주소는 별도 설정이 없으면 `/login` 입니다. 이 처리는 Spring Security 필터가 직접 수행하므로 컨트롤러 메서드를 만들 필요가 없습니다. 실제로 `CommonController` 에는 `/customLogin` 을 GET 으로 받는 메서드만 있습니다.

```java
@GetMapping("/customLogin")
public void loginInput(String error, String logout, Model model) {
    if (error != null) {
        model.addAttribute("error", "Login Error Check Your Account");
    }
    if (logout != null) {
        model.addAttribute("logout", "Logout!!");
    }
}
```

인증에 실패하면 Spring Security 가 `/customLogin?error` 로 리다이렉트하므로 `error` 파라미터가 존재하게 되고, 위 메서드가 오류 메시지를 모델에 담습니다.

`delete-cookies` 속성에 `JSESSION_ID` 가 지정되어 있는데, 서블릿 컨테이너가 사용하는 세션 쿠키의 실제 이름은 `JSESSIONID` (밑줄 없음)입니다. 다만 `invalidate-session="true"` 가 세션 자체를 무효화하므로 로그아웃 동작 자체에는 영향이 없습니다.

### 2.5 자동 로그인

```xml
<security:remember-me data-source-ref="dataSource" token-validity-seconds="604800" />
```

`data-source-ref` 를 지정하면 토큰을 메모리가 아니라 데이터베이스에 저장하는 영속 방식이 사용됩니다. 저장 테이블은 `persistent_logins` 이며 `schema.sql` 에 정의되어 있습니다.

```sql
CREATE TABLE persistent_logins (
    username VARCHAR(64) NOT NULL,
    series VARCHAR(64) PRIMARY KEY,
    token VARCHAR(64) NOT NULL,
    last_used TIMESTAMP NOT NULL
);
```

테이블 이름과 컬럼 이름은 Spring Security 의 `JdbcTokenRepositoryImpl` 이 내부에 고정 SQL 로 가지고 있으므로 임의로 바꿀 수 없습니다.

`token-validity-seconds="604800"` 은 7일(60 × 60 × 24 × 7)입니다. 브라우저를 닫아도 7일 동안 로그인 상태가 유지됩니다.

영속 방식은 `series` 와 `token` 두 값을 쓰는 방식입니다. `series` 는 한 기기의 자동 로그인을 식별하는 고정 값이고, `token` 은 사용할 때마다 새로 발급되는 값입니다. 탈취된 쿠키가 사용되면 `token` 이 갱신되어 원래 사용자의 쿠키가 무효가 되고, 그때 서버가 `series` 에 해당하는 모든 토큰을 삭제하므로 탈취 사실을 탐지할 수 있습니다.

### 2.6 CSRF 보호

```xml
<security:csrf disabled="false"/>
```

CSRF(Cross-Site Request Forgery, 사이트 간 요청 위조)는 사용자가 로그인한 상태를 악용해 공격자가 준비한 페이지에서 의도하지 않은 요청을 보내게 하는 공격입니다. 브라우저가 쿠키를 자동으로 첨부하므로, 사용자가 모르는 사이에 인증된 요청이 전송됩니다.

Spring Security 는 상태를 변경하는 요청(POST, PUT, DELETE, PATCH)마다 서버가 발급한 무작위 토큰을 요구하여 이를 막습니다. 공격자의 페이지는 그 토큰 값을 알 수 없으므로 요청이 거부됩니다.

JSP 에서 토큰을 첨부하는 방식은 `includes/header.jsp` 에서 확인할 수 있습니다.

```jsp
<form name="logoutForm" action="${pageContext.request.contextPath}/customLogout"
      method="post" style="display:none">
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
</form>
```

`${_csrf}` 는 Spring Security 가 요청 속성으로 넣어 주는 객체입니다. 로그아웃이 링크가 아니라 POST 폼으로 구현된 것도 CSRF 보호 때문입니다. GET 링크로 로그아웃을 만들면 토큰을 첨부할 수 없고, 공격자가 이미지 태그만으로도 다른 사용자를 강제 로그아웃시킬 수 있습니다.

**AJAX 요청에서의 처리**: `resources/js/reply.js` 는 댓글 등록, 수정, 삭제에 POST, PUT, DELETE 를 사용합니다. CSRF 가 활성화된 상태에서 이 요청들이 성공하려면 토큰이 헤더에 포함되어야 합니다.

`src/main/webapp/WEB-INF/views/board/get.jsp` 가 이를 처리합니다.

```javascript
var csrfHeaderName = "${_csrf.headerName}";
var csrfTokenValue = "${_csrf.token}";

// Setup CSRF for AJAX
$(document).ajaxSend(function (e, xhr, options) {
    xhr.setRequestHeader(csrfHeaderName, csrfTokenValue);
});
```

`ajaxSend` 는 jQuery 가 AJAX 요청을 보내기 직전에 호출하는 전역 콜백입니다. 여기에서 헤더를 설정하므로 `reply.js` 의 모든 함수가 개별적으로 토큰을 첨부하지 않아도 됩니다.

이 설정 코드가 `.js` 파일이 아니라 JSP 안의 `<script>` 블록에 있는 것은 필연적입니다. 정적 `.js` 파일은 JSP 처리를 거치지 않으므로 `${_csrf.token}` 이 치환되지 않고 문자 그대로 남기 때문입니다. 토큰 값을 얻는 코드는 JSP 에, 요청을 보내는 코드는 `.js` 에 두는 현재의 분리가 이 제약에 맞는 구성입니다.

### 2.7 인증 관리자

```xml
<security:authentication-manager>
    <security:authentication-provider user-service-ref="customUserDetailsService">
        <security:password-encoder ref="bcryptPasswordEncoder" />
    </security:authentication-provider>
</security:authentication-manager>
```

인증 관리자는 "이 아이디와 비밀번호가 맞는가"를 판정하는 최상위 구성 요소입니다. 판정 자체는 인증 제공자(authentication-provider)에 위임하며, 인증 제공자는 사용자 정보를 `user-service-ref` 가 가리키는 서비스에서 가져옵니다.

`customUserDetailsService` 라는 이름은 `@Service("customUserDetailsService")` 로 지정된 빈 이름과 일치합니다. XML 에 별도의 `<bean>` 선언이 없어도 컴포넌트 스캔으로 등록된 빈을 이름으로 참조할 수 있습니다.

---

## 3. 사용자 정보 조회

### 3.1 UserDetailsService

`src/main/java/org/zerock/security/CustomUserDetailsService.java`:

```java
@Service("customUserDetailsService")
public class CustomUserDetailsService implements UserDetailsService {

    private MemberMapper memberMapper;

    @Autowired
    public void setMemberMapper(MemberMapper memberMapper) {
        this.memberMapper = memberMapper;
    }

    @Override
    public UserDetails loadUserByUsername(String userName) throws UsernameNotFoundException {
        MemberDTO vo = memberMapper.read(userName);

        if (vo == null) {
            throw new UsernameNotFoundException("User not found with username: " + userName);
        }

        return new CustomUser(vo);
    }
}
```

`UserDetailsService` 는 메서드가 하나뿐인 인터페이스입니다. 아이디를 받아 사용자 정보를 반환하는 일만 합니다.

여기에서 중요한 점은 **이 메서드가 비밀번호를 비교하지 않는다**는 것입니다. 데이터베이스에서 조회한 사용자 정보(해시된 비밀번호 포함)를 반환할 뿐이고, 입력한 비밀번호와의 대조는 인증 제공자가 `BCryptPasswordEncoder.matches()` 로 수행합니다. 두 역할이 분리되어 있으므로, 비밀번호 인코더를 다른 알고리즘으로 교체해도 이 클래스는 고치지 않아도 됩니다.

사용자를 찾지 못했을 때 `null` 을 반환하지 않고 `UsernameNotFoundException` 을 던지는 것도 인터페이스 규약입니다. `null` 을 반환하면 Spring Security 내부에서 `NullPointerException` 이 발생합니다.

### 3.2 CustomUser

`src/main/java/org/zerock/security/domain/CustomUser.java`:

```java
public class CustomUser extends User {

    private MemberDTO member;

    public CustomUser(MemberDTO vo) {
        super(vo.getId(), vo.getPassword(),
                vo.getAuthList() == null ? java.util.Collections.emptyList()
                        : vo.getAuthList().stream()
                                .map(auth -> new SimpleGrantedAuthority(auth.getRole()))
                                .collect(Collectors.toList()));

        this.member = vo;
    }

    public MemberDTO getMember() {
        return member;
    }
}
```

Spring Security 가 기본 제공하는 `User` 클래스는 아이디, 비밀번호, 권한 목록만 담습니다. 화면에 사용자의 이름이나 이메일을 표시하려면 그때마다 데이터베이스를 다시 조회해야 합니다.

`CustomUser` 는 `User` 를 상속하면서 `MemberDTO` 전체를 필드로 보관합니다. 그 결과 JSP 에서 추가 조회 없이 사용자 정보에 접근할 수 있습니다.

`includes/header.jsp`:

```jsp
<sec:authorize access="isAuthenticated()">
    <span>환영합니다, <b>
            <sec:authentication property="principal.member.name" />
        </b>님</span>
</sec:authorize>
```

`principal.member.name` 이라는 경로는 `CustomUser.getMember().getName()` 호출로 해석됩니다. `getMember()` 가 `public` 이어야 접근이 가능하며, 그래서 해당 게터가 정의되어 있습니다.

권한 목록 변환 과정은 다음과 같습니다. `MemberDTO.authList` 는 `member_roles` 테이블에서 조회한 `AuthDTO` 목록이고, 각 `AuthDTO.role` 값(`ROLE_MEMBER`)을 `SimpleGrantedAuthority` 로 감싸 Spring Security 가 이해하는 권한 객체로 바꿉니다. `authList` 가 `null` 인 경우를 빈 목록으로 처리하는 조건식은 권한이 없는 사용자에서 `NullPointerException` 이 발생하는 것을 막습니다.

### 3.3 권한 정보를 담는 조회 쿼리

`src/main/resources/mapper/MemberMapper.xml`:

```xml
<resultMap type="org.zerock.dto.MemberDTO" id="memberMap">
    <id property="id" column="id"/>
    <result property="password" column="password"/>
    <result property="name" column="name"/>
    ...
    <collection property="authList" resultMap="authMap"></collection>
</resultMap>

<select id="read" resultMap="memberMap">
    SELECT
      mem.id, password, name, email, enabled, regdate, phone, auth.role
    FROM
      members mem LEFT OUTER JOIN member_roles auth on mem.id = auth.id
    WHERE mem.id = #{id}
</select>
```

회원 한 명이 여러 권한을 가질 수 있으므로 조인 결과는 여러 행이 됩니다. `<collection>` 은 그 여러 행을 하나의 `MemberDTO` 와 그 안의 `authList` 로 묶습니다. 이 동작은 `<id>` 요소가 지정한 컬럼(`id`)을 기준으로 같은 행을 판별하기 때문에 가능합니다. `<id>` 를 빼면 MyBatis 가 행을 구분하지 못해 회원 객체가 권한 수만큼 중복 생성됩니다.

`LEFT OUTER JOIN` 을 쓴 것은 권한이 하나도 없는 회원도 조회되게 하기 위해서입니다. `INNER JOIN` 이면 권한이 없는 회원은 결과에서 빠져 로그인 자체가 불가능해집니다.

---

## 4. 회원 가입과 권한 부여

`src/main/java/org/zerock/service/MemberServiceImpl.java`:

```java
@Transactional
@Override
public boolean join(MemberDTO member) {
    if (mapper.idCheck(member.getId()) > 0) {
        return false;
    }

    member.setPassword(passwordEncoder.encode(member.getPassword()));
    mapper.insert(member);

    AuthDTO auth = new AuthDTO();
    auth.setId(member.getId());
    auth.setRole("ROLE_MEMBER");
    mapper.insertAuth(auth);

    return true;
}
```

이 메서드는 다음 순서로 동작합니다.

1. 아이디 중복을 확인하고, 이미 있으면 `false` 를 반환합니다.
2. 평문 비밀번호를 BCrypt 해시로 교체합니다. 데이터베이스에는 해시만 저장됩니다.
3. `members` 테이블에 회원을 삽입합니다.
4. `member_roles` 테이블에 `ROLE_MEMBER` 권한을 삽입합니다.

`@Transactional` 이 필요한 이유는 3번과 4번이 별개의 INSERT 이기 때문입니다. 3번만 성공하고 4번이 실패하면 권한 없는 회원이 만들어져 로그인은 되지만 아무 권한도 없는 상태가 됩니다. 트랜잭션으로 묶으면 둘 다 성공하거나 둘 다 취소됩니다.

중복 확인 후 삽입 사이에는 경쟁 조건이 존재합니다. 두 사용자가 같은 아이디로 동시에 가입을 시도하면 양쪽 모두 중복 확인을 통과한 뒤 삽입을 시도할 수 있습니다. 이 경우 `members.id` 가 기본 키이므로 뒤늦은 삽입이 데이터베이스 제약 위반으로 실패하며, 트랜잭션이 롤백됩니다. 즉 데이터 정합성은 데이터베이스 제약이 최종적으로 보장합니다.

비밀번호 수정 처리에도 같은 인코딩이 적용됩니다.

```java
@Transactional
@Override
public boolean modify(MemberDTO member) {
    if (member.getPassword() != null && !member.getPassword().isEmpty()) {
        member.setPassword(passwordEncoder.encode(member.getPassword()));
    }
    return mapper.update(member) == 1;
}
```

비밀번호 입력란이 비어 있으면 인코딩을 건너뛰고, `MemberMapper.xml` 의 동적 SQL 이 `password` 컬럼을 UPDATE 문에서 제외합니다. 빈 문자열을 해시해서 저장하면 기존 비밀번호가 사라지므로 이 분기가 필요합니다.

---

## 5. 메서드 보안 설정

### 5.1 현재 설정

`servlet-context.xml`:

```xml
<security:global-method-security pre-post-annotations="enabled" />
```

이 선언이 `@PreAuthorize` 와 `@PostAuthorize` 를 활성화합니다.

### 5.2 사용 중단된 요소라는 점

Spring Security 공식 문서(6.5 버전 기준)는 다음과 같이 명시합니다. `@EnableGlobalMethodSecurity` 어노테이션과 `<global-method-security>` XML 요소는 사용 중단되었으며, 각각 `@EnableMethodSecurity` 와 `<method-security>` 로 대체되었습니다. 새 요소는 내부적으로 `AuthorizationManager` 를 사용하고, pre-post 어노테이션을 기본으로 활성화합니다.

```xml
<!-- 현재 -->
<security:global-method-security pre-post-annotations="enabled" />

<!-- 권장 -->
<security:method-security />
```

속성 이름도 달라졌으므로 교체할 때 주의해야 합니다. 구 요소는 `pre-post-annotations="enabled"` 를, 신 요소는 `pre-post-enabled="true"` 를 씁니다. 다만 신 요소는 pre-post 를 기본으로 켜므로 속성을 생략해도 됩니다.

사용 중단 상태여도 현재 버전에서 동작은 하므로 기능에 문제는 없습니다. 향후 버전에서 제거될 수 있다는 점이 교체 이유입니다.

### 5.3 메서드 보안 설정이 servlet-context.xml 에 있어야 하는 이유

`@PreAuthorize` 는 AOP 프록시로 구현됩니다. 프록시는 대상 빈이 등록된 컨테이너에서 생성되므로, 컨트롤러에 붙은 `@PreAuthorize` 를 동작시키려면 컨트롤러가 등록된 서블릿 컨텍스트에 메서드 보안 설정이 있어야 합니다. 루트 컨텍스트에만 선언하면 서비스 계층에는 적용되지만 컨트롤러에는 적용되지 않습니다.

### 5.4 실제 사용 예

`BoardController`:

```java
@GetMapping("/register")
@PreAuthorize("isAuthenticated()")
public void register() {
}

@PreAuthorize("principal.username == #board.writer")
@PostMapping("/modify")
public String modify(BoardDTO board, @ModelAttribute("cri") Criteria cri, RedirectAttributes rttr) { ... }

@PreAuthorize("principal.username == #writer")
@PostMapping("/remove")
public String remove(@RequestParam("seq") int seq, Criteria cri, RedirectAttributes rttr, String writer) { ... }
```

표현식의 구성 요소는 다음과 같습니다.

- `principal` — 현재 인증된 사용자 객체입니다. 이 프로젝트에서는 `CustomUser` 인스턴스이며, `principal.username` 은 `getUsername()` 호출 결과인 로그인 아이디입니다.
- `#board` — 메서드 파라미터를 참조하는 문법입니다. `#` 뒤에 파라미터 이름을 적습니다. `#board.writer` 는 `board.getWriter()` 를 호출합니다.

`principal.username == #board.writer` 는 "로그인한 사용자의 아이디가 수정하려는 글의 작성자와 같은가"를 검사합니다. 다른 사람의 글을 수정하려는 요청은 접근 거부됩니다.

`#` 으로 파라미터를 참조하려면 컴파일 시점에 파라미터 이름이 보존되어야 합니다. `pom.xml` 의 `-parameters` 컴파일 인자가 그 조건을 만족시킵니다. 이 옵션이 없으면 파라미터 이름이 `arg0` 으로 바뀌어 `#board` 를 찾지 못합니다.

### 5.5 `#writer` 방식의 취약점

`remove` 메서드의 표현식에 주의가 필요합니다.

```java
@PreAuthorize("principal.username == #writer")
@PostMapping("/remove")
public String remove(@RequestParam("seq") int seq, Criteria cri, RedirectAttributes rttr, String writer) {
    if (service.remove(seq)) { ... }
}
```

`writer` 는 요청 파라미터로 전달받는 값이고, 삭제 대상은 `seq` 입니다. 두 값의 일치 여부는 검증되지 않습니다. 즉 공격자가 자신의 아이디를 `writer` 로 보내면서 다른 사람의 글 번호를 `seq` 로 보내면, `principal.username == #writer` 조건은 통과하고 삭제는 남의 글에 적용됩니다.

안전한 방식은 파라미터가 아니라 데이터베이스에 저장된 작성자를 기준으로 검사하는 것입니다. 서비스 계층에서 글을 조회해 작성자를 확인하거나, `@PostAuthorize` 또는 삭제 SQL 의 `WHERE` 절에 작성자 조건을 추가하는 방법이 있습니다.

```sql
DELETE FROM board WHERE seq = #{seq} AND writer = #{writer}
```

`modify` 메서드도 같은 구조입니다. `#board.writer` 는 폼에서 전송된 값이므로 조작이 가능합니다. 이 부분은 [[Troubleshooting]] 에도 기록해 두었습니다.

---

## 6. JSP 에서의 보안 태그

`includes/header.jsp` 상단:

```jsp
<%@ taglib uri="http://www.springframework.org/security/tags" prefix="sec" %>
```

| 태그 | 용도 |
| :--- | :--- |
| `<sec:authorize access="isAnonymous()">` | 로그인하지 않은 사용자에게만 내부 내용을 보여 줍니다 |
| `<sec:authorize access="isAuthenticated()">` | 로그인한 사용자에게만 보여 줍니다 |
| `<sec:authentication property="principal.member.name" />` | 인증 객체의 속성 값을 출력합니다 |

```jsp
<sec:authorize access="isAnonymous()">
    <a href="${pageContext.request.contextPath}/customLogin">로그인</a>
    <a href="${pageContext.request.contextPath}/member/join">회원가입</a>
</sec:authorize>
<sec:authorize access="isAuthenticated()">
    <span>환영합니다, <b><sec:authentication property="principal.member.name" /></b>님</span>
    <a href="${pageContext.request.contextPath}/member/update">회원정보 수정</a>
    ...
</sec:authorize>
```

이 태그들은 화면 표시를 제어할 뿐 실제 접근을 막지는 않습니다. 버튼을 숨겨도 사용자가 URL 을 직접 입력하면 요청이 서버에 도달합니다. 실제 차단은 `<intercept-url>` 과 `@PreAuthorize` 가 담당하며, 보안 태그는 사용자에게 불필요한 선택지를 보여 주지 않는 역할만 맡습니다. 화면에서 숨긴 것으로 보안이 확보되었다고 판단해서는 안 됩니다.

---

## 7. Spring Security 6 에 필요한 추가 빈

`root-context.xml` 에 다음 두 빈이 선언되어 있습니다.

```xml
<bean id="mvcHandlerMappingIntrospector" class="org.springframework.web.servlet.handler.HandlerMappingIntrospector"/>
<bean id="webSecurityExpressionHandler" class="org.springframework.security.web.access.expression.DefaultWebSecurityExpressionHandler"/>
```

`HandlerMappingIntrospector` 는 요청 URL 이 어느 핸들러에 매핑되는지 조회하는 도구입니다. Spring Security 6 의 XML 설정이 `mvcHandlerMappingIntrospector` 라는 이름의 빈을 요구하는데, 이는 보안 규칙의 URL 패턴을 MVC 의 매핑 규칙과 같은 방식으로 해석하기 위해서입니다. 이 빈이 없으면 컨텍스트 시작 시점에 해당 이름의 빈을 찾을 수 없다는 오류가 발생합니다.

빈 이름이 정확히 `mvcHandlerMappingIntrospector` 여야 합니다. Spring Security 의 설정 파서가 그 문자열로 빈을 찾기 때문입니다.

---

## 8. 접근 거부 처리

`CommonController`:

```java
@GetMapping("/accessError")
public void accessDenied(Authentication auth, Model model) {
    log.info("access Denied : " + auth);
    model.addAttribute("msg", "Access Denied");
}
```

`/accessError` 를 처리하는 메서드와 `accessError.jsp` 가 준비되어 있습니다. 다만 현재 `security-context.xml` 에는 이 주소를 접근 거부 페이지로 지정하는 `<security:access-denied-handler>` 설정이 없습니다. 설정을 추가하려면 다음 요소를 `<security:http>` 안에 넣습니다.

```xml
<security:access-denied-handler error-page="/accessError" />
```

현재 상태에서 인가 실패가 발생하면 Spring Security 의 기본 처리에 따라 403 응답이 반환됩니다.

---

## 9. 관련 문서

- [[Configuration-Files-Reference]] — 설정 파일 전체 해부
- [[Database-Schema]] — `members`, `member_roles`, `persistent_logins` 테이블
- [[Spring-AOP]] — `@PreAuthorize` 를 구현하는 프록시
- [[JSP-and-JSTL]] — 보안 태그를 포함한 뷰 작성
- [[Troubleshooting]] — 보안 설정에서 자주 발생하는 오류
