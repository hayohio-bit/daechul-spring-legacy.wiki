# Spring Web MVC

이 문서는 Spring Web MVC 6.2.14 의 구성 요소와, 이 프로젝트의 컨트롤러가 사용하는 어노테이션 및 파라미터 바인딩 방식을 설명합니다.

---

## 1. MVC 패턴과 프런트 컨트롤러

MVC 는 Model(데이터), View(화면), Controller(요청 처리)로 역할을 나누는 설계 패턴입니다. Spring Web MVC 는 여기에 프런트 컨트롤러 패턴을 결합합니다. 프런트 컨트롤러란 모든 요청을 하나의 진입점에서 받아 적절한 처리기로 분배하는 객체를 가리키며, Spring 에서는 `DispatcherServlet` 이 그 역할을 맡습니다.

`src/main/webapp/WEB-INF/web.xml`:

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

### 1.1 url-pattern 이 `/` 인 것과 `/*` 인 것의 차이

이 구분은 초보자가 자주 혼동하는 부분입니다.

- `/` 는 기본 서블릿 매핑입니다. 다른 서블릿이 처리하지 않는 모든 요청을 받되, JSP 파일(`*.jsp`)은 톰캣의 JSP 서블릿이 먼저 가져갑니다.
- `/*` 는 모든 요청을 가로챕니다. JSP 요청까지 `DispatcherServlet` 이 받게 되므로, 컨트롤러가 `board/list` 라는 뷰 이름을 반환해 `/WEB-INF/views/board/list.jsp` 로 포워드하면 그 포워드 요청마저 다시 `DispatcherServlet` 이 받아 무한 루프에 빠집니다.

이 프로젝트가 `/` 를 사용하는 것은 JSP 렌더링을 톰캣에 맡기기 위해서입니다.

### 1.2 멀티파트 설정

`<multipart-config>` 는 파일 업로드 요청(`multipart/form-data`)의 크기 제한을 서블릿 컨테이너 수준에서 지정합니다.

| 항목 | 값 | 의미 |
| :--- | :--- | :--- |
| `max-file-size` | 20971520 (20 MB) | 파일 하나의 최대 크기 |
| `max-request-size` | 41943040 (40 MB) | 요청 전체의 최대 크기 |
| `file-size-threshold` | 20971520 (20 MB) | 이 크기를 넘으면 디스크에 임시 저장 |

`servlet-context.xml` 에는 이와 짝을 이루는 리졸버가 등록되어 있습니다.

```xml
<bean id="multipartResolver" class="org.springframework.web.multipart.support.StandardServletMultipartResolver" />
```

`StandardServletMultipartResolver` 는 서블릿 3.0 이상의 표준 멀티파트 처리 기능을 사용하는 구현체입니다. 과거에 널리 쓰이던 `CommonsMultipartResolver` 는 Apache Commons FileUpload 라이브러리를 별도로 필요로 했으나, 표준 구현체는 추가 라이브러리 없이 동작합니다.

빈의 이름이 반드시 `multipartResolver` 여야 합니다. `DispatcherServlet` 이 그 이름으로 빈을 찾기 때문입니다.

다만 현재 저장소의 컨트롤러에는 `MultipartFile` 을 받는 메서드가 없으므로, 이 설정은 파일 업로드 기능을 추가할 것에 대비한 준비 상태입니다.

---

## 2. servlet-context.xml 의 구성

`src/main/webapp/WEB-INF/spring/servlet-context.xml`:

```xml
<!-- MVC 활성화 -->
<mvc:annotation-driven />

<!-- ViewResolver 설정 (JSP 경로, 확장자) -->
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/" />
    <property name="suffix" value=".jsp" />
</bean>

<!-- 정적 리소스 매핑 -->
<mvc:resources location="/resources/" mapping="/resources/**" />
<mvc:resources location="/images/" mapping="/images/**" />
<bean id="multipartResolver" class="org.springframework.web.multipart.support.StandardServletMultipartResolver" />

<!-- Controller 스캔 -->
<context:component-scan base-package="org.zerock.controller" />

<security:global-method-security pre-post-annotations="enabled" />
```

### 2.1 `<mvc:annotation-driven/>` 이 등록하는 것

