# MyBatis

이 문서는 MyBatis 3.5.19 와 MyBatis-Spring 3.0.4 의 동작 원리, 그리고 이 프로젝트의 매퍼 인터페이스와 XML 매핑 파일을 설명합니다.

---

## 1. MyBatis 가 해결하는 문제

### 1.1 JDBC 를 직접 쓸 때의 코드

MyBatis 없이 게시글 하나를 조회하는 코드는 다음과 같은 형태입니다.

```java
public BoardDTO read(int seq) {
    Connection conn = null;
    PreparedStatement pstmt = null;
    ResultSet rs = null;
    try {
        conn = dataSource.getConnection();
        pstmt = conn.prepareStatement("SELECT * FROM board WHERE seq = ?");
        pstmt.setInt(1, seq);
        rs = pstmt.executeQuery();
        if (rs.next()) {
            BoardDTO dto = new BoardDTO();
            dto.setSeq(rs.getInt("seq"));
            dto.setTitle(rs.getString("title"));
            dto.setContent(rs.getString("content"));
            // 컬럼마다 반복
            return dto;
        }
        return null;
    } catch (SQLException e) {
        throw new RuntimeException(e);
    } finally {
        if (rs != null) try { rs.close(); } catch (SQLException e) {}
        if (pstmt != null) try { pstmt.close(); } catch (SQLException e) {}
        if (conn != null) try { conn.close(); } catch (SQLException e) {}
    }
}
```

이 코드에서 실제 업무 로직은 SQL 한 줄뿐이고 나머지는 연결 획득, 자원 반납, 예외 처리, 컬럼 매핑이 차지합니다. 메서드를 하나 추가할 때마다 같은 뼈대를 반복해야 하고, `finally` 블록에서 자원 반납을 빠뜨리면 커넥션이 반환되지 않아 풀이 고갈됩니다.

### 1.2 MyBatis 를 쓸 때

같은 기능이 두 부분으로 나뉩니다.

인터페이스 선언 (`src/main/java/org/zerock/mapper/BoardMapper.java`):

```java
public BoardDTO read(int seq);
```

SQL 정의 (`src/main/resources/mapper/BoardMapper.xml`):

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
    SELECT * FROM board WHERE seq = #{seq}
</select>
```

연결 획득, 파라미터 바인딩, 결과 매핑, 자원 반납은 MyBatis 가 처리합니다. SQL 은 XML 에 그대로 남으므로 실행되는 쿼리를 눈으로 확인하고 튜닝할 수 있습니다.

### 1.3 ORM 과의 차이

JPA 나 Hibernate 같은 ORM(Object-Relational Mapping) 도구는 객체 조작을 SQL 로 변환해 줍니다. 개발자가 SQL 을 쓰지 않는 것이 목표입니다.

MyBatis 는 SQL 매퍼입니다. SQL 은 개발자가 직접 작성하고, MyBatis 는 그 SQL 의 실행과 결과 매핑만 담당합니다. 복잡한 조인이나 데이터베이스 고유 문법을 그대로 쓸 수 있고 실행되는 쿼리를 정확히 예측할 수 있는 것이 장점이며, 테이블 구조가 바뀌면 SQL 을 직접 고쳐야 하는 것이 비용입니다.

---

## 2. 매퍼 인터페이스와 프록시

### 2.1 구현 클래스가 없습니다

`BoardMapper` 는 인터페이스이고, 이를 구현하는 클래스는 저장소 어디에도 없습니다. 그런데 `BoardServiceImpl` 은 `BoardMapper` 를 주입받아 메서드를 호출합니다.

MyBatis-Spring 이 실행 시점에 동적 프록시를 만들어 빈으로 등록하기 때문입니다. 동적 프록시란 자바의 리플렉션 기능으로 실행 중에 생성되는 객체이며, 인터페이스의 메서드 호출을 가로채 지정된 처리로 넘깁니다.

메서드 호출이 SQL 로 이어지는 경로는 다음과 같습니다.

```
service.mapper.read(12) 호출
   ↓
프록시가 호출을 가로챔
   ↓
인터페이스 전체 이름 + 메서드 이름으로 SQL 문 id 를 조합
   org.zerock.mapper.BoardMapper.read
   ↓
