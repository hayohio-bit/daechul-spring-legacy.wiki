# 요청 처리 흐름

이 문서는 HTTP 요청 하나가 응답이 되기까지 거치는 경로를, 이 프로젝트의 실제 코드로 추적합니다.

---

## 1. 애플리케이션 시작 순서

요청을 처리하려면 먼저 애플리케이션이 준비되어야 합니다.

```
1. 톰캣이 ROOT.war 를 webapps 에 풀고 WEB-INF/web.xml 을 읽습니다
        ↓
2. ContextLoaderListener 가 루트 컨텍스트를 생성합니다
   - root-context.xml 을 읽습니다
     · HikariCP 데이터소스
     · MyBatis SqlSessionFactory, 매퍼 프록시
     · DataSourceTransactionManager
     · org.zerock.service, org.zerock.security 컴포넌트 스캔
     · schema.sql 실행
   - security-context.xml 을 읽습니다
     · BCryptPasswordEncoder
     · springSecurityFilterChain
     · 인증 관리자
        ↓
3. 필터가 등록됩니다
   - characterEncodingFilter
   - springSecurityFilterChain (DelegatingFilterProxy)
        ↓
4. DispatcherServlet 이 초기화됩니다 (load-on-startup=1)
   - servlet-context.xml 을 읽어 자식 컨텍스트를 생성합니다
     · org.zerock.controller 컴포넌트 스캔
     · InternalResourceViewResolver
     · 정적 리소스 핸들러
     · 메시지 컨버터 (Jackson 포함)
   - URL 과 핸들러 메서드의 대응표를 만듭니다
```

이 단계가 끝나야 요청을 받을 수 있습니다. 배포 환경의 콜드스타트 시간 대부분이 이 과정에 소요됩니다.

---

## 2. 게시글 목록 조회

브라우저가 `GET /board/list?pageNum=2&amount=10` 을 요청한 경우입니다.

### 2.1 전체 경로

```
브라우저
  │ GET /board/list?pageNum=2&amount=10
  ▼
톰캣 (Connector → 요청 스레드 할당)
  │
  ▼
CharacterEncodingFilter
  │ 요청·응답 인코딩을 UTF-8 로 설정
  ▼
springSecurityFilterChain
  │ security-context.xml 의 규칙을 위에서부터 검사
  │ /board/list → permitAll() 이므로 통과
  ▼
DispatcherServlet
  │ RequestMappingHandlerMapping 이 핸들러를 조회
  │ → BoardController.list(Criteria, Model)
  ▼
RequestMappingHandlerAdapter
  │ 파라미터 바인딩
  │   Criteria cri ← new Criteria() 후 setPageNum(2), setAmount(10)
  │   Model model  ← 빈 모델 생성
  ▼
BoardController.list()
  │ service.getList(cri) 호출
  ▼
BoardService 프록시 (CGLIB / JDK 동적 프록시)
  │ @Transactional 이 없으므로 그대로 통과
  ▼
BoardServiceImpl.getList()
  │ mapper.getListWithPaging(cri) 호출
  ▼
BoardMapper 프록시 (MyBatis 동적 프록시)
  │ org.zerock.mapper.BoardMapper.getListWithPaging 으로 SQL 문 조회
  ▼
MyBatis
  │ HikariCP 에서 커넥션을 빌림
  │ SELECT * FROM board WHERE delflag = false ORDER BY seq DESC LIMIT 10, 10
  │ 결과를 List<BoardDTO> 로 매핑
  │ 커넥션 반납
  ▼
BoardController.list()
  │ model.addAttribute("list", 결과)
  │ service.getTotal(cri) 호출 → SELECT COUNT(*) ...
  │ model.addAttribute("pageMaker", new PageDTO(cri, total))
  │ 반환 타입이 void → 뷰 이름을 요청 URL 에서 유추: "board/list"
  ▼
InternalResourceViewResolver
  │ "/WEB-INF/views/" + "board/list" + ".jsp"
  ▼
톰캣 JSP 엔진
  │ list.jsp 를 서블릿으로 변환·컴파일·실행
  │ header.jsp 와 footer.jsp 를 정적 포함
  │ ${list}, ${pageMaker} 를 요청 속성에서 읽어 HTML 생성
  ▼
브라우저 (HTML 렌더링)
  │
  │ CSS·JS·이미지에 대한 추가 요청 발생
  ▼
DispatcherServlet → <mvc:resources> 핸들러 → 파일 직접 응답
```