이 한 줄은 여러 개의 기반 빈을 한꺼번에 등록합니다. 주요한 것은 다음과 같습니다.

- `RequestMappingHandlerMapping` — `@RequestMapping` 계열 어노테이션을 읽어 URL 과 메서드의 대응표를 만듭니다.
- `RequestMappingHandlerAdapter` — 찾아낸 메서드를 실제로 호출하고, 파라미터 바인딩과 반환값 처리를 담당합니다.
- 메시지 컨버터 목록 — 요청 본문과 응답 본문을 자바 객체로 변환합니다. 클래스패스에 Jackson 이 있으면 JSON 컨버터가 자동으로 포함됩니다. `ReplyController` 가 JSON 을 주고받을 수 있는 근거가 이 부분입니다.
- 타입 변환 서비스 — 문자열 파라미터를 `int`, `LocalDateTime` 등으로 변환합니다.

### 2.2 InternalResourceViewResolver

뷰 리졸버는 컨트롤러가 반환한 뷰 이름을 실제 파일 경로로 바꾸는 객체입니다. 이 프로젝트의 설정은 다음 규칙을 만듭니다.

```
실제 경로 = prefix + 뷰 이름 + suffix
         = /WEB-INF/views/ + board/list + .jsp
         = /WEB-INF/views/board/list.jsp
```

JSP 파일이 `WEB-INF` 아래에 있는 것은 의도된 배치입니다. 서블릿 명세에 따라 `WEB-INF` 디렉터리의 내용은 브라우저가 URL 로 직접 요청할 수 없습니다. 사용자가 `/WEB-INF/views/board/list.jsp` 를 주소창에 입력해도 404 가 반환되므로, 컨트롤러를 거치지 않고 JSP 에 접근하는 경로가 차단됩니다. 컨트롤러가 준비한 모델 데이터 없이 JSP 만 실행되면 화면이 깨지거나 의도하지 않은 정보가 노출될 수 있으므로 이 차단이 필요합니다.

### 2.3 정적 리소스 매핑

`DispatcherServlet` 이 `/` 로 매핑되어 있으므로 CSS, 자바스크립트, 이미지 요청까지 스프링이 받습니다. `<mvc:resources>` 는 특정 URL 패턴의 요청을 컨트롤러 탐색 없이 파일로 직접 응답하도록 지정합니다.

```xml
<mvc:resources location="/resources/" mapping="/resources/**" />
```

`mapping` 은 요청 URL 패턴이고 `location` 은 실제 파일이 있는 웹 애플리케이션 내부 경로입니다. `/resources/css/main.css` 요청은 `src/main/webapp/resources/css/main.css` 파일로 응답됩니다.

`**` 는 하위 디렉터리를 포함한 모든 경로를 의미하는 Ant 스타일 패턴입니다. `*` 하나는 한 단계 경로만, `**` 는 여러 단계를 포함합니다.

`/images/**` 매핑도 선언되어 있으나 저장소의 `src/main/webapp` 아래에 `images` 디렉터리는 없습니다. 이미지는 `resources/img/` 에 있으며 JSP 에서 `/resources/img/lego-crab-2.png` 로 참조합니다. `/images/**` 매핑은 실제로 사용되지 않는 설정입니다.

### 2.4 메서드 보안 설정에 관한 참고 사항

```xml
<security:global-method-security pre-post-annotations="enabled" />
```

이 요소는 `@PreAuthorize` 와 `@PostAuthorize` 어노테이션을 활성화합니다. `BoardController` 와 `ReplyController` 가 `@PreAuthorize` 를 사용하므로 이 선언이 없으면 어노테이션이 무시되어 인가 검사가 이루어지지 않습니다.

다만 Spring Security 공식 문서(6.5 기준)는 `<global-method-security>` 요소가 사용 중단(deprecated) 상태이며 `<method-security>` 로 대체되었다고 명시합니다. 새 요소는 내부적으로 `AuthorizationManager` 를 사용하고 pre-post 어노테이션을 기본으로 활성화합니다. 속성 이름도 `pre-post-annotations` 에서 `pre-post-enabled` 로 바뀌었습니다.

