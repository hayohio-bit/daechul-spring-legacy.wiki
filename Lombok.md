# Lombok

이 문서는 Lombok 1.18.34 의 동작 원리와, 이 프로젝트에서 사용하는 어노테이션을 설명합니다.

---

## 1. Lombok 이 동작하는 방식

Lombok 은 어노테이션 프로세서입니다. 어노테이션 프로세서란 자바 컴파일 과정에 끼어들어 소스 코드를 읽고 새 코드를 만들어 내는 도구를 가리킵니다.

컴파일 과정은 다음 순서로 진행됩니다.

```
1. 소스 파일을 읽어 구문 트리(AST)를 만듭니다
2. 어노테이션 프로세서가 실행됩니다   ← Lombok 이 여기에서 동작
3. 구문 트리를 검증하고 바이트코드를 생성합니다
```

Lombok 은 2번 단계에서 구문 트리를 직접 수정합니다. `@Getter` 가 붙은 클래스를 발견하면 게터 메서드에 해당하는 노드를 트리에 추가합니다. 3번 단계는 수정된 트리를 보고 바이트코드를 만들므로, 결과 클래스 파일에는 게터가 존재합니다.

이 방식의 결과는 두 가지입니다.

- **생성된 코드는 소스 파일에 나타나지 않습니다.** `.java` 파일에는 여전히 게터가 보이지 않지만 `.class` 파일에는 들어 있습니다.
- **실행 시점에는 Lombok 이 필요하지 않습니다.** 그래서 `pom.xml` 의 스코프가 `provided` 입니다.

### 1.1 IDE 에서 오류로 표시되는 경우

IDE 는 자체 컴파일러로 코드를 분석하므로, Lombok 플러그인이 설치되어 있지 않으면 생성된 메서드의 존재를 알지 못합니다. `mapper.insertSelectKey(board)` 같은 호출이 "메서드를 찾을 수 없음"으로 표시되거나 `log` 변수가 해석되지 않습니다.

`mvn compile` 은 정상적으로 통과하는데 IDE 에만 오류가 보인다면 플러그인 설치 여부를 먼저 확인하시기 바랍니다.

- Eclipse / STS — `lombok.jar` 를 실행해 설치 프로그램으로 IDE 에 등록합니다.
- IntelliJ IDEA — Lombok 플러그인을 설치하고 어노테이션 처리를 활성화합니다.
- VS Code — Java 확장팩과 함께 Lombok 확장을 설치합니다.

---

## 2. pom.xml 설정

### 2.1 의존성

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>${lombok.version}</version>
    <scope>provided</scope>
</dependency>
```

### 2.2 어노테이션 프로세서 경로

```xml
<plugin>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

`<annotationProcessorPaths>` 를 지정하지 않으면 컴파일러가 클래스패스 전체에서 프로세서를 찾습니다. 대개 동작하지만, 다음 상황에서 문제가 됩니다.

- 다른 라이브러리가 자체 어노테이션 프로세서를 포함하고 있으면 함께 실행되어 예상하지 못한 코드가 생성될 수 있습니다.
- 클래스패스 구성이 바뀌면 프로세서를 찾지 못해 빌드 결과가 달라집니다.

명시적으로 지정하면 Lombok 만 실행되며, 빌드 결과가 환경에 상관없이 같아집니다.

### 2.3 버전을 내린 이유

커밋 이력에 다음 기록이 있습니다.

```
e9ef75c chore: downgrade lombok version to 1.18.34 in pom.xml
```

Lombok 은 자바 컴파일러의 내부 API 에 직접 접근하므로, JDK 버전이 올라가면 내부 구조 변경으로 동작하지 않는 경우가 생깁니다. 반대로 Lombok 버전이 특정 JDK 와 맞지 않아 컴파일이 실패하기도 합니다.

증상은 대체로 다음과 같은 오류입니다.

```
java.lang.ExceptionInInitializerError
  ... com.sun.tools.javac.processing.JavacProcessingEnvironment
```

또는 컴파일은 통과했으나 게터가 생성되지 않아 실행 시점에 메서드를 찾을 수 없는 오류가 발생합니다.

커밋 메시지는 버전을 내린 사실만 기록하고 있으므로, 어떤 오류가 발생했는지는 커밋 내용만으로는 확인할 수 없습니다. Java 21 과의 호환 문제를 다룬 조치로 보이지만, 이는 커밋 이력에서 확인한 사실이 아니라 추정입니다.

---

## 3. 사용하는 어노테이션

### 3.1 @RequiredArgsConstructor

이 프로젝트에서 가장 중요하게 쓰이는 어노테이션입니다.

