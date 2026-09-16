# 문제 해결과 확인 사항

이 문서는 두 부분으로 구성됩니다. 앞부분은 이 저장소의 코드를 읽으면서 확인한 사항이고, 뒷부분은 이 기술 스택에서 자주 발생하는 오류와 해결 방법입니다.

---

# 1부. 이 저장소에서 확인한 사항

각 항목은 해당 파일을 직접 읽고 확인한 내용입니다. 우선순위가 높은 것부터 정리했습니다.

---

## 1.1 작성자 검증이 요청 파라미터를 신뢰합니다

**확인한 파일**: `src/main/java/org/zerock/controller/BoardController.java`, `src/main/java/org/zerock/controller/ReplyController.java`

```java
@PreAuthorize("principal.username == #writer")
@PostMapping("/remove")
public String remove(@RequestParam("seq") int seq, Criteria cri, RedirectAttributes rttr, String writer) {
    if (service.remove(seq)) { ... }
}
```

`writer` 는 요청 파라미터로 전달받는 값이고, 삭제 대상은 `seq` 입니다. 두 값이 같은 게시글을 가리키는지 검증하지 않습니다.

**발생 가능한 상황**: 로그인한 사용자가 `writer=자신의아이디` 와 `seq=다른사람의글번호` 를 함께 전송하면, `principal.username == #writer` 조건이 참이 되어 다른 사람의 글이 삭제됩니다.

같은 구조가 세 곳에 있습니다.

| 위치 | 표현식 | 대상 |
| :--- | :--- | :--- |
| `BoardController.remove` | `principal.username == #writer` | `seq` |
| `BoardController.modify` | `principal.username == #board.writer` | `board.seq` |
| `ReplyController.remove` | `principal.username == #vo.replyer` | `rno` |
| `ReplyController.modify` | `principal.username == #vo.replyer` | `rno` |

**해결 방법**: 데이터베이스에 저장된 작성자를 기준으로 검사합니다. SQL 의 `WHERE` 절에 작성자 조건을 추가하는 방식이 간결합니다.

```xml
<delete id="delete">
    UPDATE board SET delflag = true WHERE seq = #{seq} AND writer = #{writer}
</delete>
```

이 경우 다른 사람의 글을 지정하면 수정된 행이 0이 되어 `service.remove()` 가 `false` 를 반환합니다.

또는 서비스 계층에서 조회 후 비교합니다.

```java
@Transactional
public boolean remove(int seq, String requester) {
    BoardDTO board = mapper.read(seq);
    if (board == null || !board.getWriter().equals(requester)) {
        throw new AccessDeniedException("삭제 권한이 없습니다.");
    }
    return mapper.delete(seq) == 1;
}
```

---

## 1.2 댓글 렌더링에 이스케이프가 없습니다

**확인한 파일**: `src/main/webapp/WEB-INF/views/board/get.jsp`

```javascript
str += "  <p style='margin:0.25rem 0'>" + list[i].replyText + "</p>";
str += "    <strong style='font-size:0.875rem'>" + list[i].replyer + "</strong>";
...
replyList.html(str);
```

댓글 내용과 작성자 아이디를 이스케이프 없이 HTML 문자열에 넣고 `.html()` 로 삽입합니다.

**발생 가능한 상황**: 댓글에 `<img src=x onerror="alert(document.cookie)">` 를 작성하면, 그 게시글을 보는 모든 사용자의 브라우저에서 스크립트가 실행됩니다. 저장형 XSS(Cross-Site Scripting)입니다.

게시글 본문은 JSP 의 `<c:out>` 이 이스케이프하므로 보호되지만, 댓글은 자바스크립트가 렌더링하므로 그 보호가 적용되지 않습니다.

**해결 방법**: `.text()` 를 사용하거나 삽입 전에 이스케이프합니다.

```javascript
function escapeHtml(s) {
    return String(s)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
}

str += "  <p>" + escapeHtml(list[i].replyText) + "</p>";
```