```xml
<!-- 현재 (사용 중단된 요소) -->
<security:global-method-security pre-post-annotations="enabled" />

<!-- 권장되는 형태 -->
<security:method-security />
```

`<method-security/>` 는 pre-post 어노테이션을 기본으로 켜므로 별도의 속성 지정이 필요하지 않습니다. 자세한 내용은 [[Spring-Security]] 의 "메서드 보안 설정" 절에 있습니다.

---

## 3. 컨트롤러 작성 방식

### 3.1 클래스 수준 어노테이션

`src/main/java/org/zerock/controller/BoardController.java`:

```java
@Controller
@RequestMapping("/board/*")
@Log4j2
@RequiredArgsConstructor
public class BoardController {

  private final BoardService service;
  // ...
}
```

| 어노테이션 | 역할 |
| :--- | :--- |
| `@Controller` | 이 클래스를 웹 요청 처리기로 등록합니다. 반환한 문자열은 뷰 이름으로 해석됩니다 |
| `@RequestMapping("/board/*")` | 클래스 안의 모든 메서드에 공통으로 붙는 URL 접두사입니다 |
| `@Log4j2` | Lombok 이 `log` 라는 이름의 정적 로거 필드를 생성합니다 |
| `@RequiredArgsConstructor` | Lombok 이 `final` 필드를 받는 생성자를 생성해 의존성 주입을 가능하게 합니다 |

### 3.2 메서드 수준 매핑 어노테이션

```java
@GetMapping("/list")
public void list(Criteria cri, Model model) { ... }

@PostMapping("/register")
public String register(BoardDTO board, RedirectAttributes rttr) { ... }

@GetMapping({ "/get", "/modify" })
public void get(@RequestParam("seq") int seq, @ModelAttribute("cri") Criteria cri, Model model) { ... }
```

`@GetMapping` 은 `@RequestMapping(method = RequestMethod.GET)` 의 축약형입니다. `@PostMapping`, `@DeleteMapping`, `@PutMapping` 도 같은 방식으로 동작합니다.

`@GetMapping({ "/get", "/modify" })` 처럼 배열을 전달하면 두 URL 이 같은 메서드로 연결됩니다. 상세 조회 화면과 수정 화면이 동일한 데이터(게시글 하나)를 필요로 하므로 조회 로직을 공유하는 구성입니다. 화면 파일은 뷰 이름 결정 규칙에 따라 각각 `get.jsp` 와 `modify.jsp` 로 나뉩니다.

### 3.3 반환 타입이 `void` 인 메서드

```java
@GetMapping("/list")
public void list(Criteria cri, Model model) {
    log.info("list: " + cri);
    model.addAttribute("list", service.getList(cri));
    int total = service.getTotal(cri);
    model.addAttribute("pageMaker", new PageDTO(cri, total));
}
```

반환 타입이 `void` 인데도 화면이 나옵니다. 컨트롤러 메서드가 뷰 이름을 반환하지 않으면 스프링은 요청 URL 에서 뷰 이름을 유추하기 때문입니다. 요청이 `/board/list` 였으므로 뷰 이름은 `board/list` 가 되고, 뷰 리졸버가 `/WEB-INF/views/board/list.jsp` 로 변환합니다.

이 방식은 코드가 짧아진다는 이점이 있지만, URL 과 JSP 경로가 암묵적으로 묶이므로 처음 읽는 사람이 어느 JSP 가 사용되는지 파악하기 어렵습니다. 명시적으로 `return "board/list";` 를 쓰는 방식과 이 프로젝트의 방식이 혼재되어 있습니다.

### 3.4 리다이렉트

```java
@PostMapping("/register")
public String register(BoardDTO board, RedirectAttributes rttr) {
    service.register(board);
    rttr.addFlashAttribute("result", board.getSeq());
    return "redirect:/board/list";
}
```

반환 문자열이 `redirect:` 로 시작하면 뷰 리졸버를 거치지 않고 HTTP 302 응답을 보냅니다. 브라우저는 지정된 주소로 새 요청을 보냅니다.