그 id 와 일치하는 XML 의 <select id="read"> 를 찾음
   (XML 의 namespace 가 org.zerock.mapper.BoardMapper 이므로 일치)
   ↓
SQL 실행, 결과를 BoardDTO 로 매핑하여 반환
```

XML 의 `namespace` 가 인터페이스의 전체 이름과 정확히 일치해야 하는 이유가 여기에 있습니다.

```xml
<mapper namespace="org.zerock.mapper.BoardMapper">
```

패키지를 옮기거나 클래스 이름을 바꾸면 `namespace` 도 함께 고쳐야 합니다. 그러지 않으면 실행 시점에 해당 SQL 문을 찾지 못했다는 예외가 발생합니다.

### 2.2 매퍼 자동 스캔

`root-context.xml`:

```xml
<mybatis-spring:scan base-package="org.zerock.mapper" />
```

이 한 줄이 `org.zerock.mapper` 패키지의 모든 인터페이스에 대해 프록시를 만들고 스프링 빈으로 등록합니다. 등록된 빈의 이름은 인터페이스 이름의 첫 글자를 소문자로 바꾼 형태(`boardMapper`, `memberMapper`, `replyMapper`)입니다.

이 스캔이 동작하려면 XML 상단에 네임스페이스가 선언되어 있어야 합니다.

```xml
xmlns:mybatis-spring="http://mybatis.org/schema/mybatis-spring"
...
http://mybatis.org/schema/mybatis-spring
http://mybatis.org/schema/mybatis-spring.xsd
```

---

## 3. SqlSessionFactory 설정

`root-context.xml`:

```xml
<bean class="org.mybatis.spring.SqlSessionFactoryBean">
    <property name="dataSource" ref="dataSource" />
    <property name="mapperLocations" value="classpath:/mapper/*.xml" />
    <property name="configLocation" value="classpath:mybatis-config.xml" />
