# Jackson 과 JSON 처리

이 문서는 Jackson 2.20.0 이 이 프로젝트에서 담당하는 역할과 `ReplyDTO` 의 어노테이션 설정을 설명합니다.

---

## 1. Jackson 의 역할

Jackson 은 자바 객체와 JSON 문자열을 서로 변환하는 라이브러리입니다.

| 방향 | 명칭 | 이 프로젝트에서의 사용 |
| :--- | :--- | :--- |
| 객체 → JSON | 직렬화(serialization) | 댓글 목록을 브라우저로 전송 |
| JSON → 객체 | 역직렬화(deserialization) | 브라우저가 보낸 댓글 등록 요청 |

### 1.1 스프링과의 연결

`servlet-context.xml` 의 다음 선언이 Jackson 을 활성화합니다.

```xml
<mvc:annotation-driven />
```

이 선언은 메시지 컨버터 목록을 등록하며, 클래스패스에 Jackson 이 있으면 `MappingJackson2HttpMessageConverter` 를 자동으로 포함합니다. 별도 설정 없이 JSON 변환이 동작하는 이유입니다.

메시지 컨버터는 `@RequestBody` 와 `@ResponseBody`(그리고 `@RestController`)가 붙은 지점에서 작동합니다.

```java
@PostMapping(value = "/new", consumes = "application/json", produces = { MediaType.TEXT_PLAIN_VALUE })
public ResponseEntity<String> create(@RequestBody ReplyDTO vo) { ... }
```

- `consumes = "application/json"` — 이 메서드는 `Content-Type: application/json` 인 요청만 받습니다.
- `@RequestBody ReplyDTO vo` — 요청 본문의 JSON 을 `ReplyDTO` 객체로 변환합니다.
- `produces = MediaType.TEXT_PLAIN_VALUE` — 응답의 `Content-Type` 을 `text/plain` 으로 지정합니다.

`consumes` 조건에 맞지 않는 요청은 415(Unsupported Media Type) 응답을 받습니다. 자바스크립트에서 `contentType` 을 지정하지 않으면 jQuery 의 기본값인 `application/x-www-form-urlencoded` 가 전송되어 이 오류가 발생합니다. `resources/js/reply.js` 는 이를 명시합니다.

```javascript
contentType: "application/json; charset=utf-8",
```

---

## 2. 의존성 구성

```xml
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <version>${jackson.version}</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-core</artifactId>
    <version>${jackson.version}</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.datatype</groupId>
    <artifactId>jackson-datatype-jsr310</artifactId>
    <version>${jackson.version}</version>
</dependency>
```

| 아티팩트 | 역할 |
| :--- | :--- |
| `jackson-core` | JSON 을 토큰 단위로 읽고 쓰는 저수준 API |
| `jackson-databind` | 객체와 JSON 사이의 매핑 |
| `jackson-datatype-jsr310` | `java.time` 타입 지원 모듈 |

`jackson-databind` 는 `jackson-core` 와 `jackson-annotations` 를 추이적 의존성으로 끌어오므로 `jackson-core` 를 따로 선언하지 않아도 됩니다. 버전을 명시적으로 맞추려는 의도로 보입니다.

### 2.1 jackson-datatype-jsr310 이 필요한 이유

JSR-310 은 `java.time` 패키지를 정의한 자바 명세의 번호입니다.

Jackson 은 기본 상태에서 `LocalDateTime` 을 일반 객체로 취급하여 내부 필드를 그대로 펼칩니다.

```json
{
  "replydate": {
    "year": 2026,
    "monthValue": 9,
    "dayOfMonth": 14,
    "hour": 14,
    "minute": 32,
    "second": 7,
    "nano": 0,
    "dayOfWeek": "MONDAY",
    "chronology": { "id": "ISO", "calendarType": "iso8601" }
  }
}
```

`jackson-datatype-jsr310` 모듈이 등록되면 ISO-8601 형식의 문자열로 직렬화됩니다.

```json
{ "replydate": "2026-09-14T14:32:07" }
```

Spring MVC 는 클래스패스에서 이 모듈을 발견하면 자동으로 등록합니다. `@RestController` 가 `LocalDateTime` 필드를 포함한 객체를 반환할 수 있는 근거입니다.

---

## 3. ReplyDTO 의 어노테이션

`src/main/java/org/zerock/dto/ReplyDTO.java`:

