# 테스트 (JUnit + Spring Test)

이 문서는 이 프로젝트의 테스트 구성과, JUnit 5 계열 및 Spring TestContext 프레임워크의 사용 방식을 설명합니다.

---

## 1. 테스트 클래스 목록

```
src/test/java/org/zerock/
├── db/
│   └── DBTests.java              데이터소스 빈 확인
├── mapper/
│   ├── BoardMapperTests.java     게시글 매퍼 (테스트 메서드 9개)
│   ├── MemberMapperTests.java    회원 매퍼
│   └── ReplyMapperTests.java     댓글 매퍼
└── service/
    └── BoardServiceTests.java    게시글 서비스
```

컨트롤러에 대한 테스트는 없습니다. 웹 계층을 검증하려면 `MockMvc` 를 사용하는 별도 구성이 필요합니다.

---

## 2. 의존성

```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-test</artifactId>
    <version>${spring.version}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-api</artifactId>
    <version>${junit.version}</version>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter-engine</artifactId>
    <version>${junit.version}</version>
    <scope>test</scope>
</dependency>
```

`junit.version` 은 `6.0.1` 이며, `org.junit.jupiter` 그룹의 해당 버전이 Maven Central 에 게시되어 있음을 확인했습니다.

`api` 와 `engine` 이 나뉘어 있는 것은 JUnit 5 의 구조 때문입니다.

| 모듈 | 역할 |
| :--- | :--- |
| Jupiter API | 테스트를 작성할 때 쓰는 어노테이션과 단언 메서드 |
| Jupiter Engine | 작성된 테스트를 발견하고 실행하는 엔진 |
| Platform | 엔진을 구동하는 기반. IDE 와 빌드 도구가 이 계층과 통신합니다 |

컴파일에는 API 만 필요하고 실행에는 엔진이 필요하므로, 엔진을 빼면 테스트가 발견되지 않고 "테스트 없음"으로 통과합니다.

`maven-surefire-plugin` 은 3.2.5 를 사용합니다. JUnit 5 이상을 실행하려면 Surefire 2.22.0 이상이 필요하며 이 조건을 충족합니다.

---

## 3. 테스트의 공통 구조

`src/test/java/org/zerock/db/DBTests.java`:

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
@Log4j2
class DBTests {

	@Autowired
	private DataSource dataSource;