DOM API 로 요소를 만들고 `textContent` 에 값을 넣는 방식이 더 안전합니다.

---

## 1.3 댓글 작성자를 요청 본문에서 받습니다

**확인한 파일**: `src/main/java/org/zerock/controller/ReplyController.java`

```java
@PreAuthorize("isAuthenticated()")
@PostMapping(value = "/new", consumes = "application/json", ...)
public ResponseEntity<String> create(@RequestBody ReplyDTO vo) {
    int insertCount = service.register(vo);
    ...
}
```

`@PreAuthorize("isAuthenticated()")` 는 로그인 여부만 확인합니다. 요청 본문의 `replyer` 값이 실제 로그인 사용자와 같은지는 검사하지 않습니다.

**발생 가능한 상황**: 로그인한 사용자가 `replyer` 에 다른 사람의 아이디를 넣어 댓글을 작성할 수 있습니다.

**해결 방법**: 서버에서 인증 정보를 읽어 덮어씁니다.

```java
public ResponseEntity<String> create(@RequestBody ReplyDTO vo, Principal principal) {
    vo.setReplyer(principal.getName());
    int insertCount = service.register(vo);
    ...
}
```

---

## 1.4 삭제된 게시글이 URL 로 조회됩니다

**확인한 파일**: `src/main/resources/mapper/BoardMapper.xml`

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
    SELECT * FROM board WHERE seq = #{seq}
</select>
```

논리 삭제를 사용하는데 `read` SQL 에 `delflag = false` 조건이 없습니다.

| SQL 문 | `delflag = false` 조건 |
| :--- | :--- |
| `getList` | 있음 |
| `getListWithPaging` | 있음 |
| `getTotalCount` | 있음 |
| `read` | **없음** |

**발생 가능한 상황**: 삭제된 글은 목록에 나타나지 않지만, `/board/get?seq=번호` 로 직접 접근하면 조회됩니다.

**해결 방법**

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
    SELECT * FROM board WHERE seq = #{seq} AND delflag = false
</select>
```

`read` 가 `null` 을 반환하게 되므로 컨트롤러에서 그 경우를 처리해야 합니다. 현재는 `null` 을 모델에 담아 JSP 가 빈 값을 출력합니다.

---

## 1.5 조회수 증가가 수정 시각을 바꿉니다

**확인한 파일**: `src/main/resources/db/schema.sql`, `src/main/resources/mapper/BoardMapper.xml`

```sql
updatedate TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP
```

```xml
<update id="updateHit">
    UPDATE board SET hit = hit + 1 WHERE seq = #{seq}
</update>
```

`ON UPDATE CURRENT_TIMESTAMP` 는 어떤 UPDATE 에서든 컬럼을 갱신합니다. 조회수만 올리는 SQL 도 UPDATE 이므로 `updatedate` 가 함께 바뀝니다.

**결과**: 글을 수정하지 않아도 누군가 조회할 때마다 수정 시각이 갱신됩니다. 현재 화면에 `updatedate` 가 표시되지 않으므로 사용자에게 드러나지는 않습니다.

**해결 방법**: `ON UPDATE CURRENT_TIMESTAMP` 를 제거하고, 수정 SQL 에서만 명시적으로 설정합니다. 현재 `update` SQL 은 이미 `updatedate = NOW()` 를 포함하고 있으므로 컬럼 정의만 바꾸면 됩니다.

---

## 1.6 계정 비활성화가 동작하지 않습니다

**확인한 파일**: `src/main/java/org/zerock/security/domain/CustomUser.java`, `src/main/resources/db/schema.sql`

```java
public CustomUser(MemberDTO vo) {
    super(vo.getId(), vo.getPassword(), 권한목록);
    this.member = vo;
}
```

`User` 클래스의 3개 인자 생성자는 `enabled` 를 항상 `true` 로 설정합니다. `members.enabled` 컬럼과 `MemberDTO.enabled` 필드가 존재하고 조회 SQL 도 이 값을 읽지만, 인증 객체에 전달되지 않습니다.

