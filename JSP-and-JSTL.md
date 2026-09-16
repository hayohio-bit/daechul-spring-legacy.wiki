# JSP 와 JSTL

이 문서는 JSP 뷰 작성 방식, JSTL 3.0 태그 라이브러리, EL 표현식, 그리고 이 프로젝트의 뷰 구조를 설명합니다.

---

## 1. JSP 의 동작

JSP(JavaServer Pages)는 HTML 안에 자바 코드를 넣어 동적 화면을 만드는 기술입니다.

톰캣은 JSP 파일을 다음 순서로 처리합니다.

```
list.jsp
   ↓ 최초 요청 시 변환
list_jsp.java   (HttpServlet 을 상속한 서블릿 소스)
   ↓ 컴파일
list_jsp.class
   ↓ 실행
HTML 출력
```

첫 요청에서 변환과 컴파일이 일어나므로 응답이 느리고, 이후 요청은 컴파일된 클래스를 재사용합니다. JSP 파일을 수정하면 톰캣이 변경을 감지해 다시 변환합니다.

JSP 가 결국 서블릿이므로, JSP 안에서 `request`, `response`, `session` 같은 객체를 별도 선언 없이 쓸 수 있습니다. 이를 내장 객체라고 부릅니다.

---

## 2. 뷰 파일 구조

```
src/main/webapp/WEB-INF/views/
├── home.jsp                  메인 페이지
├── customLogin.jsp           로그인 폼
├── accessError.jsp           접근 거부 안내
├── includes/
│   ├── header.jsp            공통 상단 (HTML 시작, 네비게이션)
│   └── footer.jsp            공통 하단 (HTML 종료)
├── board/
│   ├── list.jsp              게시글 목록
│   ├── get.jsp               게시글 상세 + 댓글
│   ├── register.jsp          글쓰기 폼
│   ├── modify.jsp            수정 폼
│   ├── view.jsp
│   └── write.jsp
└── member/
    ├── join.jsp              회원가입 폼
    └── update.jsp            회원정보 수정 폼
```

`board/view.jsp` 와 `board/write.jsp` 는 `BoardController` 의 어느 메서드와도 연결되지 않습니다. 컨트롤러가 반환하는 뷰 이름은 `list`, `get`, `modify`, `register` 뿐입니다. 마이그레이션 과정에서 남은 파일로 보입니다.

### 2.1 WEB-INF 아래에 두는 이유

서블릿 명세에 따라 `WEB-INF` 디렉터리의 내용은 브라우저가 URL 로 직접 요청할 수 없습니다. `/WEB-INF/views/board/list.jsp` 를 주소창에 입력해도 404 가 반환됩니다.

이 제약이 필요한 이유는 JSP 가 컨트롤러가 준비한 모델 데이터에 의존하기 때문입니다. `list.jsp` 는 `${list}` 와 `${pageMaker}` 를 사용하는데, 컨트롤러를 거치지 않으면 이 값들이 없어 화면이 깨지거나 오류가 노출됩니다.

`servlet-context.xml` 의 뷰 리졸버가 `WEB-INF` 경로를 붙이므로, 컨트롤러를 통한 접근만 가능합니다.

```xml
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/" />
    <property name="suffix" value=".jsp" />
</bean>
```

---

## 3. 지시자와 taglib

`src/main/webapp/WEB-INF/views/includes/header.jsp` 상단:

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ taglib uri="jakarta.tags.core" prefix="c" %>
<%@ taglib uri="http://www.springframework.org/security/tags" prefix="sec" %>
```

### 3.1 page 지시자

| 속성 | 값 | 의미 |
| :--- | :--- | :--- |
| `language` | `java` | 스크립트 언어 |
| `contentType` | `text/html; charset=UTF-8` | 응답의 `Content-Type` 헤더 |
| `pageEncoding` | `UTF-8` | JSP 파일 자체의 인코딩 |

두 인코딩 속성의 역할이 다릅니다. `pageEncoding` 은 톰캣이 JSP 파일을 읽을 때 사용할 인코딩이고, `contentType` 의 `charset` 은 브라우저에 알릴 응답 인코딩입니다. 둘 중 하나라도 빠지면 한글이 깨집니다.

### 3.2 JSTL 의 taglib URI

```jsp
<%@ taglib uri="jakarta.tags.core" prefix="c" %>
```

이 URI 는 JSTL 3.0(Jakarta EE 계열)의 것입니다. 구 버전과 비교하면 다음과 같습니다.

| JSTL 버전 | core 라이브러리 URI |
| :--- | :--- |
| 1.2 (javax) | `http://java.sun.com/jsp/jstl/core` |
| 2.0 이상 (jakarta) | `jakarta.tags.core` |

