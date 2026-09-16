
# Java 21

이 문서는 이 프로젝트가 사용하는 Java 21 의 설정 방식과, 코드에서 실제로 쓰이는 언어 기능을 설명합니다.

---

## 1. 버전 설정

`pom.xml`:

```xml
<properties>
    <java.version>21</java.version>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
</properties>
```

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
    <configuration>
        <release>${java.version}</release>
        <compilerArgs>
            <arg>-parameters</arg>
        </compilerArgs>
        ...
    </configuration>
</plugin>
```

### 1.1 source/target 과 release 의 차이

`source` 와 `target` 은 각각 소스 코드의 문법 버전과 생성할 바이트코드 버전을 지정합니다. 두 값만 지정하면 컴파일러가 **현재 JDK 의 클래스 라이브러리**를 참조합니다.

여기에서 문제가 생깁니다. JDK 21 로 `source/target 11` 을 지정해 컴파일하면, 문법은 11 로 제한되지만 JDK 21 에만 있는 메서드를 호출해도 컴파일이 통과합니다. 그 결과물을 Java 11 런타임에서 실행하면 `NoSuchMethodError` 가 발생합니다.

`<release>` 는 이 문제를 해결합니다. 지정한 버전의 클래스 라이브러리 정의를 함께 적용하므로, 그 버전에 없는 API 를 호출하면 컴파일 단계에서 오류가 납니다.

이 프로젝트는 `release` 를 21 로 지정하고 JDK 21 로 빌드하므로 두 방식의 결과가 같지만, `release` 를 쓰는 편이 안전합니다. `source` 와 `target` 속성은 `release` 가 있으면 무시됩니다.

### 1.2 `-parameters` 컴파일 인자

기본 설정으로 컴파일하면 메서드 파라미터의 이름이 클래스 파일에 보존되지 않고 `arg0`, `arg1` 로 바뀝니다. `-parameters` 인자는 원래 이름을 유지하게 합니다.

이 설정은 이 프로젝트에서 두 곳에 필수적입니다.

**Spring MVC 의 파라미터 바인딩**

```java
public void get(@RequestParam("seq") int seq, ...) { ... }
```

`@RequestParam("seq")` 처럼 이름을 명시하면 문제가 없지만, 이름을 생략한 코드에서는 스프링이 파라미터 이름으로 요청 파라미터를 찾습니다. 이름이 `arg0` 으로 바뀌면 매칭에 실패합니다. Spring Framework 6 은 이 상황에서 애플리케이션 시작 시점에 오류를 발생시킵니다.

**Spring Security 표현식의 파라미터 참조**

```java
@PreAuthorize("principal.username == #board.writer")
public String modify(BoardDTO board, ...) { ... }
```

`#board` 는 `board` 라는 이름의 파라미터를 참조합니다. 이름이 보존되지 않으면 표현식 평가에서 파라미터를 찾지 못합니다.

---

## 2. 런타임 환경

`Dockerfile`:

```dockerfile
FROM maven:3.9.6-eclipse-temurin-21 AS build
...
FROM tomcat:10.1-jdk21-openjdk-slim
```

빌드와 실행 모두 JDK 21 을 사용합니다. Eclipse Temurin 은 Eclipse Adoptium 프로젝트가 배포하는 OpenJDK 빌드입니다.

Tomcat 10.1 을 선택한 것은 Jakarta EE 네임스페이스 때문입니다. 자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

---

## 3. 프로젝트에서 사용하는 언어 기능

### 3.1 java.time 패키지

`src/main/java/org/zerock/dto/BoardDTO.java`:

```java
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

private LocalDateTime regdate;
private LocalDateTime updatedate;

public String getCreatedDate() {
    return regdate == null ? "" : regdate.format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm"));
}
```

`java.time` 은 Java 8 에서 도입된 날짜·시간 API 이며, 기존의 `java.util.Date` 와 `java.util.Calendar` 를 대체합니다. 차이점은 다음과 같습니다.