**결과**: `members.enabled` 를 `false` 로 바꾸어도 로그인이 차단되지 않습니다.

**해결 방법**

```java
super(vo.getId(), vo.getPassword(),
      vo.isEnabled(),   // enabled
      true,             // accountNonExpired
      true,             // credentialsNonExpired
      true,             // accountNonLocked
      권한목록);
```

---

## 1.7 접근 거부 페이지가 연결되어 있지 않습니다

**확인한 파일**: `src/main/webapp/WEB-INF/spring/security-context.xml`, `src/main/java/org/zerock/controller/CommonController.java`

`CommonController` 에 `/accessError` 를 처리하는 메서드가 있고 `accessError.jsp` 도 존재하지만, `security-context.xml` 에 이 주소를 접근 거부 페이지로 지정하는 설정이 없습니다.

**결과**: 인가 실패 시 Spring Security 의 기본 처리에 따라 403 응답이 반환됩니다.

**해결 방법**: `<security:http>` 안에 다음을 추가합니다.

```xml
<security:access-denied-handler error-page="/accessError" />
```

---

## 1.8 사용 중단된 XML 요소를 사용합니다

**확인한 파일**: `src/main/webapp/WEB-INF/spring/servlet-context.xml`

```xml
<security:global-method-security pre-post-annotations="enabled" />
```

Spring Security 공식 문서(6.5 기준)는 `<global-method-security>` 가 사용 중단되었으며 `<method-security>` 로 대체되었다고 명시합니다.

**현재 영향**: 없습니다. 사용 중단 상태여도 6.2.5 에서 동작합니다. 향후 버전에서 제거될 수 있습니다.

**해결 방법**

```xml
<security:method-security />
```

새 요소는 pre-post 어노테이션을 기본으로 활성화하므로 속성을 지정하지 않아도 됩니다. 속성 이름이 `pre-post-annotations` 에서 `pre-post-enabled` 로 바뀐 점에 유의하시기 바랍니다.

---

## 1.9 문서의 버전 정보가 실제와 다릅니다

**확인한 파일**: `docs/TECH_STACK.md`, `pom.xml`

| 항목 | `docs/TECH_STACK.md` 기재 | `pom.xml` 실제 |
| :--- | :--- | :--- |
| Spring Framework | 5.x.x | 6.2.14 |
| Java | JDK 1.8 | 21 |
| Tomcat | 8.5 / 9.0 | 10.1 (`Dockerfile`) |
| 데이터베이스 | H2 / MySQL | MySQL (H2 는 주석 처리) |

`docs/FILE_STRUCTURE.md` 도 실제 구조와 다릅니다. `admin/` 디렉터리, `index.jsp`, `images/` 디렉터리가 기재되어 있으나 저장소에는 없습니다.

버전 정보를 확인할 때에는 `pom.xml` 을 기준으로 삼으시기 바랍니다. 이 위키의 [[Tech-Stack-Overview]] 는 `pom.xml` 에서 직접 읽은 값을 담고 있습니다.

---

## 1.10 데이터베이스 비밀번호가 소스에 기본값으로 있습니다

**확인한 파일**: `src/main/webapp/WEB-INF/spring/root-context.xml`

```xml
<property name="password" value="${DB_PASSWORD:1234}" />
```

환경 변수가 없으면 `1234` 를 사용합니다. 로컬 개발용 값이지만 공개 저장소에 비밀번호 형태의 문자열이 남습니다.

또한 배포 환경에서 환경 변수 설정을 빠뜨리면 이 값으로 연결을 시도하게 되어, 설정 누락이 "연결 실패"라는 모호한 오류로 나타납니다.

**해결 방법**: 기본값을 제거하면 환경 변수가 없을 때 컨텍스트 생성이 실패하므로 누락을 시작 시점에 발견할 수 있습니다.

```xml
<property name="password" value="${DB_PASSWORD}" />
```