구 URI 를 그대로 쓰면 톰캣이 태그 라이브러리를 찾지 못해 JSP 컴파일이 실패합니다. 오래된 예제를 옮길 때 자주 발생하는 오류입니다.

다른 JSTL 라이브러리의 URI 도 같은 규칙을 따릅니다.

| 라이브러리 | URI | 접두사 관례 |
| :--- | :--- | :--- |
| core | `jakarta.tags.core` | `c` |
| formatting | `jakarta.tags.fmt` | `fmt` |
| functions | `jakarta.tags.functions` | `fn` |

`prefix` 는 태그를 쓸 때 붙일 이름이며 임의로 정할 수 있습니다. 관례를 따르는 편이 코드를 읽기 쉽습니다.

### 3.3 TLD 스캔 설정과의 관계

`META-INF/context.xml` 이 TLD 스캔 대상을 제한하고 있습니다.

```xml
<JarScanFilter defaultTldScan="false"
               tldScan="jstl*.jar,jakarta.servlet.jsp.jstl*.jar,spring-webmvc*.jar,spring-security-taglibs*.jar" />
```

새 태그 라이브러리를 추가할 때 이 목록에 JAR 이름 패턴을 넣지 않으면 taglib URI 를 해석하지 못합니다. 자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

---

## 4. EL 표현식

EL(Expression Language)은 `${...}` 형식으로 값을 출력하는 문법입니다.

### 4.1 속성 접근

```jsp
${board.title}
```

이 표현은 다음 순서로 해석됩니다.

1. `board` 라는 이름의 속성을 page, request, session, application 범위에서 차례로 찾습니다.
2. 찾은 객체의 `getTitle()` 메서드를 호출합니다.

컨트롤러가 `model.addAttribute("board", ...)` 로 담은 값은 request 범위에 들어가므로 접근할 수 있습니다.

`boolean` 타입은 `is` 로 시작하는 게터도 인식합니다. `${pageMaker.prev}` 는 `isPrev()` 를 호출합니다.

### 4.2 메서드 직접 호출

```jsp
<c:out value="${board.getCreatedDate()}" />
```

EL 3.0 부터 메서드를 직접 호출할 수 있습니다. `getCreatedDate()` 는 속성 이름 규칙(`createdDate`)으로도 접근할 수 있으므로 다음과 같이 써도 같습니다.

```jsp
<c:out value="${board.createdDate}" />
```

### 4.3 내장 객체

```jsp
<link rel="stylesheet" href="${pageContext.request.contextPath}/resources/css/main.css">
```

`pageContext.request.contextPath` 는 웹 애플리케이션의 컨텍스트 경로입니다. 애플리케이션이 `/myapp` 으로 배포되면 `/myapp` 을, 루트로 배포되면 빈 문자열을 반환합니다.

이 값을 앞에 붙이면 배포 경로가 바뀌어도 링크가 깨지지 않습니다.

**이 프로젝트에서의 혼용**: `header.jsp` 는 컨텍스트 경로를 사용하지만, `list.jsp` 와 `get.jsp` 의 일부 링크는 절대 경로를 직접 씁니다.

```jsp
<%-- header.jsp: 컨텍스트 경로 사용 --%>
<a href="${pageContext.request.contextPath}/board/list">게시판</a>

<%-- list.jsp: 절대 경로 --%>
<a href="/board/register" class="btn btn-primary">글쓰기</a>
```

이 프로젝트는 `Dockerfile` 에서 WAR 를 `ROOT.war` 로 배포하므로 컨텍스트 경로가 빈 문자열이 되어 두 방식의 결과가 같습니다.

```dockerfile
COPY --from=build /app/target/dc-sf-spring.war /usr/local/tomcat/webapps/ROOT.war
```

다른 경로로 배포하면 절대 경로로 작성된 링크가 모두 깨집니다. 컨텍스트 경로를 사용하는 방식으로 통일하는 편이 안전합니다.

