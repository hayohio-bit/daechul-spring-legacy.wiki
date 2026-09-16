# 데이터베이스 스키마

이 문서는 `src/main/resources/db/schema.sql` 에 정의된 테이블 다섯 개의 구조와 제약 조건을 설명합니다.

---

## 1. 전체 구조

```
members (회원)
   │ id (PK)
   │
   ├──< member_roles (권한)        ON DELETE CASCADE
   │      (id, role) 복합 PK
   │
   └──< board (게시글)             ON DELETE CASCADE
          │ seq (PK, AUTO_INCREMENT)
          │ writer → members.id
          │
          └──< reply (댓글)         ON DELETE CASCADE
                 rno (PK, AUTO_INCREMENT)
                 bno → board.seq

persistent_logins (자동 로그인 토큰)
   series (PK)
   (외래 키 없음)
```

`<` 기호는 일대다 관계를 나타냅니다. 회원 한 명이 게시글 여러 개를 쓸 수 있고, 게시글 하나에 댓글이 여러 개 달릴 수 있습니다.

---

## 2. members

```sql
CREATE TABLE members (
    id VARCHAR(50) PRIMARY KEY,
    password VARCHAR(200) NOT NULL,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(200) NOT NULL,
    role VARCHAR(20) DEFAULT 'MEMBER',
    phone VARCHAR(20),
    regdate TIMESTAMP DEFAULT NOW(),
    enabled BOOLEAN DEFAULT TRUE
);
```

| 컬럼 | 타입 | 제약 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | VARCHAR(50) | PK | 로그인 아이디 |
| `password` | VARCHAR(200) | NOT NULL | BCrypt 해시 |
| `name` | VARCHAR(100) | NOT NULL | 이름 |
| `email` | VARCHAR(200) | NOT NULL | 이메일 |
| `role` | VARCHAR(20) | 기본값 `MEMBER` | 권한 (사용되지 않음) |
| `phone` | VARCHAR(20) | | 전화번호 |
| `regdate` | TIMESTAMP | 기본값 `NOW()` | 가입 시각 |
| `enabled` | BOOLEAN | 기본값 `TRUE` | 계정 활성 여부 |

### 2.1 password 컬럼의 길이

BCrypt 해시의 길이는 항상 60자입니다.

```
$2a$10$N9qo8uLOickgx2ZMRZoMye.IjPeQEi2eGGEeP5BbCLxvCHOh8Jl6C
```

VARCHAR(200)은 충분한 여유를 둔 값입니다. 만약 평문 비밀번호의 길이에 맞춰 VARCHAR(20) 정도로 잡으면 해시가 잘려서 저장되고, 로그인 시 비교가 항상 실패하게 됩니다. 이 오류는 가입은 성공하는데 로그인만 되지 않는 형태로 나타나므로 원인을 찾기 어렵습니다.

### 2.2 role 컬럼이 사용되지 않습니다

`members.role` 컬럼이 정의되어 있고 `MemberDTO` 에도 `role` 필드가 있지만, 실제 권한 관리는 `member_roles` 테이블이 담당합니다.

`MemberServiceImpl.join()` 은 `members` 에 삽입할 때 `role` 을 지정하지 않으므로 기본값 `MEMBER` 가 들어가고, 별도로 `member_roles` 에 `ROLE_MEMBER` 를 삽입합니다.

```java
mapper.insert(member);

AuthDTO auth = new AuthDTO();
auth.setId(member.getId());
auth.setRole("ROLE_MEMBER");
mapper.insertAuth(auth);
```

두 곳에 권한 정보가 존재하지만 Spring Security 는 `member_roles` 만 읽습니다. `members.role` 은 사용되지 않는 컬럼입니다.

한 사용자가 권한을 여러 개 가질 수 있어야 하므로 별도 테이블이 필요하고, 그렇다면 `members.role` 은 제거하는 편이 데이터의 중복을 없앱니다.

### 2.3 enabled 컬럼도 사용되지 않습니다

`enabled` 는 계정 비활성화를 표현하는 컬럼이며, Spring Security 의 `UserDetails` 인터페이스에도 같은 이름의 속성이 있습니다.

그런데 `CustomUser` 생성자는 이 값을 전달하지 않습니다.