---

## 1.11 페이징 입력값을 검증하지 않습니다

**확인한 파일**: `src/main/java/org/zerock/dto/Criteria.java`

```java
public int getSkip() {
    return (this.pageNum - 1) * this.amount;
}
```

| 요청 | 결과 |
| :--- | :--- |
| `?pageNum=0` | `skip` 이 음수가 되어 SQL 문법 오류 |
| `?amount=1000000` | 백만 건을 한 번에 조회 |

**해결 방법**: 세터에서 범위를 제한합니다. 자세한 코드는 [[Paging-Implementation]] 의 "입력값 검증" 절에 있습니다.

---

## 1.12 전역 예외 처리기가 없습니다

**확인한 파일**: `src/main/java/org/zerock/` 전체

`@ControllerAdvice` 클래스가 없습니다. 예외가 컨트롤러 밖으로 나가면 톰캣의 기본 오류 페이지가 표시되며, 스택 트레이스가 노출될 수 있습니다.

**해결 방법**: `@ControllerAdvice` 클래스를 `org.zerock.controller` 패키지(또는 `servlet-context.xml` 의 스캔 대상)에 추가합니다. 예시 코드는 [[Request-Flow]] 의 "예외가 발생했을 때" 절에 있습니다.

---

## 1.13 사용되지 않는 코드와 파일

| 대상 | 상태 |
| :--- | :--- |
| `BoardListPaginDTO` | 어디에서도 사용되지 않습니다. 이름의 `Pagin` 은 오타로 보입니다 |
| `BoardMapper.insert` | `insertSelectKey` 만 서비스에서 호출됩니다 |
| `ReplyMapper.getCountByBno` | 정의되어 있으나 호출되지 않습니다 |
| `board/view.jsp`, `board/write.jsp` | 어느 컨트롤러 메서드와도 연결되지 않습니다 |
| `members.role` 컬럼 | 권한은 `member_roles` 테이블이 관리합니다 |
| `reply.delflag` 컬럼 | 댓글 삭제는 물리 삭제입니다 |
| `/images/**` 리소스 매핑 | 해당 디렉터리가 없습니다 |
| `welcome-file-list` | `index.jsp` 가 없습니다 |
| `org.zerock.aop` 스캔 대상 | 패키지가 존재하지 않습니다 |
| `mybatis-config.xml` 의 `typeAliases` | 매퍼 XML 이 전체 이름을 사용합니다 |
| `db/test-data.sql` | 자동으로 실행되지 않습니다 |
| `.metadata/` | Eclipse 워크스페이스 메타데이터가 커밋되어 있습니다 |

---

## 1.14 댓글 페이징이 화면에서 완성되지 않았습니다

**확인한 파일**: `src/main/webapp/WEB-INF/views/board/get.jsp`

자바스크립트가 `showList(1)` 로 1페이지만 조회하고, 페이지 번호를 출력하는 부분이 없습니다.

**결과**: 댓글이 11개 이상이면 11번째부터 화면에 나타나지 않습니다.

**해결 방법**: `ReplyMapper.getCountByBno` 로 전체 개수를 구해 응답에 포함하고, 클라이언트가 페이지 번호를 그립니다.

---

## 1.15 삭제 정책이 테이블마다 다릅니다

| 테이블 | 삭제 방식 |
| :--- | :--- |
| `board` | 논리 삭제 (`UPDATE ... SET delflag = true`) |
| `reply` | 물리 삭제 (`DELETE FROM reply`) |

`reply` 테이블에 `delflag` 컬럼이 있으므로 논리 삭제를 의도했던 것으로 보이나 구현은 물리 삭제입니다.

정책을 하나로 통일하거나, 다르게 유지하는 이유를 기록해 두는 편이 좋습니다.

---

# 2부. 자주 발생하는 오류와 해결

---

## 2.1 jakarta 와 javax 혼용

**증상**

