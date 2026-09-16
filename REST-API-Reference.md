# REST API 명세

이 문서는 `ReplyController` 가 제공하는 REST 엔드포인트와, 그것을 호출하는 클라이언트 코드를 정리합니다.

---

## 1. 전체 목록

기본 경로는 `/replies` 입니다.

| 메서드 | 경로 | 기능 | 인가 조건 |
| :--- | :--- | :--- | :--- |
| `POST` | `/replies/new` | 댓글 등록 | `isAuthenticated()` |
| `GET` | `/replies/pages/{bno}/{page}` | 댓글 목록 조회 | 없음 |
| `GET` | `/replies/{rno}` | 댓글 하나 조회 | 없음 |
| `DELETE` | `/replies/{rno}` | 댓글 삭제 | `principal.username == #vo.replyer` |
| `PUT` / `PATCH` | `/replies/{rno}` | 댓글 수정 | `principal.username == #vo.replyer` |

`security-context.xml` 에는 `/replies/**` 에 대한 `<intercept-url>` 규칙이 없으므로, 마지막의 `<intercept-url pattern="/**" access="permitAll()" />` 이 적용되어 URL 수준에서는 모두 허용됩니다. 실제 접근 제어는 컨트롤러의 `@PreAuthorize` 가 담당합니다.

---

## 2. 댓글 등록

```
POST /replies/new
Content-Type: application/json
```

```java
@PreAuthorize("isAuthenticated()")
@PostMapping(value = "/new", consumes = "application/json", produces = { MediaType.TEXT_PLAIN_VALUE })
public ResponseEntity<String> create(@RequestBody ReplyDTO vo) {
    log.info("ReplyDTO: " + vo);
    int insertCount = service.register(vo);
    return insertCount == 1 ? new ResponseEntity<>("success", HttpStatus.OK)
            : new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

**요청 본문**

```json
{
  "bno": 12,
  "replyText": "댓글 내용입니다",
  "replyer": "user01"
}
```

**응답**

| 상태 코드 | 본문 | 조건 |
| :--- | :--- | :--- |
| 200 | `success` | 삽입된 행이 1개 |
| 500 | 없음 | 삽입된 행이 1개가 아님 |
| 403 | (Spring Security 처리) | 인증되지 않음 |

**서버 측 처리**: `ReplyServiceImpl.register()` 가 `@Transactional` 안에서 게시글의 댓글 수를 1 증가시키고 댓글을 삽입합니다.

```java
@Transactional
@Override
public int register(ReplyDTO vo) {
    boardMapper.updateReplyCnt(vo.getBno(), 1);
    return mapper.insert(vo);
}
```

**주의할 점**: `replyer` 값을 요청 본문에서 받습니다. `@PreAuthorize("isAuthenticated()")` 는 로그인 여부만 확인하고 `replyer` 가 실제 로그인 사용자와 같은지는 검사하지 않습니다. 따라서 로그인한 사용자가 다른 사람의 아이디를 `replyer` 로 지정해 댓글을 작성할 수 있습니다.

서버에서 인증 정보를 읽어 덮어쓰면 이 문제가 해결됩니다.

```java
public ResponseEntity<String> create(@RequestBody ReplyDTO vo, Principal principal) {
    vo.setReplyer(principal.getName());
    ...
}
```

---

## 3. 댓글 목록 조회

```
GET /replies/pages/{bno}/{page}
```

```java
@GetMapping(value = "/pages/{bno}/{page}", produces = { MediaType.APPLICATION_JSON_VALUE })
public ResponseEntity<List<ReplyDTO>> getList(@PathVariable("page") int page, @PathVariable("bno") int bno) {
    log.info("getList GET... bno: " + bno + ", page: " + page);
    Criteria cri = new Criteria(page, 10);
    List<ReplyDTO> replies = service.getList(cri, bno);
    log.info("replies list size: " + (replies != null ? replies.size() : "null"));
    return new ResponseEntity<>(replies, HttpStatus.OK);
}
```

**경로 변수**

| 이름 | 의미 |
| :--- | :--- |
| `bno` | 게시글 번호 (`board.seq`) |
| `page` | 페이지 번호 (1부터) |

한 페이지의 크기는 `new Criteria(page, 10)` 으로 10에 고정되어 있습니다.

**응답 (200)**

```json
[
  {
    "rno": 5,
    "bno": 12,
    "replyText": "첫 번째 댓글",
    "replyer": "user01",
    "replydate": "2026-09-14T14:32:07",
    "updatedate": "2026-09-14T14:32:07",
    "delflag": false
  }
]
```

`replydate` 와 `updatedate` 의 형식은 `ReplyDTO` 의 `@JsonFormat` 설정을 따릅니다. 자세한 내용은 [[Jackson-JSON]] 에 있습니다.

**실행되는 SQL**

```xml
<select id="getListWithPaging" resultMap="replyMap">
    SELECT * FROM reply
    WHERE bno = #{bno}
    ORDER BY rno ASC
    LIMIT #{cri.skip}, #{cri.amount}