### 4.4 연산자

```jsp
<c:if test="${board.replyCnt > 0}">
<c:if test="${pinfo.username eq board.writer}">
<a class="pagination-item ${pageMaker.cri.pageNum == num ? 'active' : ''}">
```

| 연산자 | 의미 |
| :--- | :--- |
| `==`, `eq` | 같음 |
| `!=`, `ne` | 다름 |
| `>`, `gt` | 큼 |
| `<`, `lt` | 작음 |
| `&&`, `and` | 논리곱 |
| `\|\|`, `or` | 논리합 |
| `empty` | `null` 이거나 비어 있음 |
| `조건 ? A : B` | 삼항 연산자 |

`eq` 같은 문자 형태를 쓰는 이유는 `<` 와 `>` 가 XML 마크업과 충돌할 수 있기 때문입니다. JSP 를 XML 문법(JSPX)으로 작성하는 경우 특히 필요합니다.

문자열 비교에 `==` 나 `eq` 를 쓸 수 있다는 점에 유의하시기 바랍니다. 자바에서는 `equals()` 를 써야 하지만, EL 은 내부적으로 `equals()` 를 호출합니다.

---

## 5. JSTL 태그

### 5.1 c:forEach

`board/list.jsp`:

```jsp
<c:forEach items="${list}" var="board">
    <tr>
        <td>${board.seq}</td>
        <td><c:out value="${board.title}" /></td>
        <td><c:out value="${board.writer}" /></td>
    </tr>
</c:forEach>
```

`items` 에 지정한 컬렉션을 순회하며, 각 원소를 `var` 에 지정한 이름으로 바인딩합니다.

숫자 범위를 순회하는 형태도 있습니다.

```jsp
<c:forEach var="num" begin="${pageMaker.startPage}" end="${pageMaker.endPage}">
    <a href="/board/list?pageNum=${num}&amount=${pageMaker.cri.amount}"
       class="pagination-item ${pageMaker.cri.pageNum == num ? 'active' : ''}">${num}</a>
</c:forEach>
```

페이지 번호 출력에 사용됩니다. `begin` 부터 `end` 까지 1씩 증가하며, `step` 속성으로 증가폭을 바꿀 수 있습니다.

`varStatus` 속성을 추가하면 반복 상태(인덱스, 첫 번째인지, 마지막인지)에 접근할 수 있습니다.

```jsp
<c:forEach items="${list}" var="board" varStatus="status">
    <td>${status.index}</td>   <%-- 0부터 --%>
    <td>${status.count}</td>   <%-- 1부터 --%>
    <c:if test="${status.last}">마지막</c:if>
</c:forEach>
```

### 5.2 c:if

```jsp
<c:if test="${board.replyCnt > 0}">
    <span style="color: var(--primary-color); font-size: 0.8em;">[${board.replyCnt}]</span>
</c:if>
```

조건이 참일 때만 내부를 출력합니다. JSTL 의 `c:if` 에는 `else` 가 없습니다. 분기가 필요하면 `c:choose` 를 씁니다.

```jsp
<c:choose>
    <c:when test="${empty list}">
        <p>게시글이 없습니다.</p>
    </c:when>
    <c:otherwise>
        <c:forEach items="${list}" var="board">...</c:forEach>
    </c:otherwise>
</c:choose>
```

### 5.3 c:out 과 XSS 방어

```jsp
<c:out value="${board.title}" />
```

`<c:out>` 은 값을 출력하면서 HTML 특수 문자를 이스케이프합니다.

| 입력 | 출력 |
| :--- | :--- |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |
| `"` | `&#034;` |
| `'` | `&#039;` |

이 처리가 XSS(Cross-Site Scripting) 공격을 막습니다. 게시글 제목에 `<script>alert(1)</script>` 를 입력했을 때, `${board.title}` 로 직접 출력하면 브라우저가 스크립트로 실행하지만 `<c:out>` 을 거치면 문자 그대로 표시됩니다.

**이 프로젝트의 적용 상황**

| 출력 대상 | 방식 | 이스케이프 |
| :--- | :--- | :---: |
| 게시글 제목 | `<c:out>` | 적용됨 |
| 게시글 작성자 | `<c:out>` | 적용됨 |
| 게시글 본문 | `<c:out>` | 적용됨 |
| 게시글 번호 | `${board.seq}` | 없음 |
| 조회수 | `${board.hit}` | 없음 |
| 댓글 내용 | 자바스크립트 문자열 결합 | **없음** |