</bean>
```

| 속성 | 의미 |
| :--- | :--- |
| `dataSource` | SQL 을 실행할 때 사용할 데이터소스입니다. HikariCP 커넥션 풀을 가리킵니다 |
| `mapperLocations` | SQL 이 정의된 XML 파일의 위치입니다 |
| `configLocation` | MyBatis 자체 설정 파일의 위치입니다 |

`SqlSession` 은 MyBatis 가 SQL 을 실행하는 단위 객체이고, `SqlSessionFactory` 는 그것을 만드는 공장입니다. MyBatis 를 단독으로 쓸 때에는 개발자가 세션을 열고 닫고 커밋해야 하지만, MyBatis-Spring 을 쓰면 이 작업이 스프링 트랜잭션과 통합되어 자동으로 처리됩니다.

### 3.1 `classpath:` 접두사

`classpath:/mapper/*.xml` 은 클래스패스 루트 기준의 경로입니다. Maven 프로젝트에서 `src/main/resources` 아래의 파일들이 빌드 후 클래스패스 루트에 놓이므로, 이 패턴은 `src/main/resources/mapper/` 의 XML 파일들을 가리킵니다.

`*` 은 파일 이름의 와일드카드입니다. 새 매퍼 XML 을 추가할 때 설정을 고칠 필요가 없습니다.

### 3.2 mybatis-config.xml

`src/main/resources/mybatis-config.xml` 전문:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "https://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
	<typeAliases>
		<package name="org.zerock.dto" />
	</typeAliases>
</configuration>
```

`<typeAliases>` 에 패키지를 지정하면 그 패키지의 클래스를 짧은 이름으로 참조할 수 있습니다. `org.zerock.dto.BoardDTO` 대신 `BoardDTO` 만 써도 됩니다.

다만 이 프로젝트의 매퍼 XML 들은 별칭을 쓰지 않고 전체 이름을 그대로 적고 있습니다.

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
```

별칭을 활용하면 다음과 같이 짧아집니다.

```xml
<select id="read" resultType="BoardDTO">
```

전체 이름을 쓰는 방식은 길지만 어느 클래스인지 즉시 알 수 있다는 이점이 있습니다. 두 방식 중 하나를 정해 일관되게 쓰는 편이 좋습니다.

데이터소스와 트랜잭션 설정이 이 파일에 없는 것은 정상입니다. MyBatis 를 단독으로 쓸 때에는 `<environments>` 블록에 연결 정보를 적지만, 스프링과 통합할 때에는 `SqlSessionFactoryBean` 의 `dataSource` 속성이 그 역할을 대신합니다.

---

## 4. SQL 매핑 XML 작성

### 4.1 기본 구조

`src/main/resources/mapper/BoardMapper.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "https://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="org.zerock.mapper.BoardMapper">
  ...
</mapper>
```

SQL 종류에 따라 요소가 나뉩니다.

| 요소 | 용도 | 반환값 |
| :--- | :--- | :--- |
| `<select>` | 조회 | `resultType` 또는 `resultMap` 이 지정한 타입 |
| `<insert>` | 삽입 | 영향받은 행 수 (`int`) |
| `<update>` | 수정 | 영향받은 행 수 (`int`) |
| `<delete>` | 삭제 | 영향받은 행 수 (`int`) |

인터페이스 메서드의 반환 타입이 `void` 여도 무방하며, 그 경우 행 수를 버립니다.

### 4.2 `#{}` 와 `${}` 의 차이

이 구분은 보안과 직결되므로 반드시 이해해야 합니다.

**`#{}` 는 PreparedStatement 의 바인딩 파라미터가 됩니다.**

```xml
SELECT * FROM board WHERE seq = #{seq}
```

MyBatis 는 이를 다음과 같이 처리합니다.

```sql
SELECT * FROM board WHERE seq = ?
```

그리고 `?` 자리에 값을 바인딩합니다. 값은 SQL 문법으로 해석되지 않고 데이터로만 취급되므로, 값에 `' OR 1=1 --` 같은 문자열이 들어와도 그 문자열 자체를 찾는 조건이 될 뿐 SQL 구조가 바뀌지 않습니다.

**`${}` 는 문자열을 그대로 치환합니다.**

```xml
SELECT * FROM board ORDER BY ${column}
```

이 경우 `column` 값이 SQL 문에 직접 삽입되므로, 값에 SQL 조각을 넣으면 쿼리 구조를 바꿀 수 있습니다. SQL 인젝션이 성립합니다.

정렬 컬럼 이름이나 테이블 이름처럼 바인딩 파라미터로 표현할 수 없는 자리에서만 `${}` 를 쓰고, 그때에도 허용된 값 목록과 대조한 뒤 사용해야 합니다. 이 프로젝트의 모든 매퍼 XML 은 `#{}` 만 사용합니다.

### 4.3 파라미터 이름 규칙

**단일 파라미터**

```java
public BoardDTO read(int seq);
```

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
    SELECT * FROM board WHERE seq = #{seq}
</select>
```

파라미터가 하나이고 기본 타입이면 `#{}` 안의 이름은 무엇이든 상관없습니다. MyBatis 가 유일한 값을 그대로 전달합니다. 다만 가독성을 위해 파라미터 이름과 맞추는 것이 일반적입니다.

**객체 파라미터**

```java
public void insert(BoardDTO board);
```

```xml
<insert id="insert">
    INSERT INTO board (writer, title, content)
    VALUES (#{writer}, #{title}, #{content})
</insert>
```

객체가 전달되면 `#{}` 안의 이름을 해당 객체의 게터로 해석합니다. `#{writer}` 는 `board.getWriter()` 입니다.

**복수 파라미터와 `@Param`**

```java
public void updateReplyCnt(@Param("bno") int bno, @Param("amount") int amount);
```

```xml
<update id="updateReplyCnt">
    UPDATE board SET replyCnt = replyCnt + #{amount} WHERE seq = #{bno}
</update>
```

파라미터가 두 개 이상이면 MyBatis 가 어느 값이 어느 이름인지 알 수 없으므로 `@Param` 으로 이름을 지정해야 합니다. `@Param` 없이 두 개를 넘기면 `param1`, `param2` 같은 기본 이름으로만 접근할 수 있어 SQL 의 가독성이 떨어집니다.

`ReplyMapper` 에서는 `@Param` 으로 객체를 전달하고 그 안의 속성을 점으로 접근하는 형태도 사용합니다.

```java
public List<ReplyDTO> getListWithPaging(@Param("cri") Criteria cri, @Param("bno") int bno);
```

```xml
<select id="getListWithPaging" resultMap="replyMap">
    SELECT * FROM reply
    WHERE bno = #{bno}
    ORDER BY rno ASC
    LIMIT #{cri.skip}, #{cri.amount}
</select>
```

`#{cri.skip}` 은 `cri.getSkip()` 호출 결과입니다. `Criteria` 에 `skip` 이라는 필드는 없고 `getSkip()` 메서드만 있는데도 동작하는 이유는 MyBatis 가 필드가 아니라 게터를 기준으로 속성을 해석하기 때문입니다.

---

## 5. 결과 매핑

### 5.1 resultType

```xml
<select id="read" resultType="org.zerock.dto.BoardDTO">
    SELECT * FROM board WHERE seq = #{seq}
</select>
```

`resultType` 은 결과 컬럼 이름과 객체의 속성 이름이 같을 때 사용합니다. MyBatis 가 컬럼 이름과 일치하는 세터를 자동으로 호출합니다.

`board` 테이블의 컬럼(`seq`, `writer`, `title`, `content`, `hit`, `regdate`, `updatedate`, `replyCnt`, `delflag`)이 `BoardDTO` 의 필드 이름과 일치하므로 별도 매핑이 필요하지 않습니다.

컬럼 이름이 `board_title` 이고 필드가 `boardTitle` 처럼 다른 경우에는 SQL 에서 별칭을 주거나(`SELECT board_title AS boardTitle`) `resultMap` 을 정의해야 합니다.

### 5.2 resultMap

`src/main/resources/mapper/ReplyMapper.xml`:

```xml
<resultMap type="org.zerock.dto.ReplyDTO" id="replyMap">
    <id property="rno" column="rno"/>
    <result property="bno" column="bno"/>
    <result property="replyText" column="replyText"/>
    <result property="replyer" column="replyer"/>
    <result property="replydate" column="replydate"/>
    <result property="updatedate" column="updatedate"/>
</resultMap>

<select id="read" resultMap="replyMap">
    SELECT * FROM reply WHERE rno = #{rno}
</select>
```

`<resultMap>` 은 컬럼과 속성의 대응을 명시적으로 지정합니다.

- `<id>` 는 그 행을 식별하는 기본 키에 해당하는 매핑입니다.
- `<result>` 는 일반 속성의 매핑입니다.

`<id>` 를 지정하는 것은 단순한 표시가 아닙니다. MyBatis 는 `<id>` 로 지정된 컬럼 값을 기준으로 여러 행이 같은 객체에 속하는지 판별하고, 같은 객체를 캐시에서 재사용합니다. 조인 결과를 매핑할 때 이 판별이 필수입니다.

### 5.3 collection 을 이용한 일대다 매핑

`src/main/resources/mapper/MemberMapper.xml`:

```xml
<resultMap type="org.zerock.dto.MemberDTO" id="memberMap">
    <id property="id" column="id"/>
    <result property="password" column="password"/>
    <result property="name" column="name"/>
    <result property="email" column="email"/>
    <result property="role" column="role"/>
    <result property="phone" column="phone"/>
    <result property="regdate" column="regdate"/>
    <result property="enabled" column="enabled"/>
    <collection property="authList" resultMap="authMap"></collection>
</resultMap>

<resultMap type="org.zerock.dto.AuthDTO" id="authMap">
    <result property="id" column="id"/>
    <result property="role" column="role"/>
</resultMap>

<select id="read" resultMap="memberMap">
    SELECT
      mem.id, password, name, email, enabled, regdate, phone, auth.role
    FROM
      members mem LEFT OUTER JOIN member_roles auth on mem.id = auth.id
    WHERE mem.id = #{id}
</select>
```

회원 한 명이 권한을 두 개 가지고 있다면 조인 결과는 두 행이 됩니다.

| id | name | role |
| :--- | :--- | :--- |
| user01 | 홍길동 | ROLE_MEMBER |
| user01 | 홍길동 | ROLE_ADMIN |

`<collection>` 은 이 두 행을 `MemberDTO` 하나와 그 안의 `authList` 원소 두 개로 묶습니다. `<id property="id" column="id"/>` 가 두 행의 `id` 값이 같다는 것을 알려 주기 때문에 가능합니다.

`<id>` 를 빼면 MyBatis 가 각 행을 별개의 회원으로 간주하여 `MemberDTO` 두 개를 만들고, 각각에 권한 하나씩 담습니다. 로그인 처리에서는 첫 번째 객체만 사용하므로 권한이 하나 누락된 상태가 되며, 이 유형의 오류는 권한이 여러 개인 사용자에서만 나타나 원인을 찾기 어렵습니다.

---

## 6. selectKey 로 생성된 키 가져오기

```xml
<insert id="insertSelectKey">
    <selectKey keyProperty="seq" order="AFTER" resultType="int">
      SELECT LAST_INSERT_ID()
    </selectKey>
    INSERT INTO board (writer, title, content)
    VALUES (#{writer}, #{title}, #{content})
</insert>
```

`board.seq` 는 `AUTO_INCREMENT` 컬럼이므로 값이 데이터베이스에서 결정됩니다. INSERT 를 실행한 쪽에서는 어떤 번호가 부여되었는지 알 수 없습니다.

`<selectKey>` 는 그 값을 가져와 전달된 객체에 설정합니다.

| 속성 | 의미 |
| :--- | :--- |
| `keyProperty="seq"` | 조회한 값을 `board.setSeq(...)` 로 설정합니다 |
| `order="AFTER"` | INSERT 문을 먼저 실행한 뒤 이 SQL 을 실행합니다 |
| `resultType="int"` | 조회 결과의 타입입니다 |

`order="AFTER"` 가 필요한 이유는 `LAST_INSERT_ID()` 가 "직전에 삽입된 AUTO_INCREMENT 값"을 반환하는 MySQL 함수이기 때문입니다. INSERT 보다 먼저 실행하면 이전 값이나 0 을 반환합니다.

Oracle 처럼 시퀀스를 미리 조회하는 데이터베이스에서는 `order="BEFORE"` 를 사용합니다.

`LAST_INSERT_ID()` 는 연결(Connection) 단위로 값을 기억하므로, 다른 사용자가 동시에 INSERT 를 수행해도 자신의 연결에서 삽입한 값만 반환합니다.

이 값이 사용되는 곳은 컨트롤러입니다.

```java
service.register(board);
rttr.addFlashAttribute("result", board.getSeq());
```

`register()` 가 `void` 를 반환하는데도 `board.getSeq()` 로 새 글 번호를 얻을 수 있는 것은 `<selectKey>` 가 전달된 객체의 필드를 채웠기 때문입니다.

`BoardMapper` 에는 `insert` 와 `insertSelectKey` 가 모두 정의되어 있지만, 서비스는 `insertSelectKey` 만 호출합니다.

---

## 7. 동적 SQL

`src/main/resources/mapper/MemberMapper.xml`:

```xml
<update id="update">
    UPDATE members
    SET
      name = #{name},
      email = #{email},
      phone = #{phone}
      <if test="password != null and password != ''">
        , password = #{password}
      </if>
    WHERE id = #{id}
</update>
```

`<if>` 요소는 `test` 조건이 참일 때만 내부 SQL 조각을 포함합니다. 이 매핑은 비밀번호를 입력하지 않은 회원 정보 수정에서 `password` 컬럼을 UPDATE 대상에서 제외합니다.

`test` 속성의 표현식은 OGNL 이라는 표현 언어로 평가됩니다. 자바와 유사한 문법을 쓰며 `and`, `or`, `!=`, `==` 등을 사용할 수 있습니다.

쉼표 위치에 유의하시기 바랍니다. `<if>` 안의 SQL 조각이 `, password = #{password}` 로 쉼표부터 시작합니다. 조건이 거짓이면 `phone = #{phone}` 에서 SET 절이 끝나고, 참이면 쉼표가 이어져 문법이 성립합니다. 쉼표를 `phone` 뒤에 두면 조건이 거짓일 때 `SET ... phone = ? WHERE` 앞에 쉼표가 남아 문법 오류가 발생합니다.

### 7.1 다른 동적 SQL 요소

이 프로젝트에서는 `<if>` 만 사용하지만, 검색 기능을 추가한다면 다음 요소들이 필요합니다.

**`<where>`** — 내부에 포함된 조건이 하나라도 있으면 `WHERE` 를 붙이고, 맨 앞의 `AND` 나 `OR` 를 제거합니다.

```xml
<select id="search" resultType="BoardDTO">
    SELECT * FROM board
    <where>
        delflag = false
        <if test="title != null">
            AND title LIKE CONCAT('%', #{title}, '%')
        </if>
    </where>
    ORDER BY seq DESC
</select>
```

**`<choose>` / `<when>` / `<otherwise>`** — 자바의 `switch` 에 해당하며, 조건 중 하나만 선택합니다.

```xml
<choose>
    <when test="type == 'T'">title LIKE CONCAT('%', #{keyword}, '%')</when>
    <when test="type == 'C'">content LIKE CONCAT('%', #{keyword}, '%')</when>
    <otherwise>1 = 1</otherwise>
</choose>
```

**`<foreach>`** — 컬렉션을 순회하며 `IN` 절 등을 생성합니다.

```xml
<select id="readList" resultType="BoardDTO">
    SELECT * FROM board WHERE seq IN
    <foreach item="item" collection="list" open="(" separator="," close=")">
        #{item}
    </foreach>
</select>
```

**`<trim>`** — 접두사와 접미사를 조건부로 붙이거나 제거합니다. `<where>` 보다 세밀한 제어가 필요할 때 사용합니다.

---

## 8. CDATA 섹션

```xml
<select id="getList" resultType="org.zerock.dto.BoardDTO">
    <![CDATA[
    SELECT * FROM board WHERE seq > 0 AND delflag = false ORDER BY seq DESC
    ]]>
</select>
```

`<![CDATA[ ... ]]>` 로 감싼 구간은 XML 파서가 마크업으로 해석하지 않고 문자 그대로 취급합니다.

SQL 에 `<`, `>`, `&` 문자가 들어가면 XML 파서가 태그나 엔티티의 시작으로 오해하여 파싱 오류가 발생합니다. 특히 `<` 가 문제입니다. `WHERE seq < 100` 이라고 쓰면 파서가 `< 100` 을 여는 태그로 해석하려 합니다.

CDATA 를 쓰지 않으려면 문자를 이스케이프해야 합니다.

| 문자 | 이스케이프 |
| :--- | :--- |
| `<` | `&lt;` |
| `>` | `&gt;` |
| `&` | `&amp;` |

CDATA 안에서는 `<if>` 같은 MyBatis 동적 태그가 동작하지 않는다는 점에 유의해야 합니다. 문자 그대로 취급되기 때문입니다. 동적 SQL 과 부등호를 함께 써야 한다면 부등호 부분만 CDATA 로 감싸거나 이스케이프를 사용합니다.

---

## 9. 논리 삭제

`BoardMapper.xml`:

```xml
<delete id="delete">
    UPDATE board SET delflag = true WHERE seq = #{seq}
</delete>
```

요소는 `<delete>` 이지만 실제 SQL 은 `UPDATE` 입니다. MyBatis 는 요소 이름으로 SQL 종류를 강제하지 않으므로 이런 작성이 가능합니다. 다만 코드를 읽는 사람이 오해할 수 있으므로 주석이나 메서드 이름으로 의도를 밝히는 편이 낫습니다.

이 방식은 논리 삭제(soft delete)라고 부릅니다. 행을 실제로 지우지 않고 삭제 표시 컬럼만 변경합니다.

논리 삭제를 쓰면 조회 쿼리마다 `delflag = false` 조건을 빠짐없이 넣어야 합니다. 하나라도 빠뜨리면 삭제된 글이 화면에 나타납니다. 현재 매퍼의 상태는 다음과 같습니다.

| SQL 문 | `delflag = false` 조건 |
| :--- | :--- |
| `getList` | 있음 |
| `getListWithPaging` | 있음 |
| `getTotalCount` | 있음 |
| `read` | 없음 |

`read` 에 조건이 없으므로 삭제된 글이라도 글 번호를 직접 입력하면 상세 화면에서 조회됩니다. 목록에는 나타나지 않지만 URL 로는 접근할 수 있는 상태입니다.

한편 `reply` 테이블에도 `delflag` 컬럼이 있으나 `ReplyMapper.xml` 의 삭제는 물리 삭제입니다.

```xml
<delete id="delete">
    DELETE FROM reply WHERE rno = #{rno}
</delete>
```

게시글과 댓글이 서로 다른 삭제 정책을 쓰고 있습니다. 이 차이는 [[Troubleshooting]] 에도 기록해 두었습니다.

---

## 10. 페이징 쿼리

```xml
<select id="getListWithPaging" resultType="org.zerock.dto.BoardDTO">
    <![CDATA[
    SELECT *
    FROM board
    WHERE delflag = false
    ORDER BY seq DESC
    LIMIT #{skip}, #{amount}
    ]]>
</select>
```

`LIMIT 시작위치, 개수` 는 MySQL 의 페이징 문법입니다. `#{skip}` 은 `Criteria.getSkip()` 의 반환값으로, `(pageNum - 1) * amount` 입니다.

2페이지에 10개씩이면 `LIMIT 10, 10` 이 되어 11번째부터 10개를 가져옵니다.

이 문법은 MySQL 고유이므로 다른 데이터베이스로 옮기면 수정이 필요합니다. PostgreSQL 은 `LIMIT 10 OFFSET 10`, Oracle 12c 이상은 `OFFSET 10 ROWS FETCH NEXT 10 ROWS ONLY` 를 사용합니다.

`ORDER BY` 없이 `LIMIT` 만 쓰면 반환 순서가 보장되지 않아 페이지를 넘길 때 같은 글이 다시 나오거나 누락될 수 있습니다. `ORDER BY seq DESC` 가 반드시 필요합니다.

**대량 데이터에서의 성능**: `LIMIT` 의 시작 위치가 커질수록 데이터베이스는 건너뛸 행까지 모두 읽어야 하므로 뒤쪽 페이지가 느려집니다. 100만 건에서 마지막 페이지를 조회하면 거의 전체를 훑습니다. 데이터가 많아지면 마지막으로 본 `seq` 를 기준으로 조회하는 방식(`WHERE seq < 마지막값 ORDER BY seq DESC LIMIT 10`)이 대안이 됩니다.

페이징 계산의 자바 쪽 구현은 [[Paging-Implementation]] 에 있습니다.

---

## 11. 트랜잭션 통합

MyBatis 를 단독으로 쓰면 세션을 열고 커밋하고 닫는 코드를 직접 작성해야 합니다.

```java
try (SqlSession session = sqlSessionFactory.openSession()) {
    session.insert("...");
    session.commit();
}
```

MyBatis-Spring 을 쓰면 이 작업이 스프링 트랜잭션에 통합됩니다. `@Transactional` 메서드 안에서 매퍼를 호출하면 같은 트랜잭션의 커넥션을 공유하고, 메서드가 정상 종료되면 커밋, 예외가 발생하면 롤백됩니다.

`root-context.xml` 의 두 설정이 이를 연결합니다.

```xml
<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
    <property name="dataSource" ref="dataSource" />
</bean>
<tx:annotation-driven transaction-manager="transactionManager" />
```

`SqlSessionFactoryBean` 과 `DataSourceTransactionManager` 가 **같은 `dataSource` 빈을 참조한다**는 점이 중요합니다. 서로 다른 데이터소스를 가리키면 트랜잭션 관리자가 관리하는 커넥션과 MyBatis 가 SQL 을 실행하는 커넥션이 달라져 롤백이 적용되지 않습니다.

자세한 내용은 [[Transaction-Management]] 에 있습니다.

---

## 12. SQL 로그 확인

실행되는 SQL 을 보려면 `log4j2.xml` 에 매퍼 패키지의 로거를 추가합니다.

```xml
<Logger name="org.zerock.mapper" level="DEBUG" additivity="false">
    <AppenderRef ref="Console"/>
</Logger>
```

MyBatis 는 매퍼 인터페이스의 전체 이름을 로거 이름으로 사용하므로, `org.zerock.mapper` 를 DEBUG 로 설정하면 실행된 SQL, 바인딩된 파라미터, 조회된 행 수가 출력됩니다.

현재 `log4j2.xml` 은 `org.zerock` 을 INFO 레벨로 설정하고 있어 SQL 이 출력되지 않습니다. DEBUG 는 INFO 보다 낮은 레벨이므로 걸러지기 때문입니다. 자세한 내용은 [[Logging-Log4j2]] 에 있습니다.

---

## 13. 관련 문서

- [[HikariCP-and-DataSource]] — 매퍼가 사용하는 커넥션 풀
- [[Transaction-Management]] — 트랜잭션 경계
- [[Database-Schema]] — 테이블 구조
- [[Paging-Implementation]] — 페이징 계산
- [[Testing-JUnit-Spring-Test]] — 매퍼 테스트 작성