`src/main/java/org/zerock/service/BoardServiceImpl.java`:

```java
@Service
@Log4j2
@RequiredArgsConstructor
public class BoardServiceImpl implements BoardService {

	private final BoardMapper mapper;
	// ...
}
```

`final` 로 선언되었고 초기화되지 않은 필드, 그리고 `@NonNull` 이 붙은 필드를 매개변수로 받는 생성자를 만듭니다. 생성되는 코드는 다음과 같습니다.

```java
public BoardServiceImpl(BoardMapper mapper) {
    this.mapper = mapper;
}
```

스프링은 생성자가 하나뿐인 클래스에서 `@Autowired` 없이도 그 생성자로 의존성을 주입하므로, 이 조합만으로 생성자 주입이 완성됩니다.

의존성이 두 개인 경우도 같습니다.

`src/main/java/org/zerock/service/ReplyServiceImpl.java`:

```java
@Service
@Log4j2
@RequiredArgsConstructor
public class ReplyServiceImpl implements ReplyService {

    private final ReplyMapper mapper;
    private final BoardMapper boardMapper;
    // ...
}
```

생성자는 `ReplyServiceImpl(ReplyMapper mapper, BoardMapper boardMapper)` 형태가 됩니다. **필드 선언 순서가 생성자 매개변수 순서를 결정합니다.** 필드 순서를 바꾸면 생성자 시그니처가 바뀌므로, 같은 타입의 필드가 여러 개인 경우에는 주입되는 값이 뒤바뀔 수 있습니다. 이 프로젝트에서는 타입이 모두 다르므로 스프링이 타입으로 구분합니다.

`MemberServiceImpl` 은 매퍼와 인코더를 함께 주입받습니다.

```java
@Service
@Log4j2
@RequiredArgsConstructor
public class MemberServiceImpl implements MemberService {

    private final MemberMapper mapper;
    private final PasswordEncoder passwordEncoder;
    // ...
}
```

`PasswordEncoder` 는 인터페이스이고, 실제 주입되는 객체는 `security-context.xml` 에 선언된 `BCryptPasswordEncoder` 빈입니다. 스프링이 타입으로 후보를 찾으며, `BCryptPasswordEncoder` 가 `PasswordEncoder` 를 구현하므로 매칭됩니다.

이 구조 덕분에 서비스 코드는 어떤 해시 알고리즘을 쓰는지 알지 못합니다. XML 의 빈 클래스만 바꾸면 알고리즘을 교체할 수 있습니다.

### 3.2 @Log4j2

```java
@Log4j2
public class BoardServiceImpl implements BoardService {
    public void register(BoardDTO board) {
        log.info("register......" + board);
    }
}
```

다음 필드를 생성합니다.

```java
private static final org.apache.logging.log4j.Logger log =
        org.apache.logging.log4j.LogManager.getLogger(BoardServiceImpl.class);
```

`static final` 이므로 클래스당 하나만 만들어지고 인스턴스마다 생성되지 않습니다. 로거 이름이 클래스의 전체 이름이 되므로, `log4j2.xml` 에서 패키지 단위로 로그 레벨을 제어할 수 있습니다.

Lombok 은 로깅 프레임워크별로 서로 다른 어노테이션을 제공합니다.

| 어노테이션 | 생성되는 로거 타입 |
| :--- | :--- |
| `@Log4j2` | `org.apache.logging.log4j.Logger` |
| `@Slf4j` | `org.slf4j.Logger` |
| `@Log` | `java.util.logging.Logger` |
| `@CommonsLog` | `org.apache.commons.logging.Log` |

이 프로젝트는 `@Log4j2` 를 사용하므로 Log4j2 API 에 직접 의존합니다. `@Slf4j` 를 쓰면 파사드에만 의존하게 되어 로깅 구현체를 교체하기 쉬워집니다. 다만 `CustomUserDetailsService` 만 SLF4J 를 직접 사용합니다.

```java
private static final Logger log = LoggerFactory.getLogger(CustomUserDetailsService.class);
```

한 프로젝트 안에 두 방식이 섞여 있으나, `log4j-slf4j-impl` 이 SLF4J 호출을 Log4j2 로 전달하므로 출력 결과는 동일하게 `log4j2.xml` 설정을 따릅니다. 자세한 내용은 [[Logging-Log4j2]] 에 있습니다.

### 3.3 @Data