</select>
```

댓글은 오래된 것부터(`ORDER BY rno ASC) 정렬됩니다. 게시글 목록이 최신순(`seq DESC`)인 것과 반대입니다. 대화의 흐름을 따라 읽도록 하는 일반적인 방식입니다.

**주의할 점**: 이 SQL 에는 `delflag` 조건이 없습니다. `reply` 테이블에 `delflag` 컬럼이 있지만 삭제는 물리 삭제로 처리되므로 실제 문제가 되지는 않습니다. 자세한 내용은 [[MyBatis]] 의 "논리 삭제" 절에 있습니다.

**전체 댓글 수를 반환하지 않습니다**: `ReplyMapper` 에 `getCountByBno` 메서드가 정의되어 있고 SQL 도 작성되어 있으나, 서비스와 컨트롤러에서 호출되지 않습니다. 그 결과 클라이언트는 댓글이 몇 페이지인지 알 수 없고, 현재 화면도 1페이지만 표시합니다.

---

## 4. 댓글 하나 조회

```
GET /replies/{rno}
```

```java
@GetMapping(value = "/{rno}", produces = { MediaType.APPLICATION_JSON_VALUE })
public ResponseEntity<ReplyDTO> get(@PathVariable("rno") int rno) {
    log.info("get: " + rno);
    return new ResponseEntity<>(service.get(rno), HttpStatus.OK);
}
```

**응답 (200)**

```json
{
  "rno": 5,
  "bno": 12,
  "replyText": "첫 번째 댓글",
  "replyer": "user01",
  "replydate": "2026-09-14T14:32:07",
  "updatedate": "2026-09-14T14:32:07",
  "delflag": false
}
```

존재하지 않는 `rno` 를 요청하면 `service.get(rno)` 가 `null` 을 반환하고, 응답 본문이 비어 있는 200 이 전달됩니다. 404 를 반환하는 편이 REST 규약에 맞습니다.

```java
ReplyDTO reply = service.get(rno);
return reply != null ? new ResponseEntity<>(reply, HttpStatus.OK)
        : new ResponseEntity<>(HttpStatus.NOT_FOUND);
```

---

## 5. 댓글 삭제

```
DELETE /replies/{rno}
Content-Type: application/json
```

```java
@PreAuthorize("principal.username == #vo.replyer")
@DeleteMapping(value = "/{rno}", produces = { MediaType.TEXT_PLAIN_VALUE })
public ResponseEntity<String> remove(@RequestBody ReplyDTO vo, @PathVariable("rno") int rno) {
    log.info("remove: " + rno);
    return service.remove(rno) == 1 ? new ResponseEntity<>("success", HttpStatus.OK)
            : new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

DELETE 메서드이면서 요청 본문을 받습니다. 작성자 확인에 `replyer` 값이 필요하기 때문입니다.

**요청 본문**

```json
{ "rno": 5, "replyer": "user01" }
```

**주의할 점**: `@PreAuthorize("principal.username == #vo.replyer")` 는 요청 본문의 `replyer` 와 로그인 아이디를 비교합니다. 삭제 대상은 경로 변수 `rno` 입니다. 두 값이 같은 댓글을 가리키는지 확인하지 않으므로, 공격자가 자신의 아이디를 `replyer` 에 넣고 다른 사람의 댓글 번호를 `rno` 로 지정하면 검사를 통과합니다.

데이터베이스에 저장된 작성자를 기준으로 검사해야 합니다.

```xml
<delete id="delete">
    DELETE FROM reply WHERE rno = #{rno} AND replyer = #{replyer}