### 2.2 단계별 코드

**1) 컨트롤러 진입**

```java
@Controller
@RequestMapping("/board/*")
public class BoardController {

  @GetMapping("/list")
  public void list(Criteria cri, Model model) {
    log.info("list: " + cri);
    model.addAttribute("list", service.getList(cri));

    int total = service.getTotal(cri);
    log.info("total: " + total);
    model.addAttribute("pageMaker", new PageDTO(cri, total));
  }
}
```

클래스의 `@RequestMapping("/board/*")` 와 메서드의 `@GetMapping("/list")` 가 결합해 `/board/list` 에 매핑됩니다.

**2) 파라미터 바인딩**

`Criteria` 는 어노테이션이 없는 일반 클래스입니다. 스프링이 기본 생성자로 객체를 만들고, 요청 파라미터와 이름이 같은 세터를 호출합니다.

```java
public Criteria() {
    this(1, 10);   // 파라미터가 없는 요청에 대비한 기본값
}
```

**3) 서비스와 매퍼**

```java
@Override
public List<BoardDTO> getList(Criteria cri) {
    log.info("get List with criteria: " + cri);
    return mapper.getListWithPaging(cri);
}
```

```xml
<select id="getListWithPaging" resultType="org.zerock.dto.BoardDTO">
    <![CDATA[
    SELECT * FROM board WHERE delflag = false ORDER BY seq DESC LIMIT #{skip}, #{amount}
    ]]>
</select>
```

`#{skip}` 은 `Criteria.getSkip()` 의 반환값입니다. `pageNum=2, amount=10` 이면 `(2-1) * 10 = 10` 이므로 `LIMIT 10, 10` 이 실행됩니다.

**4) 뷰 이름 유추**

메서드의 반환 타입이 `void` 이므로 스프링이 요청 경로에서 뷰 이름을 유추합니다. 요청이 `/board/list` 였으므로 뷰 이름은 `board/list` 가 됩니다.

**5) JSP 렌더링**

```jsp
<c:forEach items="${list}" var="board">
    <tr>
        <td>${board.seq}</td>
        <td><c:out value="${board.title}" /></td>
    </tr>
</c:forEach>
```

`${list}` 는 컨트롤러가 `model.addAttribute("list", ...)` 로 담은 값입니다. 모델의 값은 `HttpServletRequest` 의 속성으로 설정되므로 포워드된 JSP 에서 접근할 수 있습니다.

---

## 3. 게시글 등록

브라우저가 `POST /board/register` 를 요청한 경우입니다.

### 3.1 전체 경로

```
브라우저 (register.jsp 폼 제출)
  │ POST /board/register
  │ title=제목&content=내용&writer=user01&_csrf=토큰
  ▼
CharacterEncodingFilter
  │ 본문 인코딩 UTF-8 설정 (이 시점 이전에 본문을 읽으면 안 됩니다)
  ▼
springSecurityFilterChain
  │ CSRF 토큰 검증 → 불일치 시 403
  │ /board/register → isAuthenticated() 검사 → 미인증 시 /customLogin 으로 리다이렉트
  ▼
DispatcherServlet → BoardController.register(BoardDTO, RedirectAttributes)
  ▼
메서드 보안 프록시
  │ @PreAuthorize("isAuthenticated()") 평가
  │ 거짓이면 AccessDeniedException, 대상 메서드는 호출되지 않음
  ▼
BoardController.register()
  │ service.register(board)
  ▼
BoardServiceImpl.register()
  │ mapper.insertSelectKey(board)
  ▼
MyBatis
  │ INSERT INTO board (writer, title, content) VALUES (?, ?, ?)
  │ SELECT LAST_INSERT_ID()  → board.setSeq(새번호)
  ▼
BoardController.register()
  │ rttr.addFlashAttribute("result", board.getSeq())
  │ return "redirect:/board/list"
  ▼
DispatcherServlet
  │ HTTP 302, Location: /board/list
  ▼
브라우저
  │ GET /board/list 재요청 (2절의 흐름 반복)
```

### 3.2 POST-Redirect-GET