등록 처리 후에 리다이렉트하는 것은 POST-Redirect-GET 패턴입니다. POST 처리 결과를 그대로 화면으로 보여 주면 사용자가 새로 고침을 눌렀을 때 브라우저가 같은 POST 를 다시 전송하여 글이 중복 등록됩니다. 리다이렉트를 끼워 넣으면 새로 고침이 GET 요청을 반복하므로 중복 등록이 발생하지 않습니다.

### 3.5 RedirectAttributes 의 두 메서드

```java
rttr.addFlashAttribute("result", board.getSeq());   // URL 에 나타나지 않음
rttr.addAttribute("pageNum", cri.getPageNum());     // URL 쿼리 스트링에 붙음
```

| 메서드 | 전달 방식 | 유지 기간 |
| :--- | :--- | :--- |
| `addFlashAttribute` | 세션에 임시 저장 후 다음 요청에서 모델로 복원 | 리다이렉트 후 한 번만 |
| `addAttribute` | 리다이렉트 URL 의 쿼리 스트링에 추가 | URL 에 남음 |

`addFlashAttribute` 는 "글이 등록되었습니다" 같은 일회성 알림에 적합합니다. URL 에 노출되지 않고 한 번 읽히면 사라지므로 새로 고침을 해도 알림이 반복되지 않습니다.

`addAttribute` 는 페이지 번호처럼 리다이렉트 후에도 유지되어야 하고 URL 에 드러나도 무방한 값에 사용합니다. `modify` 와 `remove` 메서드가 페이지 번호를 이 방식으로 전달하여 수정 후 원래 보던 페이지로 돌아가게 합니다.

---

## 4. 파라미터 바인딩

### 4.1 객체 바인딩

```java
@GetMapping("/list")
public void list(Criteria cri, Model model) { ... }
```

`Criteria` 는 스프링 어노테이션이 하나도 붙지 않은 일반 클래스입니다. 스프링은 이런 파라미터를 만나면 기본 생성자로 객체를 만든 다음, 요청 파라미터 이름과 일치하는 세터를 호출해 값을 채웁니다.

`src/main/java/org/zerock/dto/Criteria.java`:

```java
@Getter
@Setter
@ToString
public class Criteria {
    private int pageNum;
    private int amount;

    public Criteria() {
        this(1, 10);
    }

    public Criteria(int pageNum, int amount) {
        this.pageNum = pageNum;
        this.amount = amount;
    }

    public int getSkip() {
        return (this.pageNum - 1) * this.amount;
    }
}
```

요청이 `/board/list?pageNum=2&amount=10` 이면 스프링은 `setPageNum(2)` 와 `setAmount(10)` 을 호출합니다. 파라미터가 전혀 없는 `/board/list` 요청에서는 세터가 호출되지 않으므로 기본 생성자가 설정한 `pageNum=1, amount=10` 이 그대로 유지됩니다. 기본 생성자에서 값을 지정한 것은 파라미터 없는 첫 접근에서 `pageNum` 이 0 이 되어 `getSkip()` 이 음수를 반환하는 상황을 막기 위해서입니다.

### 4.2 `@RequestParam`

```java
public void get(@RequestParam("seq") int seq, ...) { ... }
```

`@RequestParam` 은 단일 요청 파라미터를 메서드 인자에 직접 연결합니다. 괄호 안의 문자열은 파라미터 이름입니다.

`pom.xml` 의 컴파일러 설정에 `-parameters` 인자가 지정되어 있습니다.

```xml
<compilerArgs>
    <arg>-parameters</arg>
</compilerArgs>
```

이 인자는 컴파일된 클래스 파일에 메서드 파라미터의 이름을 보존하게 합니다. 이 옵션이 없으면 컴파일 후 파라미터 이름이 `arg0`, `arg1` 로 바뀌므로, 스프링이 이름으로 파라미터를 매칭할 수 없어 `@RequestParam("seq")` 처럼 이름을 명시하지 않은 곳에서 오류가 발생합니다. 스프링 6 은 이 상황에서 시작 시점에 오류를 발생시키므로, `-parameters` 설정이 필수에 가깝습니다.

### 4.3 `@ModelAttribute`

```java
public void get(@RequestParam("seq") int seq, @ModelAttribute("cri") Criteria cri, Model model) { ... }
```