`src/main/java/org/zerock/dto/BoardDTO.java`:

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class BoardDTO {
  private int seq;
  private String writer;
  // ...
}
```

`@Data` 는 여러 어노테이션을 한꺼번에 적용합니다.

| 포함되는 것 | 생성되는 것 |
| :--- | :--- |
| `@Getter` | 모든 필드의 게터 |
| `@Setter` | `final` 이 아닌 모든 필드의 세터 |
| `@ToString` | 모든 필드를 포함하는 `toString()` |
| `@EqualsAndHashCode` | 모든 필드를 비교하는 `equals()` 와 `hashCode()` |
| `@RequiredArgsConstructor` | `final` 필드를 받는 생성자 |

**`@Data` 사용 시 주의할 점**

`@ToString` 은 모든 필드를 출력합니다. 비밀번호나 개인 정보를 담는 클래스에 `@Data` 를 쓰면 로그에 그 값이 그대로 남습니다.

이 프로젝트에서 `MemberDTO` 는 `@Data` 를 쓰지 않고 게터와 세터를 직접 작성했습니다. `MemberController` 에 다음 로그가 있으므로 이 선택이 유효하게 작동합니다.

```java
log.info("join: " + member);
```

`MemberDTO` 에 `toString()` 이 정의되어 있지 않으므로 `Object.toString()` 의 기본 형식(`org.zerock.dto.MemberDTO@1a2b3c4d`)이 출력되고 비밀번호는 노출되지 않습니다. `@Data` 를 붙였다면 평문 비밀번호가 로그 파일에 기록되었을 것입니다.

다만 `MemberDTO` 가 게터와 세터를 직접 작성한 이유가 이 점을 고려한 것인지, 다른 이유인지는 코드와 커밋 메시지만으로는 확인할 수 없습니다.

`@EqualsAndHashCode` 도 주의가 필요합니다. 모든 필드를 비교하므로, 식별자만 같으면 같은 객체로 보아야 하는 도메인 객체에는 적합하지 않을 수 있습니다.

### 3.4 @NoArgsConstructor 와 @AllArgsConstructor

```java
@NoArgsConstructor      // BoardDTO()
@AllArgsConstructor     // BoardDTO(int, String, String, String, int, LocalDateTime, LocalDateTime, boolean, int)
```

`@NoArgsConstructor` 가 필요한 이유는 MyBatis 와 Spring MVC 가 모두 기본 생성자로 객체를 만든 뒤 세터를 호출하기 때문입니다. `@AllArgsConstructor` 나 `@Builder` 를 붙이면 컴파일러가 기본 생성자를 자동으로 만들지 않으므로, 명시적으로 `@NoArgsConstructor` 를 추가해야 합니다.

이것이 빠지면 다음과 같은 오류가 발생합니다.

```
org.apache.ibatis.reflection.ReflectionException:
  Error instantiating class org.zerock.dto.BoardDTO with invalid types () or values ().
  Cause: java.lang.NoSuchMethodException: org.zerock.dto.BoardDTO.<init>()
```

### 3.5 @Builder

```java
@Builder
public class BoardDTO { ... }
```

빌더 패턴을 적용한 코드를 생성합니다. 사용 형태는 다음과 같습니다.

```java
BoardDTO board = BoardDTO.builder()
        .writer("user01")
        .title("제목")
        .content("내용")
        .build();
```

생성자에 인자를 순서대로 나열하는 방식과 비교하면 각 값이 어느 필드인지 이름으로 드러나고, 일부 필드만 설정할 수 있습니다. 필드가 많은 클래스에서 값의 순서를 잘못 넣는 실수를 줄입니다.

현재 저장소의 제품 코드에서는 빌더가 사용되지 않습니다. 테스트 데이터를 만들 때 유용하게 쓸 수 있습니다.

### 3.6 @Getter, @Setter, @ToString 개별 사용

`src/main/java/org/zerock/dto/Criteria.java`:

```java
@Getter
@Setter
@ToString
public class Criteria {
    private int pageNum;
    private int amount;
    // ...
}
```

`@Data` 대신 필요한 것만 붙인 형태입니다. `@EqualsAndHashCode` 가 필요하지 않은 경우 이 방식이 더 명확합니다.

`@ToString` 이 붙어 있으므로 `log.info("list: " + cri)` 가 다음과 같이 출력됩니다.

```
Criteria(pageNum=2, amount=10)
```

`src/main/java/org/zerock/dto/PageDTO.java`:

```java
@Getter
@ToString
public class PageDTO {
    private int startPage;
    private int endPage;
    private boolean prev, next;
    private int total;
    private Criteria cri;