```java
public CustomUser(MemberDTO vo) {
    super(vo.getId(), vo.getPassword(), 권한목록);
    this.member = vo;
}
```

`User` 클래스의 3개 인자 생성자는 `enabled` 를 항상 `true` 로 설정합니다. 따라서 `members.enabled` 를 `false` 로 바꾸어도 로그인이 차단되지 않습니다.

계정 비활성화 기능을 사용하려면 더 많은 인자를 받는 생성자를 써야 합니다.

```java
super(vo.getId(), vo.getPassword(),
      vo.isEnabled(),    // enabled
      true,              // accountNonExpired
      true,              // credentialsNonExpired
      true,              // accountNonLocked
      권한목록);
```

---

## 3. member_roles

```sql
CREATE TABLE member_roles (
    id VARCHAR(50) NOT NULL,
    role VARCHAR(50) NOT NULL,
    PRIMARY KEY (id, role),
    FOREIGN KEY (id) REFERENCES members(id) ON DELETE CASCADE
);
```

`(id, role)` 이 복합 기본 키입니다. 한 회원이 같은 권한을 두 번 가질 수 없다는 제약이며, 서로 다른 권한은 여러 개 가질 수 있습니다.

| id | role |
| :--- | :--- |
| user01 | ROLE_MEMBER |
| user01 | ROLE_ADMIN |
| user02 | ROLE_MEMBER |

`ON DELETE CASCADE` 는 참조하는 `members` 행이 삭제될 때 이 테이블의 관련 행도 함께 삭제하라는 지시입니다. 이 설정이 없으면 회원을 삭제할 때 외래 키 제약 위반이 발생합니다.

### 3.1 ROLE_ 접두사

Spring Security 는 권한 문자열에 `ROLE_` 접두사가 붙어 있을 것을 기대합니다. `hasRole('MEMBER')` 표현식은 내부적으로 `ROLE_MEMBER` 를 찾습니다.

접두사 없이 `MEMBER` 만 저장하면 `hasRole('MEMBER')` 가 항상 거짓이 됩니다. 이 프로젝트는 `MemberServiceImpl.join()` 에서 `ROLE_MEMBER` 로 저장하므로 규약에 맞습니다.

`hasAuthority('ROLE_MEMBER')` 를 쓰면 접두사 처리 없이 문자열을 그대로 비교합니다.

---

## 4. board

```sql
CREATE TABLE board (
    seq INT AUTO_INCREMENT PRIMARY KEY,
    writer VARCHAR(50) NOT NULL,
    title VARCHAR(500) NOT NULL,
    content TEXT NOT NULL,
    hit INT DEFAULT 0,
    regdate TIMESTAMP DEFAULT NOW(),
    updatedate TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP,
    replyCnt INT DEFAULT 0,
    delflag BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (writer) REFERENCES members(id) ON DELETE CASCADE
);
```

| 컬럼 | 타입 | 설명 |
| :--- | :--- | :--- |
| `seq` | INT AUTO_INCREMENT | 게시글 번호 |
| `writer` | VARCHAR(50) | 작성자 아이디 (`members.id` 참조) |
| `title` | VARCHAR(500) | 제목 |
| `content` | TEXT | 본문 |
| `hit` | INT | 조회수 |
| `regdate` | TIMESTAMP | 작성 시각 |
| `updatedate` | TIMESTAMP | 수정 시각 (자동 갱신) |
| `replyCnt` | INT | 댓글 수 |
| `delflag` | BOOLEAN | 삭제 표시 |

### 4.1 AUTO_INCREMENT

INSERT 시 값을 지정하지 않으면 데이터베이스가 자동으로 다음 번호를 부여합니다. 삽입한 쪽에서는 어떤 번호가 부여되었는지 알 수 없으므로, `<selectKey>` 로 `LAST_INSERT_ID()` 를 조회합니다. 자세한 내용은 [[MyBatis]] 의 "selectKey" 절에 있습니다.

### 4.2 ON UPDATE CURRENT_TIMESTAMP

```sql
updatedate TIMESTAMP DEFAULT NOW() ON UPDATE CURRENT_TIMESTAMP
```