	@Test
	void testConnection() {
		assertNotNull(dataSource);
		log.info("✅ HikariCP DataSource 연결 성공");
		log.info("Datasource 클래스: {}", dataSource.getClass().getName());
	}
}
```

### 3.1 @ExtendWith(SpringExtension.class)

JUnit 5 는 확장 모델을 제공하며, `@ExtendWith` 로 테스트 실행 과정에 개입할 확장을 등록합니다.

`SpringExtension` 은 Spring TestContext 프레임워크를 JUnit 5 에 연결합니다. 이 확장이 하는 일은 다음과 같습니다.

1. 테스트 클래스의 `@ContextConfiguration` 을 읽어 스프링 컨텍스트를 생성합니다.
2. 테스트 인스턴스의 `@Autowired` 필드에 빈을 주입합니다.
3. 생성한 컨텍스트를 캐시하여 같은 설정을 쓰는 테스트 클래스끼리 재사용합니다.

JUnit 4 에서는 `@RunWith(SpringJUnit4ClassRunner.class)` 를 사용했습니다. JUnit 5 로 옮길 때 이 부분을 바꾸지 않으면 스프링 컨텍스트가 뜨지 않아 `@Autowired` 필드가 `null` 이 됩니다.

### 3.2 @ContextConfiguration

```java
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
```

어느 설정 파일로 컨텍스트를 만들지 지정합니다.

`file:` 접두사는 파일 시스템 경로를 뜻하며, 프로젝트 루트를 기준으로 해석됩니다. `root-context.xml` 이 `src/main/webapp` 아래에 있어 클래스패스에 포함되지 않기 때문에 이 방식을 씁니다.

`classpath:` 접두사를 쓰려면 설정 파일이 `src/main/resources` 아래에 있어야 합니다.

**경로가 실행 위치에 의존합니다**: 상대 경로이므로 Maven 이 프로젝트 루트에서 실행될 때만 해석됩니다. IDE 에서 작업 디렉터리를 다르게 설정하면 파일을 찾지 못합니다.

**웹 계층이 포함되지 않습니다**: `servlet-context.xml` 을 지정하지 않으므로 컨트롤러와 뷰 리졸버는 컨텍스트에 없습니다. 서비스와 매퍼만 검증하는 구성입니다. 두 컨텍스트의 분리 구조가 이 테스트를 가능하게 합니다. 자세한 내용은 [[Spring-Framework-Core]] 에 있습니다.

**보안 설정도 포함되지 않습니다**: `security-context.xml` 이 없으므로 `BCryptPasswordEncoder` 빈이 존재하지 않습니다. `MemberServiceImpl` 은 `PasswordEncoder` 를 주입받으므로, 이 서비스를 테스트하려면 설정 파일을 추가로 지정해야 합니다.

```java
@ContextConfiguration({
    "file:src/main/webapp/WEB-INF/spring/root-context.xml",
    "file:src/main/webapp/WEB-INF/spring/security-context.xml"
})
```

---

## 4. 테스트 작성 방식

`src/test/java/org/zerock/mapper/BoardMapperTests.java`:

```java
@Test
@DisplayName("getList - 전체 게시글 조회")
void testGetList() {
    List<BoardDTO> list = boardMapper.getList();
    assertNotNull(list);
    log.info("BoardMapper getList() 반환 개수: {}", list.size());
}

@Test
@DisplayName("getListWithPaging - 페이징 조회")
void testGetListWithPaging() {
    Criteria cri = new Criteria();
    cri.setPageNum(1);
    cri.setAmount(10);
    List<BoardDTO> list = boardMapper.getListWithPaging(cri);
    assertNotNull(list);
    log.info("페이징 조회 결과 개수: {}", list.size());
}
```

### 4.1 어노테이션

| 어노테이션 | 역할 |
| :--- | :--- |
| `@Test` | 이 메서드를 테스트로 실행합니다 |
| `@DisplayName` | 실행 결과에 표시할 이름을 지정합니다. 공백과 한글을 쓸 수 있습니다 |

JUnit 5 의 테스트 클래스와 메서드는 `public` 일 필요가 없습니다. 위 코드가 접근 제어자 없이 선언된 것은 그 때문입니다. JUnit 4 에서는 `public` 이 필수였습니다.

### 4.2 단언 메서드

```java
import static org.junit.jupiter.api.Assertions.assertNotNull;
import static org.junit.jupiter.api.Assertions.assertTrue;
```

`org.junit.jupiter.api.Assertions` 에서 정적 임포트합니다. JUnit 4 의 `org.junit.Assert` 와 패키지가 다르므로, 버전을 옮길 때 임포트를 바꿔야 합니다.

| 메서드 | 검증 내용 |
| :--- | :--- |
| `assertNotNull(x)` | `x` 가 `null` 이 아님 |
| `assertEquals(기대, 실제)` | 두 값이 같음 |
| `assertTrue(조건)` | 조건이 참 |
| `assertThrows(예외타입, 실행)` | 지정한 예외가 발생함 |

JUnit 5 는 인자 순서가 JUnit 4 와 다른 부분이 있습니다. 메시지를 전달할 때 JUnit 4 는 첫 번째, JUnit 5 는 마지막에 놓습니다.

```java
// JUnit 4
assertEquals("메시지", 기대값, 실제값);