```java
@PostMapping("/register")
@PreAuthorize("isAuthenticated()")
public String register(BoardDTO board, RedirectAttributes rttr) {
    service.register(board);
    rttr.addFlashAttribute("result", board.getSeq());
    return "redirect:/board/list";
}
```

등록 처리 후 화면을 직접 반환하지 않고 리다이렉트합니다.

직접 반환하면 브라우저의 주소는 여전히 `POST /board/register` 이므로, 사용자가 새로 고침을 누를 때 브라우저가 같은 POST 를 다시 전송합니다. 글이 중복 등록됩니다.

리다이렉트를 끼워 넣으면 최종 주소가 `GET /board/list` 가 되어, 새로 고침이 목록 조회만 반복합니다.

### 3.3 `insertSelectKey` 가 글 번호를 채우는 과정

```xml
<insert id="insertSelectKey">
    <selectKey keyProperty="seq" order="AFTER" resultType="int">
      SELECT LAST_INSERT_ID()
    </selectKey>
    INSERT INTO board (writer, title, content) VALUES (#{writer}, #{title}, #{content})
</insert>
```

`register()` 의 반환 타입이 `void` 인데도 컨트롤러에서 `board.getSeq()` 로 새 번호를 얻을 수 있습니다. `<selectKey>` 가 전달된 `board` 객체의 `seq` 필드를 직접 채우기 때문입니다.

자세한 내용은 [[MyBatis]] 의 "selectKey" 절에 있습니다.

---

## 4. 로그인

브라우저가 로그인 폼을 제출한 경우입니다.

```
브라우저 (customLogin.jsp)
  │ POST /login
  │ username=user01&password=비밀번호&_csrf=토큰
  ▼
springSecurityFilterChain
  │ UsernamePasswordAuthenticationFilter 가 /login 을 가로챕니다
  │ (이 경로는 Spring Security 가 처리하므로 컨트롤러가 없습니다)
  ▼
AuthenticationManager
  ▼
DaoAuthenticationProvider
  │
  ├─ 1) CustomUserDetailsService.loadUserByUsername("user01")
  │       ▼
  │     MemberMapper.read("user01")
  │       ▼
  │     SELECT mem.id, password, name, ..., auth.role
  │     FROM members mem LEFT OUTER JOIN member_roles auth ON mem.id = auth.id
  │     WHERE mem.id = ?
  │       ▼
  │     <collection> 이 여러 행을 MemberDTO 하나 + authList 로 묶습니다
  │       ▼
  │     new CustomUser(vo)  — MemberDTO 전체를 보관
  │
  └─ 2) BCryptPasswordEncoder.matches(입력비밀번호, 저장된해시)
          ▼
        저장된 해시에서 솔트를 꺼내 입력값을 같은 방식으로 해시하고 비교
  ▼
성공 → SecurityContext 에 인증 객체 저장, 세션에 보관
  │ 원래 요청하려던 주소 또는 / 로 리다이렉트
실패 → /customLogin?error 로 리다이렉트
  ▼
CommonController.loginInput(error, logout, Model)
  │ error 파라미터가 있으므로 오류 메시지를 모델에 추가
  ▼
customLogin.jsp
```

### 4.1 인증 후의 화면

```jsp
<sec:authorize access="isAuthenticated()">
    <span>환영합니다, <b>
        <sec:authentication property="principal.member.name" />
    </b>님</span>
</sec:authorize>
```

`principal.member.name` 은 `CustomUser.getMember().getName()` 호출로 해석됩니다. `CustomUser` 가 `MemberDTO` 전체를 보관하므로 데이터베이스를 다시 조회하지 않고 이름을 표시할 수 있습니다.

자세한 내용은 [[Spring-Security]] 에 있습니다.

---

## 5. 댓글 등록 (AJAX)

게시글 상세 화면에서 댓글을 등록하는 경우입니다.