정수 값은 특수 문자를 포함할 수 없으므로 이스케이프 없이 출력해도 문제가 되지 않습니다.

댓글은 JSP 가 아니라 자바스크립트가 렌더링하므로 `<c:out>` 의 보호를 받지 못합니다. 이는 실제 취약점이며 [[REST-API-Reference]] 와 [[Troubleshooting]] 에 정리해 두었습니다.

`escapeXml="false"` 를 지정하면 이스케이프를 끌 수 있으나, 사용자 입력에는 적용해서는 안 됩니다.

### 5.4 c:set

값을 변수에 저장합니다. 현재 프로젝트에서는 `<sec:authentication>` 의 `var` 속성이 유사한 역할을 합니다.

```jsp
<sec:authentication property="principal" var="pinfo" />
<c:if test="${pinfo.username eq board.writer}">
    <a href="/board/modify?seq=${board.seq}" class="btn btn-primary">수정하기</a>
</c:if>
```

인증 객체를 `pinfo` 라는 이름으로 저장한 뒤 작성자와 비교하여 수정 버튼의 표시 여부를 결정합니다.

---

## 6. 공통 레이아웃

### 6.1 include 지시자

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>
<%@ include file="../includes/header.jsp" %>

<div class="card">
    ...
</div>

<%@ include file="../includes/footer.jsp" %>
```

`<%@ include %>` 는 정적 포함(static include)입니다. JSP 를 서블릿으로 변환하기 전에 파일 내용을 그대로 삽입합니다. 두 파일이 하나의 서블릿으로 합쳐지므로 변수를 공유합니다.

`header.jsp` 는 HTML 문서의 시작부터 `<div class="container">` 여는 태그까지를 담고, `footer.jsp` 가 닫는 태그와 `</html>` 을 담습니다. 각 파일만으로는 HTML 이 완성되지 않고 합쳐졌을 때 성립하는 구조입니다.

`header.jsp` 에 taglib 선언이 있으므로 포함하는 쪽에서 다시 선언하지 않아도 `<c:...>` 와 `<sec:...>` 를 쓸 수 있습니다. 정적 포함이기 때문에 가능합니다.

### 6.2 동적 포함과의 차이

```jsp
<jsp:include page="../includes/header.jsp" />
```

`<jsp:include>` 는 동적 포함(dynamic include)이며, 요청 시점에 해당 JSP 를 별도로 실행하고 그 출력 결과를 삽입합니다.

| 항목 | `<%@ include %>` | `<jsp:include>` |
| :--- | :--- | :--- |
| 시점 | 변환 시 | 요청 시 |
| 결과 | 하나의 서블릿 | 별개의 서블릿 실행 |
| 변수 공유 | 가능 | 불가능 |
| taglib 선언 공유 | 가능 | 불가능 |
| 수정 반영 | 포함하는 쪽도 다시 변환 필요 | 즉시 반영 |

공통 레이아웃에는 정적 포함이 적합합니다. 다만 `header.jsp` 를 수정했을 때 이를 포함한 모든 JSP 가 다시 변환되어야 하는데, 톰캣이 그 변경을 감지하지 못하는 경우가 있습니다. 화면이 갱신되지 않으면 톰캣의 작업 디렉터리(`work/`)를 비우고 다시 시작해야 합니다.

### 6.3 레이아웃 프레임워크

이 프로젝트는 include 방식을 쓰지만, 페이지가 많아지면 Apache Tiles 나 SiteMesh 같은 레이아웃 프레임워크를 검토할 수 있습니다. 템플릿을 정의하고 본문만 갈아 끼우는 방식이므로 구조 변경이 쉬워집니다.

---

## 7. Spring Security 태그

```jsp
<%@ taglib uri="http://www.springframework.org/security/tags" prefix="sec" %>
```

이 URI 는 `jakarta` 전환과 무관하게 유지되었습니다. Spring 의 자체 태그 라이브러리이기 때문입니다.

### 7.1 sec:authorize

```jsp
<sec:authorize access="isAnonymous()">
    <a href="${pageContext.request.contextPath}/customLogin">로그인</a>
    <a href="${pageContext.request.contextPath}/member/join">회원가입</a>