// JUnit 5
assertEquals(기대값, 실제값, "메시지");
```

---

## 5. 현재 테스트의 특성

### 5.1 실제 데이터베이스에 연결합니다

`root-context.xml` 로 컨텍스트를 만들므로 HikariCP 가 실제 MySQL 에 연결합니다. 데이터베이스가 실행 중이지 않으면 컨텍스트 생성 단계에서 실패하고, 모든 테스트가 오류로 끝납니다.

`pom.xml` 에 H2 인메모리 데이터베이스 의존성이 준비되어 있었으나 주석으로 비활성화되어 있습니다.

```xml
<!-- H2 Database (테스트용) 추가 - 미사용 -->
<!--<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <version>${h2.version}</version>
    <scope>test</scope>
</dependency>-->
```

H2 를 쓰면 데이터베이스 없이 테스트할 수 있지만, MySQL 고유 문법(`LIMIT 시작, 개수`, `LAST_INSERT_ID()`, `ON UPDATE CURRENT_TIMESTAMP`)이 그대로 동작하지 않으므로 SQL 을 수정해야 합니다. H2 의 MySQL 호환 모드를 쓰더라도 완전히 같지는 않습니다.

실제 데이터베이스로 테스트하면 SQL 이 정확히 검증된다는 이점이 있습니다. 대신 실행 환경에 데이터베이스가 필요합니다.

### 5.2 데이터를 실제로 변경합니다

```java
@Test
@DisplayName("insert - 게시글 등록")
void testInsert() {
    BoardDTO board = new BoardDTO();
    board.setTitle("새로 작성하는 글");
    board.setContent("새로 작성하는 내용");
    board.setWriter("newbie");

    boardMapper.insert(board);
    log.info("insert 된 게시글: {}", board);
}

@Test
@DisplayName("delete - 게시글 삭제")
void testDelete() {
    log.info("DELETE COUNT: {}", boardMapper.delete(3)); // 임의의 번호
}