| 항목 | `java.util.Date` | `java.time.LocalDateTime` |
| :--- | :--- | :--- |
| 불변성 | 가변(`setTime()` 존재) | 불변(변경 시 새 객체 반환) |
| 스레드 안전성 | 안전하지 않음 | 안전함 |
| 월 표기 | 0부터 시작(1월이 0) | 1부터 시작 |
| 포매터 | `SimpleDateFormat` (스레드 안전하지 않음) | `DateTimeFormatter` (스레드 안전함) |

`SimpleDateFormat` 을 여러 스레드가 공유하면 내부 상태가 손상되어 잘못된 날짜가 출력됩니다. 웹 애플리케이션의 싱글턴 빈에 `SimpleDateFormat` 을 필드로 두는 것이 대표적인 오류입니다. `DateTimeFormatter` 는 불변이므로 공유해도 안전합니다.

다만 `getCreatedDate()` 는 호출될 때마다 `DateTimeFormatter.ofPattern(...)` 을 새로 만듭니다. 목록에 게시글이 10개 있으면 10번 생성됩니다. 포매터를 상수로 빼면 반복 생성을 피할 수 있습니다.

```java
private static final DateTimeFormatter DATE_FORMAT =
        DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm");

public String getCreatedDate() {
    return regdate == null ? "" : regdate.format(DATE_FORMAT);
}
```

**MyBatis 와 `LocalDateTime`**: MyBatis 3.4.5 이상은 `LocalDateTime` 을 기본으로 처리하므로 별도의 타입 핸들러 등록이 필요하지 않습니다. 이 프로젝트는 3.5.19 를 사용하므로 해당 범위에 들어갑니다.

**Jackson 과 `LocalDateTime`**: Jackson 은 기본 상태로는 `LocalDateTime` 을 제대로 직렬화하지 못합니다. `jackson-datatype-jsr310` 의존성과 `@JsonFormat` 어노테이션이 그 문제를 다룹니다. 자세한 내용은 [[Jackson-JSON]] 에 있습니다.

### 3.2 스트림 API

`src/main/java/org/zerock/security/domain/CustomUser.java`:

```java
public CustomUser(MemberDTO vo) {
    super(vo.getId(), vo.getPassword(),
            vo.getAuthList() == null ? java.util.Collections.emptyList()
                    : vo.getAuthList().stream()
                            .map(auth -> new SimpleGrantedAuthority(auth.getRole()))
                            .collect(Collectors.toList()));

    this.member = vo;
}
```

스트림은 컬렉션의 원소를 순차적으로 변환하고 모으는 연산을 연결해서 표현하는 API 입니다. 위 코드는 `List<AuthDTO>` 를 `List<SimpleGrantedAuthority>` 로 변환합니다.

반복문으로 쓰면 다음과 같습니다.

```java
List<SimpleGrantedAuthority> authorities = new ArrayList<>();
for (AuthDTO auth : vo.getAuthList()) {
    authorities.add(new SimpleGrantedAuthority(auth.getRole()));
}
```

스트림 방식은 "무엇을 하는가"(각 권한을 변환해서 모은다)가 드러나고, 반복문 방식은 "어떻게 하는가"(리스트를 만들고 순회하며 추가한다)가 드러납니다.

`.map()` 은 각 원소를 다른 값으로 변환하는 중간 연산이고, `.collect()` 는 결과를 모으는 종단 연산입니다. 종단 연산이 호출되기 전까지 중간 연산은 실행되지 않습니다.

Java 16 이상에서는 `.collect(Collectors.toList())` 대신 `.toList()` 를 쓸 수 있습니다. 다만 `.toList()` 가 반환하는 리스트는 수정할 수 없는 불변 리스트이므로 동작이 완전히 같지는 않습니다. `super()` 생성자에 전달하는 이 경우에는 수정할 일이 없으므로 교체해도 무방합니다.

### 3.3 var 를 쓰지 않는 코드 스타일

Java 10 부터 지역 변수의 타입을 `var` 로 추론할 수 있으나, 이 프로젝트는 모든 변수에 명시적 타입을 적습니다.

```java
MemberDTO member = service.get(principal.getName());
AuthDTO auth = new AuthDTO();
int total = service.getTotal(cri);
```