</sec:authorize>

<sec:authorize access="isAuthenticated()">
    <span>환영합니다, <b><sec:authentication property="principal.member.name" /></b>님</span>
    <a href="${pageContext.request.contextPath}/member/update">회원정보 수정</a>
</sec:authorize>
```

`access` 에 지정한 표현식이 참일 때만 내부를 출력합니다. 표현식 문법은 `security-context.xml` 의 `<intercept-url access="...">` 와 같습니다.

### 7.2 sec:authentication

```jsp
<sec:authentication property="principal.member.name" />
```

인증 객체의 속성 값을 출력합니다. `principal.member.name` 은 `CustomUser.getMember().getName()` 호출로 해석됩니다.

`var` 속성을 쓰면 출력 대신 변수에 저장합니다.

```jsp
<sec:authentication property="principal" var="pinfo" />
```

`get.jsp` 가 이 방식으로 인증 객체를 저장한 뒤 작성자 비교에 사용합니다.

### 7.3 화면 제어는 보안이 아닙니다

보안 태그는 화면 표시만 제어합니다. 수정 버튼을 숨겨도 사용자가 `/board/modify?seq=1` 을 직접 입력하면 요청이 서버에 도달합니다.

실제 차단은 `<intercept-url>` 과 `@PreAuthorize` 가 담당합니다. 보안 태그는 사용자에게 사용할 수 없는 기능을 보여 주지 않는 역할만 맡습니다.

---

## 8. 폼과 CSRF 토큰

```jsp
<form name="logoutForm" action="${pageContext.request.contextPath}/customLogout"
      method="post" style="display:none">
    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
</form>
```

`${_csrf}` 는 Spring Security 가 요청 속성으로 제공하는 객체입니다.

| 속성 | 의미 |
| :--- | :--- |
| `parameterName` | 폼 파라미터로 보낼 때의 이름(기본값 `_csrf`) |
| `headerName` | 헤더로 보낼 때의 이름(기본값 `X-CSRF-TOKEN`) |
| `token` | 토큰 값 |

CSRF 가 활성화된 상태에서 POST 폼에 토큰을 넣지 않으면 403 응답을 받습니다. 회원가입, 로그인, 글쓰기 폼에 모두 이 입력란이 필요합니다.

로그아웃을 링크가 아니라 숨겨진 POST 폼으로 구현한 것도 CSRF 보호 때문입니다. GET 링크로는 토큰을 첨부할 수 없고, 공격자가 이미지 태그만으로 다른 사용자를 강제 로그아웃시킬 수 있습니다.

```jsp
<a href="javascript:document.logoutForm.submit()">로그아웃</a>
```

---

## 9. 스크립틀릿을 쓰지 않습니다

JSP 는 `<% ... %>` 안에 자바 코드를 직접 넣을 수 있습니다. 이를 스크립틀릿이라고 합니다.

```jsp
<%-- 권장되지 않는 방식 --%>
<%
    List<BoardDTO> list = (List<BoardDTO>) request.getAttribute("list");
    for (BoardDTO board : list) {
%>
    <tr><td><%= board.getTitle() %></td></tr>
<%
    }
%>
```

이 프로젝트의 JSP 에는 스크립틀릿이 없습니다. EL 과 JSTL 로만 작성되어 있습니다.

스크립틀릿을 피하는 이유는 다음과 같습니다.

- HTML 과 자바 코드가 섞여 읽기 어렵습니다.
- 비즈니스 로직이 화면 파일에 들어가 계층 분리가 무너집니다.
- 컴파일 오류가 실행 시점에야 드러납니다.
- 디자이너가 화면을 수정하기 어렵습니다.

EL 과 JSTL 로 표현할 수 없는 처리가 필요하다면, 컨트롤러에서 미리 계산해 모델에 담거나 DTO 에 메서드를 추가하는 방식이 낫습니다. `BoardDTO.getCreatedDate()` 가 그 예입니다.

---

## 10. 관련 문서

- [[Spring-Web-MVC]] — 뷰 리졸버
- [[Spring-Security]] — 보안 태그와 CSRF
- [[Jakarta-EE-and-Servlet]] — taglib URI 와 TLD 스캔
- [[Paging-Implementation]] — 페이지 번호 출력
- [[REST-API-Reference]] — 자바스크립트 렌더링 부분