    public PageDTO(Criteria cri, int total) { ... }
}
```

`@Setter` 가 없습니다. `PageDTO` 는 생성자에서 모든 값을 계산하며 이후 변경할 이유가 없기 때문입니다. 세터를 만들지 않으면 외부에서 값을 바꿀 수 없으므로, 계산 결과와 어긋난 상태가 되는 것을 막습니다.

`boolean` 필드의 게터 이름에 유의하시기 바랍니다. Lombok 은 `boolean` 타입 필드에 `is` 로 시작하는 게터를 만듭니다. `prev` 필드의 게터는 `isPrev()` 입니다. JSP 의 EL 표현식 `${pageMaker.prev}` 는 `getPrev()` 와 `isPrev()` 를 모두 찾으므로 정상 동작합니다.

---

## 4. 어노테이션별 사용 현황

| 클래스 | 적용된 Lombok 어노테이션 |
| :--- | :--- |
| `BoardController` | `@Log4j2`, `@RequiredArgsConstructor` |
| `MemberController` | `@Log4j2`, `@RequiredArgsConstructor` |
| `ReplyController` | `@Log4j2`, `@RequiredArgsConstructor` |
| `CommonController` | `@Log4j2` |
| `BoardServiceImpl` | `@Log4j2`, `@RequiredArgsConstructor` |
| `MemberServiceImpl` | `@Log4j2`, `@RequiredArgsConstructor` |
| `ReplyServiceImpl` | `@Log4j2`, `@RequiredArgsConstructor` |
| `BoardDTO` | `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@Builder` |
| `ReplyDTO` | `@Data` |
| `BoardListPaginDTO` | `@Data`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor` |
| `Criteria` | `@Getter`, `@Setter`, `@ToString` |
| `PageDTO` | `@Getter`, `@ToString` |
| `MemberDTO` | 사용하지 않음 (게터·세터 직접 작성) |
| `AuthDTO` | 사용하지 않음 (게터·세터 직접 작성) |
| `CustomUser` | 사용하지 않음 |
| `CustomUserDetailsService` | 사용하지 않음 (SLF4J 직접 사용) |

`CommonController` 는 의존성이 없으므로 `@RequiredArgsConstructor` 가 붙어 있지 않습니다. `final` 필드가 없으면 이 어노테이션은 인자 없는 생성자를 만들 뿐이므로 붙이지 않는 편이 명확합니다.

---

## 5. 사용하지 않지만 알아 둘 어노테이션

**`@Value`** — 모든 필드를 `final` 로 만들고 세터를 생성하지 않는 불변 클래스용 어노테이션입니다. `@Data` 의 불변 버전에 해당합니다. Spring 의 `@Value`(설정 값 주입)와 이름이 같으므로 import 를 혼동하기 쉽습니다.

**`@NonNull`** — 필드나 파라미터에 붙이면 `null` 검사 코드를 생성하고, `null` 이면 `NullPointerException` 을 던집니다.

**`@SneakyThrows`** — 검사 예외를 `throws` 선언 없이 던질 수 있게 합니다. 예외 처리를 건너뛰게 만들므로 사용에 신중해야 합니다.

**`@Cleanup`** — 지역 변수에 붙이면 블록이 끝날 때 `close()` 를 호출합니다. try-with-resources 가 같은 기능을 표준 문법으로 제공하므로 필요성이 낮습니다.

---

## 6. Lombok 도입의 비용

Lombok 은 코드량을 줄이지만 다음 비용이 따릅니다.

- **IDE 플러그인이 필요합니다.** 새 참여자의 환경 설정 단계가 하나 늘어납니다.
- **JDK 업그레이드에 민감합니다.** 이 프로젝트의 버전 하향 커밋이 그 사례입니다.
- **생성된 코드가 보이지 않습니다.** `@Data` 가 만든 `equals()` 의 동작을 확인하려면 바이트코드를 디컴파일해야 합니다.
- **표준이 아닙니다.** 컴파일러 내부 API 에 의존하므로 향후 JDK 변경에 영향을 받을 수 있습니다.

레코드는 게터와 `equals()`, `hashCode()`, `toString()` 을 표준 문법으로 제공하므로 일부 용도를 대체할 수 있습니다. 다만 이 프로젝트의 DTO 는 MyBatis 와 Spring MVC 가 기본 생성자와 세터를 요구하므로 레코드로 바꾸기 어렵습니다. 자세한 내용은 [[Java-21]] 의 "레코드" 절에 있습니다.

---

## 7. 관련 문서

- [[Spring-Framework-Core]] — 생성자 주입
- [[Java-21]] — 컴파일러 설정과 레코드
- [[Maven-Build]] — 어노테이션 프로세서 경로
- [[Logging-Log4j2]] — `@Log4j2` 가 생성하는 로거
