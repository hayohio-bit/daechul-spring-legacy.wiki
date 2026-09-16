# 트랜잭션 관리

이 문서는 `@Transactional` 의 동작 원리와 이 프로젝트에서의 적용 지점을 설명합니다.

---

## 1. 트랜잭션이란

트랜잭션은 여러 데이터베이스 작업을 하나의 단위로 묶어, 전부 성공하거나 전부 취소되게 하는 장치입니다.

`ReplyServiceImpl.register()` 를 예로 들면 다음 두 작업이 수행됩니다.

1. 게시글의 댓글 수를 1 증가시킵니다.
2. 댓글을 삽입합니다.

1번만 성공하고 2번이 실패하면 댓글 수는 늘었는데 댓글이 없는 상태가 됩니다. 목록 화면에는 `[1]` 이라는 표시가 붙지만 상세 화면에는 댓글이 보이지 않습니다. 트랜잭션으로 묶으면 2번이 실패할 때 1번도 취소됩니다.

트랜잭션의 성질은 ACID 네 글자로 요약됩니다.

| 성질 | 의미 |
| :--- | :--- |
| Atomicity (원자성) | 전부 반영되거나 전부 취소됩니다 |
| Consistency (일관성) | 트랜잭션 전후로 데이터의 제약 조건이 유지됩니다 |
| Isolation (격리성) | 동시에 실행되는 트랜잭션이 서로 간섭하지 않습니다 |
| Durability (지속성) | 커밋된 결과는 장애가 발생해도 보존됩니다 |

---

## 2. 설정

`root-context.xml`:

```xml
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource" />
</bean>

<tx:annotation-driven transaction-manager="transactionManager" />
```

### 2.1 DataSourceTransactionManager

트랜잭션 관리자는 트랜잭션의 시작, 커밋, 롤백을 담당하는 객체입니다. `DataSourceTransactionManager` 는 JDBC 커넥션의 트랜잭션 기능을 직접 사용하는 구현체입니다.

내부 동작은 다음과 같습니다.

| 단계 | 수행 내용 |
| :--- | :--- |
| 시작 | 데이터소스에서 커넥션을 얻고 `setAutoCommit(false)` 를 호출합니다 |
| 진행 중 | 그 커넥션을 스레드 로컬 저장소에 보관해 같은 스레드의 모든 SQL 이 공유하게 합니다 |
| 커밋 | `connection.commit()` 을 호출합니다 |
| 롤백 | `connection.rollback()` 을 호출합니다 |
| 종료 | 커넥션을 풀에 반납합니다 |

스레드 로컬(ThreadLocal)은 스레드마다 독립된 값을 저장하는 자바의 기능입니다. 서블릿 컨테이너는 요청마다 스레드를 할당하므로, 이 방식이 요청별 커넥션 분리를 보장합니다.

MyBatis 가 `SqlSessionFactoryBean` 을 통해 같은 데이터소스를 사용하므로, `@Transactional` 메서드 안에서 실행되는 매퍼 호출은 스레드 로컬에 보관된 같은 커넥션을 사용합니다. 그래서 롤백이 적용됩니다.

**두 빈이 같은 데이터소스를 참조해야 하는 이유**가 여기에 있습니다. 서로 다른 데이터소스를 지정하면 트랜잭션 관리자가 관리하는 커넥션과 MyBatis 가 SQL 을 실행하는 커넥션이 달라져, 롤백을 호출해도 이미 커밋된 SQL 에는 영향이 없습니다.

### 2.2 `<tx:annotation-driven/>`

이 선언이 `@Transactional` 어노테이션을 인식하는 후처리기를 등록합니다. 선언이 없으면 어노테이션은 아무 효과도 내지 않으며, 오류나 경고도 발생하지 않습니다. 트랜잭션이 적용되지 않는 상태로 조용히 동작하므로 발견이 늦어집니다.

트랜잭션이 실제로 적용되는지 확인하려면 로그 레벨을 조정합니다.