```
java.lang.NoClassDefFoundError: javax/servlet/http/HttpServletRequest
java.lang.ClassNotFoundException: jakarta.servlet.Filter
```

**원인**: 구 네임스페이스(`javax.servlet`)를 사용하는 라이브러리가 클래스패스에 함께 있거나, Tomcat 9 이하에 배포했습니다.

**확인 순서**

1. Tomcat 버전이 10 이상인지 확인합니다.
2. `mvn dependency:tree | grep javax.servlet` 로 구 API 가 들어왔는지 확인합니다.
3. 발견되면 해당 의존성에 `<exclusion>` 을 추가합니다.

이 프로젝트는 `spring-security-taglibs` 에 이미 배제 설정이 있습니다.

---

## 2.2 JSTL taglib URI 를 찾지 못함

**증상**

```
org.apache.jasper.JasperException:
  The absolute uri: http://java.sun.com/jsp/jstl/core cannot be resolved
```

**원인**: JSTL 1.2 의 URI 를 사용했습니다. JSTL 3.0 은 `jakarta.tags.core` 를 씁니다.

```jsp
<%-- 잘못됨 --%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<%-- 올바름 --%>
<%@ taglib uri="jakarta.tags.core" prefix="c" %>
```

**다른 원인**: `META-INF/context.xml` 의 `tldScan` 목록에 해당 JAR 이 없으면 같은 오류가 발생합니다. TLD 스캔이 꺼져 있으므로 목록에 없는 JAR 는 검사되지 않습니다.

---

## 2.3 EL 표현식이 문자 그대로 출력됨

**증상**: 화면에 `${board.title}` 이 그대로 표시됩니다.

**원인**: `web.xml` 의 서블릿 버전이 낮아 EL 이 비활성화되었거나, `page` 지시자에 `isELIgnored="true"` 가 있습니다.

**확인**: `web.xml` 의 `version` 이 2.4 이상인지 확인합니다. 이 프로젝트는 6.0 이므로 해당하지 않습니다.

---

## 2.4 한글이 깨짐

증상에 따라 원인이 다릅니다.

| 증상 | 원인 | 해결 |
| :--- | :--- | :--- |
| POST 폼 입력이 `???` | 요청 인코딩 | `CharacterEncodingFilter` (설정되어 있음) |
| 화면 출력이 `???` | 응답 인코딩 | `page` 지시자의 `contentType` |
| 데이터베이스 저장 후 깨짐 | 연결 또는 테이블 인코딩 | JDBC URL 의 `characterEncoding=UTF-8`, 테이블 문자셋 |
| JSP 파일 자체가 깨짐 | 파일 인코딩 | `pageEncoding` 과 에디터 저장 인코딩 |
| 빌드 후 리소스가 깨짐 | Maven 인코딩 | `project.build.sourceEncoding` |

이 프로젝트는 다섯 곳을 모두 UTF-8 로 설정하고 있습니다.

MySQL 에서 이모지까지 저장하려면 테이블 문자셋을 `utf8mb4` 로 지정해야 합니다. `utf8` 은 MySQL 에서 3바이트까지만 저장하므로 4바이트 문자가 잘립니다.

---

## 2.5 @Autowired 대상 빈을 찾지 못함

**증상**

```
org.springframework.beans.factory.NoSuchBeanDefinitionException:
  No qualifying bean of type 'org.zerock.service.BoardService' available
```

**확인 순서**

1. 대상 클래스에 `@Service`, `@Component` 등이 붙어 있는지 확인합니다.
2. 그 클래스의 패키지가 `<context:component-scan>` 의 `base-package` 에 포함되는지 확인합니다.
3. 컨텍스트 계층을 확인합니다. 루트 컨텍스트의 빈은 서블릿 컨텍스트의 빈을 참조할 수 없습니다.

이 프로젝트에서 특히 주의할 부분은 3번입니다. 서비스에서 컨트롤러를 주입받으려 하면 이 오류가 발생합니다.

---

## 2.6 MyBatis 가 SQL 문을 찾지 못함