```java
@Data
public class ReplyDTO {
    @com.fasterxml.jackson.annotation.JsonProperty("rno")
    private int rno;
    @com.fasterxml.jackson.annotation.JsonProperty("bno")
    private int bno;
    @com.fasterxml.jackson.annotation.JsonProperty("replyText")
    private String replyText;
    @com.fasterxml.jackson.annotation.JsonProperty("replyer")
    private String replyer;
    @com.fasterxml.jackson.annotation.JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private LocalDateTime replydate;
    @com.fasterxml.jackson.annotation.JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss")
    private LocalDateTime updatedate;
    private boolean delflag;
}
```

### 3.1 @JsonProperty

JSON 의 필드 이름을 명시적으로 지정합니다.

Jackson 은 기본적으로 게터 이름에서 JSON 필드 이름을 유추합니다. `getReplyText()` 는 `replyText` 가 됩니다. 이 프로젝트에서는 `@JsonProperty` 에 지정한 이름과 유추되는 이름이 같으므로 동작에 차이가 없습니다.

명시적으로 지정하는 것에는 다음 이점이 있습니다. 필드 이름을 리팩터링으로 바꾸었을 때 JSON 필드 이름이 함께 바뀌어 클라이언트가 깨지는 상황을 막습니다. `@JsonProperty` 가 있으면 자바 필드 이름과 무관하게 JSON 이름이 고정됩니다.

**임포트 스타일에 관하여**: 이 파일은 어노테이션을 `import` 하지 않고 전체 이름을 그대로 적었습니다.

```java
@com.fasterxml.jackson.annotation.JsonProperty("rno")
```

동작에는 문제가 없으나 줄이 길어져 읽기 어렵습니다. 임포트하면 다음과 같이 정리됩니다.

```java
import com.fasterxml.jackson.annotation.JsonFormat;
import com.fasterxml.jackson.annotation.JsonProperty;

@Data
public class ReplyDTO {
    @JsonProperty("rno")
    private int rno;
    ...
}
```

### 3.2 @JsonFormat

```java
@JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "yyyy-MM-dd'T'HH:mm:ss")
private LocalDateTime replydate;
```

| 속성 | 값 | 의미 |
| :--- | :--- | :--- |
| `shape` | `STRING` | 문자열로 직렬화합니다 |
| `pattern` | `yyyy-MM-dd'T'HH:mm:ss` | 출력 형식을 지정합니다 |

패턴의 `'T'` 에서 작은따옴표는 그 문자를 형식 기호가 아닌 문자 그대로 취급하라는 표시입니다. 따옴표가 없으면 `T` 가 형식 기호로 해석되어 오류가 발생하거나 의도하지 않은 값이 출력됩니다.

`shape = STRING` 을 명시하지 않으면 Jackson 이 타임스탬프(숫자)로 직렬화할 수 있습니다. 이 프로젝트는 `jackson-datatype-jsr310` 이 있으므로 기본으로도 문자열이 되지만, 명시하면 모듈 등록 여부와 무관하게 형식이 고정됩니다.

### 3.3 자바스크립트에서의 표시

`resources/js/reply.js` 가 반환된 시각 문자열을 사용합니다. ISO-8601 형식이므로 `new Date("2026-09-14T14:32:07")` 로 파싱할 수 있습니다.

다만 타임존 정보가 없는 형식이므로, 브라우저는 이를 로컬 시각으로 해석합니다. 서버와 브라우저의 타임존이 다르면 표시되는 시각이 어긋납니다. 이 프로젝트는 데이터베이스, JVM, 컨테이너 타임존을 모두 `Asia/Seoul` 로 고정하여 이 문제를 회피합니다. 자세한 내용은 [[HikariCP-and-DataSource]] 의 "타임존 관련 설정" 절에 있습니다.

타임존을 명확히 하려면 `LocalDateTime` 대신 `ZonedDateTime` 이나 `Instant` 를 쓰고 오프셋을 포함한 형식으로 직렬화하는 방법이 있습니다.

---

## 4. BoardDTO 는 JSON 으로 변환되지 않습니다

`BoardDTO` 에는 Jackson 어노테이션이 없습니다. 게시글은 JSP 로 렌더링되므로 JSON 변환 경로를 거치지 않기 때문입니다.

```java
public String getCreatedDate() {
    return regdate == null ? "" : regdate.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm"));
}
```

날짜 형식 변환은 이 게터가 담당하고, JSP 가 호출합니다.

```jsp
<c:out value="${board.getCreatedDate()}" />
```

**주의할 점**: 만약 `BoardDTO` 를 `@RestController` 에서 반환하게 되면, Jackson 이 `getCreatedDate()` 를 게터로 인식하여 `createdDate` 라는 JSON 필드를 추가로 만듭니다. Jackson 은 필드가 아니라 게터를 기준으로 직렬화 대상을 결정하기 때문입니다.