이 컬럼은 행이 수정될 때마다 데이터베이스가 자동으로 현재 시각으로 갱신합니다. MySQL 고유의 기능입니다.

그런데 `BoardMapper.xml` 의 수정 SQL 은 이 컬럼을 명시적으로도 설정합니다.

```xml
<update id="update">
    UPDATE board
    SET title = #{title},
        content = #{content},
        updatedate = NOW()
    WHERE seq = #{seq}
</update>
```

자동 갱신과 명시적 설정이 중복됩니다. 둘 중 하나만 있어도 결과는 같습니다.

다만 조회수 증가 SQL 을 함께 보면 중복이 유효하게 작동하지 않는 경우가 드러납니다.

```xml
<update id="updateHit">
    UPDATE board SET hit = hit + 1 WHERE seq = #{seq}
</update>
```

조회수만 올리는 이 SQL 도 `UPDATE` 이므로 `ON UPDATE CURRENT_TIMESTAMP` 가 작동해 `updatedate` 가 갱신됩니다. 결과적으로 글을 수정하지 않아도 누군가 조회할 때마다 수정 시각이 바뀝니다.

`updatedate` 를 "마지막으로 내용이 수정된 시각"으로 쓰려면 `ON UPDATE CURRENT_TIMESTAMP` 를 제거하고 수정 SQL 에서만 설정해야 합니다. 현재 화면에는 `updatedate` 가 표시되지 않으므로 사용자에게 드러나지는 않습니다.

### 4.3 replyCnt 의 비정규화

댓글 수는 `SELECT COUNT(*) FROM reply WHERE bno = ?` 로 계산할 수 있는 값입니다. 그런데 `board` 테이블에 컬럼으로 따로 저장하고 있습니다.

이를 비정규화(denormalization)라고 합니다. 목록 화면에서 게시글 10개의 댓글 수를 표시할 때, 컬럼이 없으면 게시글마다 COUNT 쿼리를 실행하거나 조인이 필요합니다. 컬럼이 있으면 목록 조회 한 번으로 끝납니다.

비용은 정합성 유지입니다. 댓글이 추가되거나 삭제될 때마다 `replyCnt` 를 함께 갱신해야 하며, 하나라도 빠뜨리면 실제 댓글 수와 어긋납니다.

`ReplyServiceImpl` 이 이를 트랜잭션으로 처리합니다.

```java
@Transactional
public int register(ReplyDTO vo) {
    boardMapper.updateReplyCnt(vo.getBno(), 1);
    return mapper.insert(vo);
}

@Transactional
public int remove(int rno) {
    ReplyDTO vo = mapper.read(rno);
    boardMapper.updateReplyCnt(vo.getBno(), -1);
    return mapper.delete(rno);
}
```

**정합성이 깨지는 경로**: `board` 테이블의 행이 삭제되면 `ON DELETE CASCADE` 에 의해 관련 댓글도 삭제됩니다. 다만 이 프로젝트의 게시글 삭제는 논리 삭제(`UPDATE board SET delflag = true`)이므로 실제로는 행이 남습니다.

또한 `BoardMapperTests.testUpdateReplyCnt()` 처럼 댓글 없이 `replyCnt` 만 증가시키는 코드를 실행하면 실제 댓글 수와 어긋납니다.

### 4.4 content 의 TEXT 타입

| 타입 | 최대 길이 |
| :--- | :--- |
| VARCHAR(n) | n 문자 (행 크기 제한의 영향을 받음) |
| TEXT | 65,535 바이트 |
| MEDIUMTEXT | 약 16 MB |
| LONGTEXT | 약 4 GB |

TEXT 는 UTF-8 기준으로 한글 약 21,000자를 담을 수 있습니다. 일반적인 게시글에는 충분합니다.

### 4.5 논리 삭제

`delflag` 컬럼은 행을 실제로 지우지 않고 삭제 표시만 남기는 방식에 사용됩니다.

```xml
<delete id="delete">
    UPDATE board SET delflag = true WHERE seq = #{seq}
</delete>
```

논리 삭제를 쓰면 모든 조회 쿼리에 `delflag = false` 조건이 필요합니다. 현재 상태는 다음과 같습니다.