```xml
<Logger name="org.springframework.jdbc.datasource.DataSourceTransactionManager" level="DEBUG" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

트랜잭션의 시작과 커밋 시점이 로그로 출력됩니다.

---

## 3. 프록시 기반 동작

### 3.1 프록시가 생성되는 과정

`@Transactional` 은 AOP 로 구현됩니다. 스프링은 해당 어노테이션이 붙은 빈을 감싸는 프록시 객체를 만들고, 컨테이너에는 원본 대신 프록시를 등록합니다.

```
BoardController 가 주입받은 객체
        ↓
  [프록시 객체]
     ├─ 트랜잭션 시작
     ├─ 원본 BoardServiceImpl.get() 호출
     ├─ 정상 종료 → 커밋
     └─ 예외 발생 → 롤백
```

`BoardServiceImpl` 이 `BoardService` 인터페이스를 구현하므로 JDK 동적 프록시가 사용됩니다. 이는 자바 표준 기능으로, 인터페이스를 구현하는 객체를 실행 중에 만들어 냅니다.

인터페이스가 없는 클래스에는 CGLIB 방식이 사용되며, 대상 클래스를 상속한 하위 클래스를 만듭니다. 이 경우 `final` 클래스나 `final` 메서드에는 프록시를 적용할 수 없습니다.

### 3.2 자기 호출 문제

프록시 방식에는 한 가지 제약이 따릅니다. 같은 클래스 안에서 메서드를 직접 호출하면 프록시를 거치지 않습니다.

```java
@Service
public class SomeServiceImpl implements SomeService {

    public void outer() {
        inner();   // 프록시를 거치지 않음. 트랜잭션이 적용되지 않습니다
    }

    @Transactional
    public void inner() {
        // ...
    }
}
```

`outer()` 안의 `inner()` 호출은 `this.inner()` 이며, `this` 는 프록시가 아니라 원본 객체입니다. 프록시는 외부에서 들어오는 호출만 가로챌 수 있습니다.

해결 방법은 두 가지입니다. 트랜잭션이 필요한 메서드를 별도의 빈으로 분리하거나, 진입점 메서드에 `@Transactional` 을 붙이는 것입니다.

현재 이 프로젝트의 서비스 클래스들은 서로의 메서드를 호출하지 않으므로 이 문제가 발생하지 않습니다.

### 3.3 인터페이스가 필요한 이유

이 프로젝트의 모든 서비스는 인터페이스와 구현체로 나뉘어 있습니다.

```
BoardService (인터페이스)
    └─ BoardServiceImpl (구현체)
```

JDK 동적 프록시를 사용하려면 인터페이스가 필요했던 것이 역사적 이유 중 하나입니다. 현재는 CGLIB 방식으로 인터페이스 없이도 프록시를 만들 수 있으므로 이 제약은 사라졌습니다.

그럼에도 인터페이스를 두는 이유는 컨트롤러가 구현 세부 사항에 의존하지 않게 하고, 테스트에서 구현을 교체할 수 있게 하기 위해서입니다. 구현이 하나뿐인 상황에서 인터페이스를 유지하는 것이 과도한 추상화라는 견해도 있으나, 이 프로젝트는 계층 분리를 명시적으로 드러내는 방식을 선택했습니다.

---

## 4. 적용 지점

### 4.1 ReplyServiceImpl

`src/main/java/org/zerock/service/ReplyServiceImpl.java`:

```java
@Transactional
@Override
public int register(ReplyDTO vo) {
    log.info("register......" + vo);
    boardMapper.updateReplyCnt(vo.getBno(), 1);
    return mapper.insert(vo);
}