기존 코드의 스타일을 유지하는 것이 일관성 면에서 낫습니다.

---

## 4. 활용을 검토할 만한 기능

### 4.1 레코드

레코드(record)는 Java 16 에서 정식 도입된, 데이터 보관 전용 클래스를 간결하게 선언하는 문법입니다.

```java
public record PageInfo(int startPage, int endPage, boolean prev, boolean next) {}
```

컴파일러가 생성자, 게터(필드 이름과 같은 이름의 메서드), `equals()`, `hashCode()`, `toString()` 을 자동으로 만듭니다. 모든 필드는 `final` 이며 세터는 생성되지 않습니다.

**이 프로젝트의 DTO 를 레코드로 바꿀 수 있는가**: 대부분 불가능합니다. 이유는 다음과 같습니다.

- MyBatis 의 `resultType` 매핑은 기본 생성자로 객체를 만든 뒤 세터를 호출합니다. 레코드에는 기본 생성자와 세터가 없습니다. 생성자 기반 매핑(`<constructor>` 요소)을 사용하면 가능하지만 XML 이 길어집니다.
- Spring MVC 의 폼 바인딩도 기본 생성자와 세터를 사용합니다.
- `MemberServiceImpl.join()` 은 `member.setPassword(...)` 로 필드를 변경합니다. 레코드는 변경이 불가능하므로 새 객체를 만들어야 합니다.
- `<selectKey>` 의 `keyProperty` 는 세터로 값을 설정합니다.

계층 간에 값을 전달하기만 하고 변경이 없는 응답 전용 객체에는 레코드가 적합합니다. `PageDTO` 는 생성자에서 값을 계산한 뒤 변경하지 않으므로 후보가 될 수 있으나, JSP 의 EL 표현식 `${pageMaker.startPage}` 가 `getStartPage()` 를 찾는다는 점을 확인해야 합니다. 레코드의 접근자 이름은 `startPage()` 이므로 EL 규칙과 맞지 않습니다.

### 4.2 텍스트 블록

텍스트 블록은 Java 15 에서 도입된 여러 줄 문자열 리터럴입니다.

```java
String query = """
    SELECT * FROM board
    WHERE delflag = false
    ORDER BY seq DESC
    """;
```

이 프로젝트는 SQL 을 XML 에 두므로 자바 코드에 긴 문자열이 없습니다. MyBatis 의 `@Select` 어노테이션으로 SQL 을 자바에 직접 적는 방식을 쓴다면 유용합니다.

### 4.3 switch 패턴 매칭

Java 21 에서 정식 도입되었습니다. 타입 검사와 형변환을 한 번에 처리합니다.

```java
// 기존 방식
if (obj instanceof BoardDTO) {
    BoardDTO board = (BoardDTO) obj;
    return board.getTitle();
}

// instanceof 패턴 매칭 (Java 16)
if (obj instanceof BoardDTO board) {
    return board.getTitle();
}

// switch 패턴 매칭 (Java 21)
return switch (obj) {
    case BoardDTO board -> board.getTitle();
    case ReplyDTO reply -> reply.getReplyText();
    default -> "";
};
```

현재 코드에는 타입에 따라 분기하는 부분이 없어 적용할 자리가 없습니다.

---

## 5. Java 21 과 Lombok 의 호환

커밋 이력에 다음 두 기록이 있습니다.

```
64824ed chore: configure lombok annotation processor path in maven compiler plugin
e9ef75c chore: downgrade lombok version to 1.18.34 in pom.xml
```

Lombok 은 자바 컴파일러의 내부 구조에 직접 접근하여 코드를 생성하므로, JDK 버전이 올라갈 때 호환 문제가 자주 발생합니다. 두 커밋은 그 문제를 다룬 조치입니다. 자세한 내용은 [[Lombok]] 에 있습니다.

---

## 6. 관련 문서

- [[Maven-Build]] — 컴파일러 플러그인 설정
- [[Lombok]] — 어노테이션 프로세서
- [[Jackson-JSON]] — `LocalDateTime` 직렬화
- [[Docker-and-Tomcat-Deployment]] — 런타임 JDK