| SQL 문 | `delflag = false` 조건 |
| :--- | :--- |
| `getList` | 있음 |
| `getListWithPaging` | 있음 |
| `getTotalCount` | 있음 |
| `read` | **없음** |

`read` 에 조건이 없으므로 삭제된 글도 `/board/get?seq=번호` 로 조회됩니다. 자세한 내용은 [[Troubleshooting]] 에 있습니다.

---

## 5. reply

```sql
CREATE TABLE reply (
    rno INT AUTO_INCREMENT PRIMARY KEY,
    bno INT NOT NULL,
    replyText VARCHAR(500) NOT NULL,
    replyer VARCHAR(50) NOT NULL,
    replydate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updatedate TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    delflag BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (bno) REFERENCES board(seq) ON DELETE CASCADE
);
```

| 컬럼 | 설명 |
| :--- | :--- |
| `rno` | 댓글 번호 |
| `bno` | 게시글 번호 (`board.seq` 참조) |
| `replyText` | 댓글 내용 |
| `replyer` | 작성자 아이디 |
| `replydate` | 작성 시각 |
| `updatedate` | 수정 시각 |
| `delflag` | 삭제 표시 (사용되지 않음) |

### 5.1 replyer 에 외래 키가 없습니다

`board.writer` 는 `members.id` 를 참조하는 외래 키가 있지만, `reply.replyer` 에는 없습니다.

이 차이 때문에 `reply.replyer` 에는 존재하지 않는 회원 아이디를 넣을 수 있습니다. 회원이 삭제되어도 그 회원의 댓글은 남아 작성자 아이디가 실재하지 않는 값이 됩니다.

의도적인 설계일 수도 있고 누락일 수도 있으나, `board` 와 `reply` 가 서로 다른 규칙을 적용하고 있다는 점은 확인할 수 있습니다.

### 5.2 delflag 가 사용되지 않습니다

컬럼은 있지만 댓글 삭제는 물리 삭제입니다.

```xml
<delete id="delete">
    DELETE FROM reply WHERE rno = #{rno}
</delete>
```

게시글은 논리 삭제, 댓글은 물리 삭제로 정책이 다릅니다. 두 정책 중 하나로 통일하거나, 다르게 유지하는 이유를 문서화하는 편이 좋습니다.

---

## 6. persistent_logins

```sql
CREATE TABLE persistent_logins (
    username VARCHAR(64) NOT NULL,
    series VARCHAR(64) PRIMARY KEY,
    token VARCHAR(64) NOT NULL,
    last_used TIMESTAMP NOT NULL
);
```

Spring Security 의 자동 로그인(remember-me) 토큰을 저장합니다.

**테이블 이름과 컬럼 이름을 바꿀 수 없습니다.** Spring Security 의 `JdbcTokenRepositoryImpl` 클래스가 다음과 같은 SQL 을 내부에 고정 문자열로 가지고 있기 때문입니다.

```sql
select username, series, token, last_used from persistent_logins where series = ?
insert into persistent_logins (username, series, token, last_used) values(?,?,?,?)
```

이름을 바꾸면 자동 로그인이 동작하지 않습니다.

| 컬럼 | 역할 |
| :--- | :--- |
| `username` | 로그인 아이디 |
| `series` | 한 기기의 자동 로그인을 식별하는 고정 값 |
| `token` | 사용할 때마다 갱신되는 값 |
| `last_used` | 마지막 사용 시각 |

`series` 와 `token` 을 분리하는 것은 쿠키 탈취를 탐지하기 위해서입니다. 쿠키가 사용될 때마다 `token` 이 새로 발급되므로, 탈취된 쿠키가 먼저 사용되면 원래 사용자의 쿠키에 담긴 `token` 이 더 이상 일치하지 않게 됩니다. 그 시점에 서버는 해당 `series` 의 토큰을 모두 삭제해 양쪽 모두 로그아웃시킵니다.

`security-context.xml` 의 설정은 다음과 같습니다.

```xml
<security:remember-me data-source-ref="dataSource" token-validity-seconds="604800" />
```

`604800` 초는 7일입니다. `last_used` 로부터 이 시간이 지난 토큰은 무효로 처리됩니다.

만료된 토큰 행은 자동으로 삭제되지 않으므로 시간이 지나면 누적됩니다. 주기적으로 정리하는 작업이 필요합니다.