@Transactional
@Override
public int remove(int rno) {
    log.info("remove......" + rno);
    ReplyDTO vo = mapper.read(rno);
    boardMapper.updateReplyCnt(vo.getBno(), -1);
    return mapper.delete(rno);
}
```

두 메서드가 서로 다른 테이블(`board`, `reply`)을 수정하므로 트랜잭션이 필요합니다.

`remove()` 는 세 단계로 구성됩니다. 삭제할 댓글을 먼저 조회해 어느 게시글의 댓글인지 확인하고, 그 게시글의 댓글 수를 1 줄인 뒤, 댓글을 삭제합니다. 조회 단계가 필요한 이유는 요청 파라미터에 댓글 번호(`rno`)만 있고 게시글 번호(`bno`)가 없기 때문입니다.

`mapper.read(rno)` 가 `null` 을 반환하면 다음 줄의 `vo.getBno()` 에서 `NullPointerException` 이 발생합니다. 이미 삭제된 댓글에 대해 삭제 요청이 다시 들어오는 경우가 그에 해당합니다. `null` 검사를 추가하면 더 명확한 응답을 보낼 수 있습니다.

### 4.2 MemberServiceImpl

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

`members` 삽입과 `member_roles` 삽입이 함께 성공해야 합니다. 회원은 만들어졌는데 권한이 없으면 로그인은 되지만 아무 기능도 쓸 수 없는 상태가 됩니다.

`modify()` 에도 `@Transactional` 이 붙어 있으나 실제 수정은 `mapper.update(member)` 한 번뿐입니다. 단일 SQL 은 데이터베이스가 자체적으로 원자적으로 처리하므로 트랜잭션이 없어도 동작에 차이가 없습니다. 향후 처리가 추가될 것에 대비한 선언으로 볼 수 있습니다.

### 4.3 BoardServiceImpl

```java
@Transactional
@Override
public BoardDTO get(int bno) {
    log.info("get......" + bno);
    mapper.updateHit(bno);
    return mapper.read(bno);
}
```

조회 메서드에 트랜잭션이 붙은 이유는 조회수 증가(`UPDATE`)와 게시글 조회(`SELECT`)를 함께 수행하기 때문입니다.

두 SQL 을 묶는 목적은 두 가지입니다. 첫째, 조회가 실패하면 조회수 증가도 취소되어야 합니다. 둘째, 같은 트랜잭션 안에서 실행되므로 `read()` 가 방금 증가시킨 조회수를 포함한 값을 읽습니다. 트랜잭션이 없으면 `UPDATE` 가 커밋된 시점과 `SELECT` 가 실행되는 시점 사이에 다른 트랜잭션의 변경이 끼어들 수 있습니다.

조회수 증가 방식에도 특성이 있습니다.

```xml
<update id="updateHit">
    UPDATE board SET hit = hit + 1 WHERE seq = #{seq}