```
브라우저 (get.jsp 의 자바스크립트)
  │ replyService.add({bno, replyText, replyer}, callback, error)
  ▼
jQuery $.ajax
  │ $(document).ajaxSend 콜백이 CSRF 헤더를 설정
  │ POST /replies/new
  │ Content-Type: application/json; charset=utf-8
  │ X-CSRF-TOKEN: 토큰값
  │ 본문: {"bno":12,"replyText":"내용","replyer":"user01"}
  ▼
CharacterEncodingFilter
  ▼
springSecurityFilterChain
  │ CSRF 토큰을 헤더에서 확인 → 불일치 시 403
  │ /replies/** 는 마지막 규칙의 permitAll() 에 해당
  ▼
DispatcherServlet
  │ consumes="application/json" 조건 확인 → 불일치 시 415
  │ Jackson 메시지 컨버터가 JSON 을 ReplyDTO 로 변환
  ▼
메서드 보안 프록시
  │ @PreAuthorize("isAuthenticated()") 평가
  ▼
ReplyController.create(ReplyDTO)
  │ service.register(vo)
  ▼
트랜잭션 프록시
  │ @Transactional → 커넥션 획득, setAutoCommit(false)
  ▼
ReplyServiceImpl.register()
  │ boardMapper.updateReplyCnt(bno, 1)   → UPDATE board SET replyCnt = replyCnt + 1
  │ mapper.insert(vo)                    → INSERT INTO reply ...
  ▼
트랜잭션 프록시
  │ 정상 종료 → commit
  │ 예외 발생 → rollback
  ▼
ReplyController
  │ insertCount == 1 → ResponseEntity<>("success", HttpStatus.OK)
  │ 그 외          → ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR)
  ▼
브라우저 (success 콜백)
  │ showList(1) 로 댓글 목록을 다시 조회하여 화면 갱신
```

### 5.1 JSP 방식과의 차이

| 항목 | 게시글 등록 (JSP) | 댓글 등록 (AJAX) |
| :--- | :--- | :--- |
| 요청 본문 | 폼 인코딩 | JSON |
| 컨트롤러 | `@Controller` | `@RestController` |
| 응답 | 리다이렉트 후 HTML | 문자열 또는 JSON |
| CSRF 토큰 | 숨겨진 입력란 | 요청 헤더 |
| 화면 갱신 | 페이지 전체 재로딩 | 댓글 영역만 갱신 |

한 프로젝트 안에 두 방식이 공존합니다. 게시글은 서버가 HTML 을 만들고, 댓글은 클라이언트가 데이터를 받아 화면을 구성합니다.

자세한 내용은 [[REST-API-Reference]] 에 있습니다.

---

## 6. 게시글 상세 조회

```
브라우저
  │ GET /board/get?seq=12&pageNum=2&amount=10
  ▼
... (필터 통과) ...
  ▼
BoardController.get(@RequestParam("seq") int seq, @ModelAttribute("cri") Criteria cri, Model model)
  │ @ModelAttribute("cri") 가 Criteria 를 채우고 동시에 모델에 "cri" 로 추가
  ▼
트랜잭션 프록시
  │ @Transactional → 트랜잭션 시작
  ▼
BoardServiceImpl.get(12)
  │ mapper.updateHit(12)   → UPDATE board SET hit = hit + 1 WHERE seq = 12
  │ mapper.read(12)        → SELECT * FROM board WHERE seq = 12
  ▼
트랜잭션 프록시
  │ commit
  ▼
BoardController
  │ model.addAttribute("board", 결과)
  │ 반환 타입 void → 뷰 이름 "board/get"
  ▼
get.jsp
  │ 게시글 본문 렌더링
  │ 자바스크립트가 GET /replies/pages/12/1 로 댓글 목록을 조회
```

### 6.1 조회수 증가와 조회를 한 트랜잭션에 묶는 이유

```java
@Transactional
@Override
public BoardDTO get(int bno) {
    mapper.updateHit(bno);
    return mapper.read(bno);
}
```

두 SQL 이 같은 트랜잭션에서 실행되므로, `read()` 가 방금 증가시킨 조회수를 포함한 값을 읽습니다. 트랜잭션이 없으면 두 SQL 사이에 다른 트랜잭션의 변경이 끼어들 수 있습니다.

`hit = hit + 1` 이라는 형태도 중요합니다. 자바에서 값을 읽어 더한 뒤 다시 쓰는 방식이면 동시 요청에서 증가분이 유실되지만, 데이터베이스가 계산하면 그런 문제가 없습니다.

### 6.2 페이지 정보의 전달

`@ModelAttribute("cri")` 가 `Criteria` 를 모델에 담으므로 JSP 에서 접근할 수 있습니다.

```jsp
<a href='/board/list?pageNum=${cri.pageNum}&amount=${cri.amount}' class="btn btn-outline">목록으로</a>
```