---

## 7. 스키마 자동 실행

`root-context.xml`:

```xml
<jdbc:initialize-database data-source="dataSource" ignore-failures="ALL">
    <jdbc:script location="classpath:db/schema.sql" />
</jdbc:initialize-database>
```

애플리케이션이 시작될 때마다 `schema.sql` 을 실행합니다.

`schema.sql` 에는 `CREATE TABLE` 문만 있고 `IF NOT EXISTS` 가 없으므로, 테이블이 이미 존재하면 오류가 발생합니다. `ignore-failures="ALL"` 이 그 오류를 무시하기 때문에 애플리케이션은 정상적으로 시작됩니다.

배포 환경에서 테이블을 미리 만들지 않아도 첫 실행에서 생성되게 하려는 구성입니다.

**이 방식의 문제점**: 모든 오류를 무시하므로, SQL 에 문법 오류가 있거나 권한이 부족해 테이블이 만들어지지 않아도 시작 시점에는 아무 표시가 없습니다. 문제는 첫 쿼리 실행에서 "테이블이 존재하지 않음" 오류로 드러납니다.

`CREATE TABLE IF NOT EXISTS` 를 사용하면 정상적인 재실행에서는 오류가 나지 않으므로, `ignore-failures` 를 끄고도 운영할 수 있습니다.

```sql
CREATE TABLE IF NOT EXISTS members ( ... );
```

운영 환경에서는 스키마 변경을 Flyway 나 Liquibase 같은 마이그레이션 도구로 관리하는 편이 안전합니다. 변경 이력이 남고, 적용 여부를 추적할 수 있으며, 롤백 절차를 정의할 수 있습니다.

---

## 8. test-data.sql

`src/main/resources/db/test-data.sql`:

```sql
INSERT INTO board (title, content, writer)
VALUES ('Spring Migration 테스트1', '테스트 내용', 'testuser');
```

테스트용 데이터가 한 줄 있습니다. 다만 `root-context.xml` 의 `<jdbc:initialize-database>` 는 `schema.sql` 만 실행하므로 이 파일은 자동으로 적용되지 않습니다.

또한 `board.writer` 에 `members.id` 를 참조하는 외래 키가 있으므로, `testuser` 라는 회원이 먼저 존재해야 이 INSERT 가 성공합니다. 현재 파일에는 회원을 삽입하는 문장이 없습니다.

---

## 9. 인덱스에 관한 검토

현재 스키마에는 기본 키와 외래 키에 대한 인덱스만 존재합니다. MySQL 은 기본 키에 클러스터형 인덱스를 자동으로 만들고, 외래 키 컬럼에도 인덱스를 생성합니다.

데이터가 늘어나면 다음 쿼리들이 느려질 수 있습니다.

**게시글 목록 조회**

```sql
SELECT * FROM board WHERE delflag = false ORDER BY seq DESC LIMIT ?, ?
```

`seq` 가 기본 키이므로 정렬은 인덱스를 사용합니다. 다만 `delflag = false` 조건은 인덱스가 없으므로 정렬된 순서대로 읽으면서 조건에 맞지 않는 행을 걸러냅니다. 삭제된 글의 비율이 높아지면 읽어야 할 행이 늘어납니다.

**댓글 목록 조회**

```sql
SELECT * FROM reply WHERE bno = ? ORDER BY rno ASC LIMIT ?, ?
```

`bno` 는 외래 키이므로 인덱스가 있습니다.

검색 기능을 추가한다면 `title` 컬럼에 대한 인덱스를 검토해야 합니다. 다만 `LIKE '%검색어%'` 형태는 앞부분이 와일드카드이므로 일반 인덱스를 사용할 수 없습니다. 전문 검색 인덱스(FULLTEXT)가 필요합니다.

---

## 10. 관련 문서

- [[MyBatis]] — 각 테이블에 대한 SQL
- [[Spring-Security]] — `members`, `member_roles`, `persistent_logins` 의 사용
- [[Transaction-Management]] — `replyCnt` 정합성 유지
- [[HikariCP-and-DataSource]] — 데이터베이스 연결 설정
- [[Troubleshooting]] — 스키마 관련 확인 사항