</update>
```

`hit = hit + 1` 은 데이터베이스가 현재 값을 읽어 더하는 단일 SQL 이므로, 여러 사용자가 동시에 조회해도 증가분이 유실되지 않습니다. 자바에서 값을 읽어 더한 뒤 다시 쓰는 방식(`SELECT hit` → `UPDATE SET hit = 읽은값 + 1`)이라면 두 요청이 같은 값을 읽어 하나의 증가분이 사라집니다.

### 4.4 트랜잭션이 없는 메서드

| 메서드 | 트랜잭션 | SQL 개수 |
| :--- | :---: | :--- |
| `BoardServiceImpl.register()` | 없음 | 1 (`insertSelectKey`) |
| `BoardServiceImpl.modify()` | 없음 | 1 |
| `BoardServiceImpl.remove()` | 없음 | 1 |
| `BoardServiceImpl.getList()` | 없음 | 1 |
| `BoardServiceImpl.getTotal()` | 없음 | 1 |

SQL 이 하나뿐인 메서드에는 트랜잭션이 붙어 있지 않습니다. 단일 SQL 은 데이터베이스가 자체적으로 원자성을 보장하므로 합리적인 선택입니다.

`insertSelectKey` 는 INSERT 와 `SELECT LAST_INSERT_ID()` 두 개의 SQL 을 실행하지만, `LAST_INSERT_ID()` 가 연결 단위로 값을 유지하므로 같은 커넥션에서 실행되면 정확한 값을 반환합니다. MyBatis 가 하나의 `<insert>` 문 안에서 두 SQL 을 같은 세션으로 실행하므로 문제가 없습니다.

---

## 5. 롤백 규칙

### 5.1 기본 규칙

`@Transactional` 의 기본 동작은 다음과 같습니다.

| 예외 종류 | 롤백 여부 |
| :--- | :--- |
| `RuntimeException` 과 그 하위 | 롤백합니다 |
| `Error` 와 그 하위 | 롤백합니다 |
| 검사 예외 (`Exception` 의 하위 중 `RuntimeException` 이 아닌 것) | **롤백하지 않고 커밋합니다** |

검사 예외를 롤백하지 않는 것이 직관과 어긋나므로 주의가 필요합니다. `IOException` 이나 `SQLException` 같은 검사 예외가 발생해도 기본 설정에서는 커밋됩니다.

검사 예외에도 롤백을 적용하려면 명시해야 합니다.

```java
@Transactional(rollbackFor = Exception.class)
```

이 프로젝트의 서비스 메서드들은 검사 예외를 선언하지 않으며, MyBatis 가 `SQLException` 을 스프링의 `DataAccessException`(런타임 예외)으로 변환하므로 기본 규칙으로 충분합니다.

### 5.2 예외를 잡으면 롤백되지 않습니다

```java
@Transactional
public void someMethod() {
    try {
        mapper.insert(dto);
    } catch (Exception e) {
        log.error("오류", e);   // 예외를 삼켰으므로 프록시가 알 수 없습니다
    }
}
```

프록시는 메서드에서 예외가 밖으로 나오는지를 보고 롤백을 결정합니다. 메서드 안에서 예외를 잡아 로그만 남기면 프록시는 정상 종료로 판단해 커밋합니다.

예외를 처리하면서도 롤백하려면 다시 던지거나 롤백을 직접 표시해야 합니다.

```java
TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
```

---

## 6. 사용하지 않지만 알아 둘 속성

### 6.1 readOnly

```java
@Transactional(readOnly = true)
public List<BoardDTO> getList(Criteria cri) { ... }
```

읽기 전용임을 선언하면 JDBC 드라이버와 데이터베이스가 최적화를 적용할 수 있습니다. MySQL 에서는 읽기 전용 트랜잭션에 대해 일부 내부 처리를 생략합니다. 또한 이 트랜잭션 안에서 수정 SQL 을 실행하면 오류가 발생하므로, 조회 메서드에서 실수로 데이터를 변경하는 것을 막습니다.

### 6.2 전파 속성 (propagation)

이미 트랜잭션이 진행 중인 상태에서 다른 `@Transactional` 메서드를 호출할 때의 동작을 지정합니다.

| 값 | 동작 |
| :--- | :--- |
| `REQUIRED` (기본) | 진행 중인 트랜잭션이 있으면 참여하고, 없으면 새로 시작합니다 |
| `REQUIRES_NEW` | 항상 새 트랜잭션을 시작합니다. 기존 트랜잭션은 잠시 보류됩니다 |
| `SUPPORTS` | 있으면 참여하고, 없으면 트랜잭션 없이 실행합니다 |
| `MANDATORY` | 반드시 진행 중인 트랜잭션이 있어야 하며, 없으면 예외를 던집니다 |
| `NEVER` | 진행 중인 트랜잭션이 있으면 예외를 던집니다 |

기록 로그를 남기는 처리처럼, 주 작업이 롤백되더라도 남겨야 하는 작업에 `REQUIRES_NEW` 를 사용합니다.

### 6.3 격리 수준 (isolation)

동시에 실행되는 트랜잭션이 서로의 변경을 얼마나 볼 수 있는지 지정합니다.

| 수준 | 방지하는 현상 |
| :--- | :--- |
| `READ_UNCOMMITTED` | 없음. 커밋되지 않은 변경까지 읽습니다 |
| `READ_COMMITTED` | 더티 리드(커밋되지 않은 데이터 읽기) |
| `REPEATABLE_READ` | 더티 리드, 반복 불가능한 읽기 |
| `SERIALIZABLE` | 위 전부와 팬텀 리드 |

지정하지 않으면 데이터베이스의 기본값을 따릅니다. MySQL InnoDB 의 기본값은 `REPEATABLE_READ` 입니다.

격리 수준을 높이면 정합성은 올라가지만 잠금 범위가 넓어져 동시 처리량이 떨어집니다. 대부분의 웹 애플리케이션은 기본값으로 충분합니다.

---

## 7. 관련 문서

- [[Spring-AOP]] — 프록시 생성 방식
- [[MyBatis]] — 트랜잭션과 SQL 세션의 통합
- [[HikariCP-and-DataSource]] — 트랜잭션이 사용하는 커넥션
- [[Spring-Framework-Core]] — 컨테이너 설정