**증상**

```
org.apache.ibatis.binding.BindingException:
  Invalid bound statement (not found): org.zerock.mapper.BoardMapper.getList
```

**확인 순서**

1. XML 의 `namespace` 가 인터페이스의 전체 이름과 정확히 같은지 확인합니다.
2. `<select id="...">` 의 `id` 가 메서드 이름과 같은지 확인합니다.
3. `mapperLocations` 경로에 XML 이 포함되는지 확인합니다.
4. 빌드 결과(`target/classes/mapper/`)에 XML 이 복사되었는지 확인합니다.

4번은 Maven 프로젝트에서 자주 놓치는 부분입니다. `src/main/resources` 아래에 있으면 자동으로 복사되지만, `src/main/java` 에 XML 을 두면 기본 설정으로는 복사되지 않습니다.

이 프로젝트는 `src/main/resources/mapper/` 에 두고 `classpath:/mapper/*.xml` 로 참조하므로 문제가 없습니다.

---

## 2.7 @Transactional 이 동작하지 않음

**확인 순서**

1. `<tx:annotation-driven>` 선언이 있는지 확인합니다. 없으면 어노테이션이 무시되며 오류도 발생하지 않습니다.
2. `SqlSessionFactoryBean` 과 `DataSourceTransactionManager` 가 같은 `dataSource` 를 참조하는지 확인합니다.
3. 메서드가 `public` 인지 확인합니다. `private` 메서드에는 프록시가 적용되지 않습니다.
4. 같은 클래스 안에서 호출하고 있지 않은지 확인합니다. `this.method()` 는 프록시를 거치지 않습니다.
5. 예외를 메서드 안에서 잡고 있지 않은지 확인합니다. 예외가 밖으로 나가야 롤백됩니다.
6. 검사 예외인지 확인합니다. 기본 설정에서 검사 예외는 롤백하지 않습니다.

트랜잭션 동작을 확인하려면 로그를 켭니다.

```xml
<Logger name="org.springframework.jdbc.datasource.DataSourceTransactionManager" level="DEBUG" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

---

## 2.8 커넥션 획득 시간 초과

**증상**

```
java.sql.SQLTransientConnectionException:
  HikariPool-1 - Connection is not available, request timed out after 30000ms.