@Test
@DisplayName("update - 게시글 수정")
void testUpdate() {
    BoardDTO board = new BoardDTO();
    board.setSeq(1); // 존재하는 번호여야 함
    board.setTitle("수정된 제목");
    board.setContent("수정된 내용");
    board.setWriter("user00");

    int count = boardMapper.update(board);
    log.info("UPDATE COUNT: {}", count);
}
```

이 테스트들은 데이터베이스의 내용을 실제로 바꾸고 되돌리지 않습니다. 실행할 때마다 글이 하나씩 쌓이고, 3번 글에 삭제 표시가 붙고, 1번 글의 제목이 바뀝니다.

`@Transactional` 을 테스트 클래스나 메서드에 붙이면 이를 해결할 수 있습니다.

```java
@ExtendWith(SpringExtension.class)
@ContextConfiguration("file:src/main/webapp/WEB-INF/spring/root-context.xml")
@Transactional
class BoardMapperTests { ... }
```

**테스트에서의 `@Transactional` 은 제품 코드와 동작이 다릅니다.** Spring TestContext 프레임워크는 각 테스트 메서드를 트랜잭션으로 감싸고, 메서드가 끝나면 성공 여부와 무관하게 **롤백**합니다. 테스트가 데이터베이스를 원래 상태로 되돌리므로 반복 실행해도 결과가 같아집니다.

커밋이 필요한 경우에는 `@Commit` 을 함께 붙입니다.

### 5.3 검증이 약합니다

```java
@Test
void testDelete() {
    log.info("DELETE COUNT: {}", boardMapper.delete(3));
}
```

단언이 없으므로 예외가 발생하지 않는 한 항상 통과합니다. SQL 이 0건을 수정해도, 잘못된 행을 수정해도 성공으로 기록됩니다.

로그로 결과를 출력하는 것은 사람이 눈으로 확인할 때에는 도움이 되지만, 자동화된 검증은 아닙니다.

```java
@Test
@DisplayName("delete - 존재하는 게시글에 삭제 표시가 붙는다")
void testDelete() {
    BoardDTO board = BoardDTO.builder()
            .title("삭제 대상")
            .content("내용")
            .writer("testuser")
            .build();
    boardMapper.insertSelectKey(board);

    int count = boardMapper.delete(board.getSeq());

    assertEquals(1, count);
    assertTrue(boardMapper.read(board.getSeq()).isDelflag());
}
```

테스트 안에서 대상 데이터를 만들면 다음 두 가지가 개선됩니다. 데이터베이스의 기존 상태에 의존하지 않게 되고, 결과를 정확한 값으로 단언할 수 있습니다.

### 5.4 데이터베이스의 기존 상태에 의존합니다

```java
@Test
void testRead() {
    // 해당 seq가 DB에 존재하는지 확인 필요 (예제에서는 1번 사용)
    BoardDTO boardDTO = boardMapper.read(1);
    log.info("seq=1 조회 결과: {}", boardDTO);

    if (boardDTO != null) {
        log.info("title: {}, delFlag: {}", boardDTO.getTitle(), boardDTO.isDelflag());
    }
}
```

주석이 밝히고 있듯이 1번 글이 존재해야 의미가 있습니다. `if (boardDTO != null)` 로 감싸 두었으므로 없어도 통과하지만, 그 경우 아무것도 검증하지 않습니다.

테스트가 통과했다는 사실이 기능이 동작한다는 근거가 되지 못하는 상태입니다.

### 5.5 실행 순서에 의존합니다

`testUpdateReplyCnt` 는 1번 게시글의 댓글 수를 1 증가시킵니다.

```java
@Test
@DisplayName("updateReplyCnt - 댓글 수 업데이트")
void testUpdateReplyCnt() {
    boardMapper.updateReplyCnt(1, 1);
    log.info("1번 게시글 댓글 수 1 증가 완료");
}
```

실제 댓글은 추가하지 않으므로, 이 테스트를 실행할 때마다 `board.replyCnt` 와 실제 댓글 수가 어긋납니다.

JUnit 5 는 테스트 메서드의 실행 순서를 보장하지 않습니다. 순서에 의존하는 테스트는 실행 환경에 따라 결과가 달라집니다.

---

## 6. Docker 빌드에서 테스트를 건너뛰는 이유

```dockerfile
RUN mvn clean package -DskipTests
```

Docker 이미지를 만드는 단계에는 데이터베이스가 없습니다. 테스트를 실행하면 컨텍스트 생성에서 실패하므로 빌드가 진행되지 않습니다.

`-DskipTests` 는 테스트를 컴파일하되 실행만 건너뜁니다. 테스트 코드의 컴파일 오류는 이 단계에서도 발견됩니다.

빌드 과정에서 테스트를 실행하려면, 테스트가 외부 데이터베이스에 의존하지 않아야 합니다. 인메모리 데이터베이스를 쓰거나 Testcontainers 같은 도구로 컨테이너를 띄우는 방식이 있습니다.

---

## 7. 추가할 만한 테스트

### 7.1 컨트롤러 테스트 (MockMvc)

`MockMvc` 는 서블릿 컨테이너 없이 웹 계층을 검증하는 도구입니다.

```java
@ExtendWith(SpringExtension.class)
@WebAppConfiguration
@ContextConfiguration({
    "file:src/main/webapp/WEB-INF/spring/root-context.xml",
    "file:src/main/webapp/WEB-INF/spring/servlet-context.xml"
})
class BoardControllerTests {

    @Autowired
    private WebApplicationContext ctx;

    private MockMvc mockMvc;

    @BeforeEach
    void setup() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(ctx).build();
    }

    @Test
    void testList() throws Exception {
        mockMvc.perform(MockMvcRequestBuilders.get("/board/list")
                        .param("pageNum", "1")
                        .param("amount", "10"))
               .andExpect(MockMvcResultMatchers.status().isOk())
               .andExpect(MockMvcResultMatchers.model().attributeExists("list"))
               .andExpect(MockMvcResultMatchers.model().attributeExists("pageMaker"));
    }
}
```

`@WebAppConfiguration` 은 일반 `ApplicationContext` 대신 `WebApplicationContext` 를 만들도록 지정합니다. 웹 관련 빈이 동작하려면 이 어노테이션이 필요합니다.

`@BeforeEach` 는 각 테스트 메서드 실행 전에 호출되는 메서드를 지정합니다. JUnit 4 의 `@Before` 에 해당합니다.

### 7.2 페이징 계산 단위 테스트

`PageDTO` 는 데이터베이스를 필요로 하지 않는 순수 계산 클래스이므로, 스프링 컨텍스트 없이 빠르게 검증할 수 있습니다.

```java
class PageDTOTests {