목록으로 돌아갈 때 원래 보던 페이지가 유지됩니다. 자세한 내용은 [[Paging-Implementation]] 의 "페이지 상태의 유지" 절에 있습니다.

---

## 7. 정적 리소스 요청

```
브라우저
  │ GET /resources/css/main.css
  ▼
CharacterEncodingFilter
  ▼
springSecurityFilterChain
  │ /resources/** → permitAll()
  ▼
DispatcherServlet
  │ 컨트롤러 매핑을 찾지 못함
  │ <mvc:resources> 가 등록한 리소스 핸들러가 처리
  ▼
src/main/webapp/resources/css/main.css 를 직접 응답
```

`DispatcherServlet` 이 `/` 로 매핑되어 있으므로 정적 파일 요청도 스프링을 거칩니다. `<mvc:resources>` 선언이 없으면 CSS 와 자바스크립트가 404 를 반환합니다.

```xml
<mvc:resources location="/resources/" mapping="/resources/**" />
```

---

## 8. 예외가 발생했을 때

현재 프로젝트에는 `@ControllerAdvice` 로 정의한 전역 예외 처리기가 없습니다. 예외가 컨트롤러 밖으로 나가면 서블릿 컨테이너까지 전파되어 톰캣의 기본 오류 페이지가 표시됩니다.

```
컨트롤러에서 예외 발생
  ▼
트랜잭션 프록시 (있는 경우)
  │ RuntimeException 이면 rollback
  ▼
DispatcherServlet
  │ 등록된 예외 처리기가 없음
  ▼
서블릿 컨테이너
  │ 500 응답, 톰캣 기본 오류 페이지 (스택 트레이스 포함 가능)
```

기본 오류 페이지에 스택 트레이스가 노출되면 내부 구조와 사용 중인 라이브러리 정보가 드러납니다. 전역 예외 처리기를 추가하면 이를 막고 일관된 오류 화면을 제공할 수 있습니다.

```java
@ControllerAdvice
@Log4j2
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public String handleException(Exception ex, Model model) {
        log.error("예외 발생", ex);
        model.addAttribute("errorMessage", "처리 중 오류가 발생했습니다.");
        return "error/commonError";
    }

    @ExceptionHandler(AccessDeniedException.class)
    public String handleAccessDenied(AccessDeniedException ex, Model model) {
        model.addAttribute("msg", "Access Denied");
        return "accessError";
    }
}
```

`@ControllerAdvice` 는 컨트롤러가 등록된 컨텍스트에 있어야 하므로 `servlet-context.xml` 의 스캔 대상 패키지에 두어야 합니다.

---

## 9. 요청 처리와 스레드

톰캣은 요청마다 스레드 풀에서 스레드를 하나 할당합니다. 그 스레드가 필터, 서블릿, 컨트롤러, 서비스, 매퍼를 차례로 실행하고 응답을 반환한 뒤 풀로 돌아갑니다.

이 구조에서 비롯되는 제약이 두 가지 있습니다.

**싱글턴 빈에 요청별 상태를 두면 안 됩니다.** 컨트롤러와 서비스는 인스턴스가 하나이고 모든 요청이 공유합니다. 인스턴스 필드에 요청별 데이터를 저장하면 다른 요청이 그 값을 덮어씁니다. 이 프로젝트의 서비스가 `final` 필드로 매퍼만 보관하는 것이 이 제약에 맞는 구성입니다.

**트랜잭션 커넥션은 스레드 로컬에 보관됩니다.** `DataSourceTransactionManager` 가 획득한 커넥션을 스레드 로컬 저장소에 두므로, 같은 요청 안의 모든 SQL 이 같은 커넥션을 사용합니다. 다른 스레드로 작업을 넘기면 그 커넥션이 전달되지 않아 트랜잭션이 적용되지 않습니다.

---

## 10. 관련 문서

- [[Configuration-Files-Reference]] — 각 설정 파일의 전체 내용
- [[Spring-Web-MVC]] — 컨트롤러와 뷰 리졸버
- [[Spring-Security]] — 필터 체인과 인증
- [[MyBatis]] — SQL 실행
- [[Transaction-Management]] — 트랜잭션 경계
- [[REST-API-Reference]] — AJAX 요청 처리