</delete>
```

같은 구조의 문제가 `BoardController` 에도 있습니다. [[Troubleshooting]] 에 정리해 두었습니다.

**서버 측 처리**

```java
@Transactional
@Override
public int remove(int rno) {
    ReplyDTO vo = mapper.read(rno);
    boardMapper.updateReplyCnt(vo.getBno(), -1);
    return mapper.delete(rno);
}
```

삭제할 댓글을 먼저 조회해 게시글 번호를 얻고, 그 게시글의 댓글 수를 1 줄입니다. `mapper.read(rno)` 가 `null` 을 반환하면 다음 줄에서 `NullPointerException` 이 발생합니다.

---

## 6. 댓글 수정

```
PUT /replies/{rno}
PATCH /replies/{rno}
Content-Type: application/json
```

```java
@PreAuthorize("principal.username == #vo.replyer")
@RequestMapping(method = { RequestMethod.PUT, RequestMethod.PATCH }, value = "/{rno}",
        consumes = "application/json", produces = { MediaType.TEXT_PLAIN_VALUE })
public ResponseEntity<String> modify(@RequestBody ReplyDTO vo, @PathVariable("rno") int rno) {
    vo.setRno(rno);
    log.info("rno: " + rno);
    log.info("modify: " + vo);
    return service.modify(vo) == 1 ? new ResponseEntity<>("success", HttpStatus.OK)
            : new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
}
```

`@PutMapping` 대신 `@RequestMapping(method = {...})` 를 쓴 것은 PUT 과 PATCH 를 한 메서드로 처리하기 위해서입니다. 축약형 어노테이션은 메서드를 하나만 지정할 수 있습니다.

`vo.setRno(rno)` 는 경로 변수의 값을 객체에 덮어씁니다. 요청 본문의 `rno` 와 경로의 `rno` 가 다를 경우 경로 쪽을 신뢰한다는 의미입니다.

**실행되는 SQL**

```xml
<update id="update">
    UPDATE reply SET replyText = #{replyText}, updatedate = NOW() WHERE rno = #{rno}
</update>
```

`replyText` 만 수정하며 `replyer` 는 변경하지 않습니다.

---

## 7. 클라이언트 구현

`src/main/webapp/resources/js/reply.js` 는 즉시 실행 함수 표현식(IIFE)으로 모듈을 구성합니다.

```javascript
var replyService = (function () {

  function add(reply, callback, error) { ... }
  function getList(param, callback, error) { ... }
  function remove(rno, replyer, callback, error) { ... }
  function update(reply, callback, error) { ... }
  function get(rno, callback, error) { ... }
  function displayTime(timeValue) { ... }

  return {
    add: add,
    getList: getList,
    remove: remove,
    update: update,
    get: get,
    displayTime: displayTime
  };

})();
```

즉시 실행 함수는 정의와 동시에 실행되는 함수입니다. 내부에서 선언한 변수와 함수는 바깥에서 접근할 수 없고, `return` 한 객체의 속성만 외부에 노출됩니다. 전역 이름 공간을 오염시키지 않으면서 모듈을 만드는 전통적인 방식입니다.

각 함수는 `callback` 과 `error` 두 개의 함수를 인자로 받습니다. 비동기 요청의 결과를 처리하는 방식이며, 요즘에는 Promise 나 async/await 을 쓰는 것이 일반적입니다.

### 7.1 등록 요청

```javascript
function add(reply, callback, error) {
    $.ajax({
      type: 'post',
      url: '/replies/new',
      data: JSON.stringify(reply),
      contentType: "application/json; charset=utf-8",
      success: function (result, status, xhr) { if (callback) callback(result); },
      error: function (xhr, status, er) { if (error) error(er); }
    });
}
```

`JSON.stringify(reply)` 가 자바스크립트 객체를 JSON 문자열로 바꾸고, `contentType` 이 `application/json` 을 지정합니다. 컨트롤러의 `consumes = "application/json"` 조건이 이 헤더를 요구합니다.

`contentType` 을 생략하면 jQuery 의 기본값인 `application/x-www-form-urlencoded` 가 전송되어 415(Unsupported Media Type) 응답을 받습니다.

### 7.2 CSRF 토큰 첨부

`get.jsp` 의 스크립트 블록:

```javascript
var csrfHeaderName = "${_csrf.headerName}";
var csrfTokenValue = "${_csrf.token}";