`@ModelAttribute("cri")` 는 두 가지 일을 합니다. 요청 파라미터로 `Criteria` 객체를 채우고, 그 객체를 `cri` 라는 이름으로 모델에 자동으로 추가합니다. 모델에 들어갔으므로 JSP 에서 `${cri.pageNum}` 으로 접근할 수 있습니다.

`@ModelAttribute` 없이 `Criteria cri` 만 선언해도 바인딩은 되지만, 모델에 담기는 이름은 클래스 이름의 첫 글자를 소문자로 바꾼 `criteria` 가 됩니다. JSP 에서 `${cri...}` 를 쓰려면 이름을 명시해야 합니다.

### 4.4 `Model` 과 `Principal`

```java
model.addAttribute("list", service.getList(cri));
```

`Model` 은 컨트롤러가 뷰로 데이터를 전달하는 통로입니다. `addAttribute(이름, 값)` 으로 담은 값은 JSP 에서 `${이름}` 으로 꺼냅니다. 내부적으로는 `HttpServletRequest` 의 속성으로 설정되므로 포워드된 JSP 에서 접근할 수 있습니다.

`src/main/java/org/zerock/controller/MemberController.java`:

```java
@GetMapping("/update")
public void update(Principal principal, Model model) {
    MemberDTO member = service.get(principal.getName());
    model.addAttribute("member", member);
}
```

`java.security.Principal` 은 자바 표준 인터페이스이며 현재 인증된 사용자를 나타냅니다. Spring Security 가 인증을 마치면 스프링 MVC 가 이 타입의 파라미터에 인증 정보를 채워 줍니다. `getName()` 은 로그인 아이디를 반환합니다. 이 방식을 쓰면 컨트롤러가 Spring Security 의 클래스를 직접 import 하지 않아도 됩니다.

---

## 5. `@Controller` 와 `@RestController`

```java
@RequestMapping("/replies")
@RestController
public class ReplyController {

    @GetMapping(value = "/{rno}", produces = { MediaType.APPLICATION_JSON_VALUE })
    public ResponseEntity<ReplyDTO> get(@PathVariable("rno") int rno) {
        return new ResponseEntity<>(service.get(rno), HttpStatus.OK);
    }
}
```

| 항목 | `@Controller` | `@RestController` |
| :--- | :--- | :--- |
| 반환 문자열의 의미 | 뷰 이름 | 응답 본문 문자열 |
| 객체 반환 시 | 뷰 이름으로 해석 시도(오류) | 메시지 컨버터가 JSON 등으로 변환 |
| 사용 목적 | HTML 화면 | 데이터 API |

`@RestController` 는 `@Controller` 와 `@ResponseBody` 를 합친 어노테이션입니다. `@ResponseBody` 는 반환값을 뷰 이름이 아니라 HTTP 응답 본문으로 처리하라는 지시입니다.

### 5.1 `@PathVariable`

```java
@GetMapping(value = "/pages/{bno}/{page}")
public ResponseEntity<List<ReplyDTO>> getList(@PathVariable("page") int page, @PathVariable("bno") int bno) { ... }
```

URL 경로의 일부를 변수로 받습니다. `/replies/pages/12/1` 요청이면 `bno=12`, `page=1` 이 됩니다. 중괄호로 감싼 이름과 `@PathVariable` 의 문자열이 일치해야 합니다.

### 5.2 `ResponseEntity`

```java
return insertCount == 1 ? new ResponseEntity<>("success", HttpStatus.OK)
        : new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
```

`ResponseEntity` 는 응답 본문과 함께 HTTP 상태 코드와 헤더를 직접 지정할 수 있는 타입입니다. 성공하면 200, 실패하면 500 을 보내므로 클라이언트의 자바스크립트가 `success` 콜백과 `error` 콜백으로 분기할 수 있습니다.

REST 엔드포인트의 전체 명세는 [[REST-API-Reference]] 에 정리되어 있습니다.

---

## 6. 관련 문서

- [[Request-Flow]] — 요청 하나가 처리되는 전체 순서
- [[JSP-and-JSTL]] — 뷰 계층
- [[Spring-Security]] — 컨트롤러에 적용되는 인가 검사
- [[Paging-Implementation]] — `Criteria` 와 `PageDTO` 의 계산