```

**원인과 해결**

| 원인 | 확인 방법 | 해결 |
| :--- | :--- | :--- |
| 풀 크기 부족 | 동시 요청 수와 `maximumPoolSize` 비교 | 값을 늘립니다 |
| 커넥션 누수 | `leakDetectionThreshold` 설정 후 로그 확인 | 반납되지 않는 코드를 찾습니다 |
| 느린 쿼리 | 슬로우 쿼리 로그 확인 | 인덱스 추가 또는 쿼리 개선 |
| 긴 트랜잭션 | 트랜잭션 안의 외부 호출 확인 | 외부 호출을 트랜잭션 밖으로 옮깁니다 |

---

## 2.9 MySQL 타임존 오류

**증상**

```
java.sql.SQLException: The server time zone value 'KST' is unrecognized
or represents more than one time zone.
```

**해결**: JDBC URL 에 `serverTimezone=Asia/Seoul` 을 추가합니다. 이 프로젝트는 이미 설정되어 있습니다.

---

## 2.10 로그인 후에도 계속 로그인 페이지로 이동

**확인 순서**

1. `<intercept-url>` 규칙의 순서를 확인합니다. 위에서부터 처음 일치하는 규칙이 적용됩니다.
2. 로그인 페이지 자체가 `permitAll()` 인지 확인합니다. 아니면 무한 리다이렉트가 발생합니다.
3. 정적 리소스가 `permitAll()` 인지 확인합니다. CSS 요청이 차단되면 로그인 페이지가 반복 호출될 수 있습니다.
4. `CustomUserDetailsService` 가 예외를 던지고 있지 않은지 로그로 확인합니다.
5. 비밀번호가 BCrypt 해시로 저장되어 있는지 확인합니다. 평문이면 `matches()` 가 항상 실패합니다.

이 프로젝트의 `security-context.xml` 은 `/**` = `permitAll()` 규칙을 마지막에 두어 404 나 파비콘 요청에서 발생하는 리다이렉트 반복을 회피하고 있습니다.

---

## 2.11 POST 요청이 403 을 반환

**원인**: CSRF 토큰이 누락되었습니다.

**폼의 경우**

```jsp
<input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
```

**AJAX 의 경우**: JSP 에서 토큰을 읽어 헤더에 설정합니다. `get.jsp` 의 구현을 참고하시기 바랍니다.

`.js` 파일에 `${_csrf.token}` 을 적으면 치환되지 않습니다. JSP 처리를 거치지 않기 때문입니다.

---

## 2.12 Lombok 이 생성한 메서드를 찾지 못함

**IDE 에서만 오류가 보이는 경우**: Lombok 플러그인이 설치되어 있지 않습니다. `mvn compile` 이 통과한다면 이 경우입니다.

**Maven 빌드에서도 실패하는 경우**

1. `pom.xml` 의 Lombok 의존성과 `<annotationProcessorPaths>` 설정을 확인합니다.
2. JDK 버전과 Lombok 버전의 호환을 확인합니다. 이 프로젝트는 Java 21 과 Lombok 1.18.34 조합을 사용하며, 커밋 이력에 버전을 내린 기록이 있습니다.

---

## 2.13 파라미터 이름을 찾을 수 없음

**증상**

```
java.lang.IllegalArgumentException: Name for argument of type [int] not specified,
and parameter name information not available via reflection.
Ensure that the compiler uses the '-parameters' flag.
```

**원인**: `-parameters` 컴파일 인자가 없어 파라미터 이름이 `arg0` 으로 바뀌었습니다.

**해결**: `pom.xml` 의 컴파일러 플러그인에 인자를 추가합니다. 이 프로젝트는 이미 설정되어 있습니다.

```xml
<compilerArgs>
    <arg>-parameters</arg>
</compilerArgs>
```

이 설정은 `@PreAuthorize("... #board.writer")` 의 파라미터 참조에도 필요합니다.

---

## 2.14 JSP 수정이 반영되지 않음

**원인**: `<%@ include %>` 는 정적 포함이므로, `header.jsp` 를 수정해도 이를 포함한 JSP 가 다시 변환되지 않는 경우가 있습니다.

**해결**: 톰캣의 작업 디렉터리를 비우고 다시 시작합니다.

```bash
rm -rf $CATALINA_HOME/work/Catalina/localhost/*
```

Docker 로 실행 중이라면 컨테이너를 다시 만드는 편이 간단합니다.

---

## 2.15 컨텍스트 시작 실패

**증상**

```
org.springframework.beans.factory.BeanCreationException:
  Error creating bean with name '...'
```

**확인 순서**

1. 예외 메시지의 `Caused by` 를 끝까지 따라가 근본 원인을 찾습니다. 스프링의 예외는 여러 겹으로 감싸여 있으므로 가장 안쪽이 실제 원인입니다.
2. XML 의 네임스페이스 선언이 빠지지 않았는지 확인합니다.
3. 참조하는 빈 이름이 실제로 존재하는지 확인합니다.
4. 데이터베이스에 연결할 수 있는지 확인합니다.

Log4j2 의 내부 로그를 켜면 설정 로딩 과정을 볼 수 있습니다.

```xml
<Configuration status="DEBUG">
```

---

## 3. 관련 문서

- [[Configuration-Files-Reference]] — 설정 파일 전체
- [[Spring-Security]] — 보안 설정과 인가
- [[MyBatis]] — 매퍼와 SQL
- [[Transaction-Management]] — 트랜잭션 동작
- [[Jakarta-EE-and-Servlet]] — 네임스페이스 전환
- [[Database-Schema]] — 테이블 구조