    @Test
    @DisplayName("글 47개, 3페이지 조회 시 5페이지까지 표시되고 다음 버튼이 없다")
    void testPageCalculation() {
        Criteria cri = new Criteria(3, 10);
        PageDTO page = new PageDTO(cri, 47);

        assertEquals(1, page.getStartPage());
        assertEquals(5, page.getEndPage());
        assertFalse(page.isPrev());
        assertFalse(page.isNext());
    }

    @Test
    @DisplayName("글 253개, 15페이지 조회 시 11~20페이지가 표시되고 양쪽 버튼이 있다")
    void testMiddlePage() {
        Criteria cri = new Criteria(15, 10);
        PageDTO page = new PageDTO(cri, 253);

        assertEquals(11, page.getStartPage());
        assertEquals(20, page.getEndPage());
        assertTrue(page.isPrev());
        assertTrue(page.isNext());
    }
}
```

이런 테스트는 실행이 빠르고 외부 환경에 의존하지 않으므로 자주 실행할 수 있습니다. 계산식을 바꿀 때 회귀를 즉시 발견합니다.

### 7.3 매개변수화 테스트

같은 로직을 여러 입력으로 검증할 때 사용합니다.

```java
@ParameterizedTest
@CsvSource({
    "1, 10, 0",
    "2, 10, 10",
    "3, 10, 20",
    "5, 20, 80"
})
@DisplayName("getSkip 은 (pageNum - 1) * amount 를 반환한다")
void testGetSkip(int pageNum, int amount, int expected) {
    Criteria cri = new Criteria(pageNum, amount);
    assertEquals(expected, cri.getSkip());
}
```

`@ParameterizedTest` 를 쓰려면 `junit-jupiter-params` 의존성이 추가로 필요합니다.

---

## 8. 테스트 실행

```bash
mvn test                                 # 전체 테스트
mvn test -Dtest=BoardMapperTests         # 특정 클래스
mvn test -Dtest=BoardMapperTests#testGetList   # 특정 메서드
mvn clean package                        # 빌드 과정에서 테스트 실행
mvn clean package -DskipTests            # 테스트 실행 생략
```

결과 보고서는 `target/surefire-reports/` 에 생성됩니다.

---

## 9. 로그 설정

테스트 실행 중의 로그는 `src/main/resources/log4j2.xml` 설정을 따릅니다. 패턴에 `[TEST]` 접두사가 있으므로 모든 로그에 그 문자열이 붙습니다.

```
[TEST] 14:32:07 [main] INFO  o.z.m.BoardMapperTests - BoardMapper getList() 반환 개수: 10
```

테스트 전용 로그 설정이 필요하다면 `src/test/resources/log4j2.xml` 을 만들면 됩니다. 테스트 실행 시에는 테스트 클래스패스가 우선하므로 그 파일이 사용됩니다.

SQL 을 확인하려면 매퍼 패키지의 로그 레벨을 DEBUG 로 설정합니다.

```xml
<Logger name="org.zerock.mapper" level="DEBUG" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

자세한 내용은 [[Logging-Log4j2]] 에 있습니다.

---

## 10. 관련 문서

- [[Spring-Framework-Core]] — 컨텍스트 분리 구조
- [[MyBatis]] — 매퍼 동작
- [[HikariCP-and-DataSource]] — 테스트가 사용하는 데이터소스
- [[Maven-Build]] — Surefire 플러그인
- [[Paging-Implementation]] — 단위 테스트 대상이 되는 계산식