$(document).ajaxSend(function (e, xhr, options) {
    xhr.setRequestHeader(csrfHeaderName, csrfTokenValue);
});
```

`ajaxSend` 는 jQuery 가 요청을 보내기 직전에 호출하는 전역 콜백입니다. 여기에서 헤더를 설정하므로 `reply.js` 의 각 함수는 토큰을 신경 쓰지 않아도 됩니다.

토큰 값을 읽는 코드가 JSP 에 있어야 하는 이유는 `${_csrf.token}` 이 JSP 처리 과정에서 치환되는 표현이기 때문입니다. 정적 `.js` 파일에 적으면 문자 그대로 남습니다.

### 7.3 시각 표시

```javascript
function displayTime(timeValue) {
    var today = new Date();
    var dateObj = new Date(timeValue);
    var gap = today.getTime() - dateObj.getTime();

    if (gap < (1000 * 60 * 60 * 24)) {
      // 24시간 이내: 시:분:초
      var hh = dateObj.getHours();
      var mi = dateObj.getMinutes();
      var ss = dateObj.getSeconds();
      return [(hh > 9 ? '' : '0') + hh, ':', (mi > 9 ? '' : '0') + mi, ':', (ss > 9 ? '' : '0') + ss].join('');
    } else {
      // 24시간 경과: 연/월/일
      var yy = dateObj.getFullYear();
      var mm = dateObj.getMonth() + 1;
      var dd = dateObj.getDate();
      return [yy, '/', (mm > 9 ? '' : '0') + mm, '/', (dd > 9 ? '' : '0') + dd].join('');
    }
}
```

작성된 지 24시간 이내이면 시각을, 그보다 오래되었으면 날짜를 표시합니다.

`dateObj.getMonth() + 1` 에서 1 을 더하는 것은 자바스크립트의 `getMonth()` 가 0부터 시작하기 때문입니다. 1월이 0, 12월이 11 입니다.

`(hh > 9 ? '' : '0') + hh` 는 한 자리 수 앞에 0 을 붙여 두 자리로 맞춥니다.

`new Date(timeValue)` 에 전달되는 문자열은 `2026-09-14T14:32:07` 형식입니다. 타임존 정보가 없으므로 브라우저는 로컬 시각으로 해석합니다. 서버와 브라우저의 타임존이 다르면 표시가 어긋납니다.

### 7.4 목록 렌더링에서의 주의점

`get.jsp` 의 `showList` 함수는 다음과 같이 HTML 문자열을 만듭니다.

```javascript
str += "  <p style='margin:0.25rem 0'>" + list[i].replyText + "</p>";
```

댓글 내용을 이스케이프 없이 HTML 에 삽입하고 `replyList.html(str)` 로 넣습니다. 댓글에 `<script>` 태그나 `onerror` 속성을 포함한 태그를 작성하면 그 코드가 다른 사용자의 브라우저에서 실행됩니다. 저장형 XSS(Cross-Site Scripting) 취약점입니다.

JSP 로 렌더링되는 게시글 본문은 `<c:out>` 이 이스케이프를 수행하지만, 자바스크립트로 삽입되는 댓글에는 그 보호가 적용되지 않습니다.

`.text()` 를 사용하거나 삽입 전에 이스케이프 함수를 적용하면 막을 수 있습니다.

```javascript
function escapeHtml(s) {
    return String(s)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
}
```

`replyer` 값도 같은 방식으로 삽입되므로 함께 처리해야 합니다. 자세한 내용은 [[Troubleshooting]] 에 있습니다.

---

## 8. REST 설계 관점에서의 검토

현재 구조를 REST 규약과 대조하면 다음 항목이 어긋납니다.

| 항목 | 현재 | 일반적인 REST |
| :--- | :--- | :--- |
| 등록 경로 | `POST /replies/new` | `POST /replies` |
| 등록 성공 코드 | 200 | 201 Created + `Location` 헤더 |
| 실패 코드 | 500 (원인 무관) | 400 / 403 / 404 로 구분 |
| 응답 형식 | 조회는 JSON, 변경은 평문 | 일관된 형식 |
| 목록 응답 | 배열만 | 전체 개수와 페이지 정보 포함 |

`new` 라는 단어가 경로에 들어간 것은 REST 의 관례와 다릅니다. REST 에서 경로는 자원을 가리키고 동작은 HTTP 메서드로 표현하므로, 생성은 `POST /replies` 로 충분합니다.

실패 시 항상 500 을 반환하는 것도 개선 여지가 있습니다. 500 은 서버 내부 오류를 뜻하므로, 요청이 잘못되었거나 권한이 없는 경우에 사용하면 클라이언트가 원인을 판단할 수 없습니다.

다만 현재 클라이언트가 이 구조에 맞춰 작성되어 있으므로 동작에는 문제가 없습니다. 변경한다면 서버와 클라이언트를 함께 수정해야 합니다.

---

## 9. 관련 문서

- [[Spring-Web-MVC]] — `@RestController` 와 `ResponseEntity`
- [[Jackson-JSON]] — JSON 변환
- [[Spring-Security]] — `@PreAuthorize` 와 CSRF
- [[MyBatis]] — 댓글 관련 SQL
- [[Troubleshooting]] — 확인된 취약점 목록