이를 제외하려면 `@JsonIgnore` 를 붙입니다.

```java
@JsonIgnore
public String getCreatedDate() { ... }
```

---

## 5. 자주 겪는 문제

### 5.1 역직렬화 시 기본 생성자가 필요합니다

Jackson 은 JSON 을 객체로 변환할 때 기본 생성자로 인스턴스를 만든 뒤 세터로 값을 채웁니다.

`ReplyDTO` 는 `@Data` 만 붙어 있고 다른 생성자를 정의하지 않았으므로, 컴파일러가 만드는 기본 생성자가 그대로 존재합니다. `@AllArgsConstructor` 를 추가하면 기본 생성자가 사라지므로 `@NoArgsConstructor` 를 함께 붙여야 합니다.

기본 생성자가 없으면 다음 오류가 발생합니다.

```
com.fasterxml.jackson.databind.exc.InvalidDefinitionException:
  Cannot construct instance of `org.zerock.dto.ReplyDTO`
  (no Creators, like default constructor, exist)
```

### 5.2 알 수 없는 필드

JSON 에 자바 클래스에 없는 필드가 포함되면 Jackson 은 기본적으로 예외를 던집니다.

```
UnrecognizedPropertyException: Unrecognized field "extra"
```

클래스에 다음 어노테이션을 붙이면 무시합니다.

```java
@JsonIgnoreProperties(ignoreUnknown = true)
public class ReplyDTO { ... }
```

클라이언트가 서버보다 먼저 새 필드를 보내기 시작하는 상황에 대비하려면 이 설정이 유용합니다.

### 5.3 순환 참조

두 객체가 서로를 참조하면 직렬화가 무한히 반복되어 `StackOverflowError` 가 발생합니다. 예를 들어 `BoardDTO` 에 `List<ReplyDTO>` 를 두고 `ReplyDTO` 에 `BoardDTO` 를 두면 이 상황이 됩니다.

이 프로젝트의 DTO 들은 서로를 참조하지 않으므로 해당하지 않습니다. 댓글은 `bno` 라는 정수 필드로 게시글을 가리킵니다.

### 5.4 민감한 필드의 노출

Jackson 은 게터가 있는 모든 속성을 직렬화합니다. `MemberDTO` 를 JSON 으로 반환하면 `getPassword()` 가 있으므로 비밀번호 해시가 응답에 포함됩니다.

현재 `MemberDTO` 를 반환하는 REST 엔드포인트는 없지만, 추가한다면 `@JsonIgnore` 로 제외해야 합니다.

```java
@JsonIgnore
public String getPassword() { return password; }
```

응답 전용 클래스를 따로 만들어 필요한 필드만 담는 방식이 더 안전합니다. 엔티티를 그대로 노출하지 않으면 필드가 추가될 때 의도하지 않은 값이 함께 나가는 상황을 막을 수 있습니다.

---

## 6. 응답 형식의 일관성

현재 `ReplyController` 의 응답 형식은 엔드포인트마다 다릅니다.

| 엔드포인트 | 응답 형식 | 내용 |
| :--- | :--- | :--- |
| `POST /replies/new` | `text/plain` | `"success"` 또는 본문 없음 |
| `GET /replies/pages/{bno}/{page}` | `application/json` | `ReplyDTO` 배열 |
| `GET /replies/{rno}` | `application/json` | `ReplyDTO` 하나 |
| `DELETE /replies/{rno}` | `text/plain` | `"success"` 또는 본문 없음 |
| `PUT/PATCH /replies/{rno}` | `text/plain` | `"success"` 또는 본문 없음 |

조회는 JSON, 변경은 평문입니다. 클라이언트는 엔드포인트마다 다른 처리를 해야 합니다.

또한 실패 시 본문이 없으므로 클라이언트가 원인을 알 수 없습니다. 500 응답만 받고 "권한이 없어서인지, 데이터가 없어서인지, 서버 오류인지" 구분할 방법이 없습니다.

일관된 응답 구조를 정의하면 이 문제를 다룰 수 있습니다.

```java
public class ApiResponse<T> {
    private boolean success;
    private String message;
    private T data;
    // 게터, 세터
}
```

다만 이는 개선 제안이며, 현재 구조도 클라이언트가 그에 맞춰 작성되어 있으므로 동작에는 문제가 없습니다. 전체 명세는 [[REST-API-Reference]] 에 있습니다.

---

## 7. 관련 문서

- [[REST-API-Reference]] — 엔드포인트 명세
- [[Spring-Web-MVC]] — 메시지 컨버터
- [[Java-21]] — `java.time` 패키지
- [[Tech-Stack-Overview]] — Jackson 의존성 구성
