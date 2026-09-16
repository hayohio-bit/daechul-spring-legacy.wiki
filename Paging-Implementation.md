# 페이징 구현

이 문서는 `Criteria` 와 `PageDTO` 의 계산 방식을 단계별로 따라가며 설명합니다.

---

## 1. 구성 요소

| 클래스 / 파일 | 역할 |
| :--- | :--- |
| `Criteria` | 현재 페이지 번호와 페이지 크기를 담고, 건너뛸 행 수를 계산합니다 |
| `PageDTO` | 화면에 표시할 페이지 번호의 범위와 이전·다음 버튼의 표시 여부를 계산합니다 |
| `BoardMapper.xml` | `LIMIT` 절로 해당 구간의 행만 조회합니다 |
| `list.jsp` | 계산된 값으로 페이지 번호 링크를 출력합니다 |

---

## 2. Criteria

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

### 2.1 기본 생성자가 값을 지정하는 이유

```java
public Criteria() {
    this(1, 10);
}
```

Spring MVC 는 `Criteria` 파라미터를 만날 때 기본 생성자로 객체를 만든 뒤 요청 파라미터와 이름이 같은 세터를 호출합니다.

`/board/list` 처럼 파라미터가 없는 요청에서는 세터가 호출되지 않습니다. 기본 생성자가 값을 지정하지 않으면 `int` 의 기본값인 0 이 남아 `getSkip()` 이 `(0 - 1) * 0 = 0` 을 반환하고 `amount` 도 0 이 되어 조회 결과가 비게 됩니다.

기본 생성자에서 1페이지, 10개로 설정하면 파라미터 없는 첫 접근이 정상 동작합니다.

### 2.2 getSkip 의 계산

```java
public int getSkip() {
    return (this.pageNum - 1) * this.amount;
}
```

`pageNum` 은 1부터 시작하는 사용자 기준 번호이고, SQL 의 `LIMIT` 은 0부터 시작하는 오프셋을 요구합니다. 1을 빼는 것이 그 변환입니다.

| pageNum | amount | skip | 조회 범위 |
| :---: | :---: | :---: | :--- |
| 1 | 10 | 0 | 1~10번째 |
| 2 | 10 | 10 | 11~20번째 |
| 3 | 10 | 20 | 21~30번째 |
| 5 | 20 | 80 | 81~100번째 |

`skip` 이라는 필드는 존재하지 않고 메서드만 있습니다. MyBatis 가 `#{skip}` 을 해석할 때 필드가 아니라 게터를 찾으므로 동작합니다.

```xml
LIMIT #{skip}, #{amount}
```

### 2.3 입력값 검증이 없습니다

`pageNum` 에 0 이나 음수를 보내면 `getSkip()` 이 음수를 반환합니다.

| 요청 | skip | 결과 |
| :--- | :---: | :--- |
| `?pageNum=0&amount=10` | -10 | MySQL 이 `LIMIT -10, 10` 에 대해 문법 오류를 발생시킵니다 |
| `?pageNum=-5&amount=10` | -60 | 같은 오류 |
| `?pageNum=1&amount=1000000` | 0 | 백만 건을 한 번에 조회합니다 |

세 번째 경우가 특히 문제입니다. 공격자가 `amount` 를 크게 지정하면 서버가 대량의 데이터를 메모리에 올리게 되어 응답이 지연되거나 메모리가 부족해집니다.

세터에서 값의 범위를 제한하면 이를 막을 수 있습니다.

```java
public void setPageNum(int pageNum) {
    this.pageNum = pageNum < 1 ? 1 : pageNum;
}

public void setAmount(int amount) {
    if (amount < 1) {
        this.amount = 10;
    } else if (amount > 100) {
        this.amount = 100;
    } else {
        this.amount = amount;
    }
}
```

Lombok 의 `@Setter` 를 클래스 전체에 붙이고 특정 필드의 세터만 직접 작성하면, 직접 작성한 쪽이 우선합니다. Lombok 은 같은 이름의 메서드가 이미 있으면 생성을 건너뜁니다.

---

## 3. PageDTO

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

    public PageDTO(Criteria cri, int total) {
        this.cri = cri;
        this.total = total;

        this.endPage = (int) (Math.ceil(cri.getPageNum() / 10.0)) * 10;
        this.startPage = this.endPage - 9;

        int realEnd = (int) (Math.ceil((total * 1.0) / cri.getAmount()));

        if (realEnd < this.endPage) {
            this.endPage = realEnd;
        }

        this.prev = this.startPage > 1;
        this.next = this.endPage < realEnd;
    }
}
```

계산은 네 단계로 진행됩니다. 한 화면에 페이지 번호를 최대 10개 표시한다는 전제가 코드에 박혀 있습니다.

### 3.1 1단계 — 화면에 표시할 마지막 페이지 번호

```java
this.endPage = (int) (Math.ceil(cri.getPageNum() / 10.0)) * 10;
```

현재 페이지가 속한 10개 묶음의 마지막 번호를 구합니다.

| pageNum | pageNum / 10.0 | Math.ceil | × 10 | endPage |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 0.1 | 1.0 | 10 | 10 |
| 7 | 0.7 | 1.0 | 10 | 10 |
| 10 | 1.0 | 1.0 | 10 | 10 |
| 11 | 1.1 | 2.0 | 20 | 20 |
| 15 | 1.5 | 2.0 | 20 | 20 |
| 25 | 2.5 | 3.0 | 30 | 30 |

`10.0` 이라는 실수 리터럴을 쓰는 것이 중요합니다. `10` 으로 쓰면 정수 나눗셈이 되어 `7 / 10 = 0` 이 되고, `Math.ceil(0) = 0` 이므로 `endPage` 가 0 이 됩니다.

`Math.ceil()` 은 올림 함수입니다. 인자와 반환값이 모두 `double` 이므로 `(int)` 로 형변환합니다.

### 3.2 2단계 — 화면에 표시할 첫 페이지 번호

```java
this.startPage = this.endPage - 9;
```

10개를 표시하므로 마지막에서 9를 뺍니다.

| endPage | startPage | 표시 범위 |
| :---: | :---: | :--- |
| 10 | 1 | 1 2 3 4 5 6 7 8 9 10 |
| 20 | 11 | 11 12 ... 20 |
| 30 | 21 | 21 22 ... 30 |

### 3.3 3단계 — 실제 마지막 페이지 번호

```java
int realEnd = (int) (Math.ceil((total * 1.0) / cri.getAmount()));

if (realEnd < this.endPage) {
    this.endPage = realEnd;
}
```

`realEnd` 는 전체 글 수를 페이지 크기로 나눈 값을 올림한 것, 즉 실제로 존재하는 마지막 페이지 번호입니다.

| total | amount | total / amount | Math.ceil | realEnd |
| :---: | :---: | :---: | :---: | :---: |
| 47 | 10 | 4.7 | 5.0 | 5 |
| 50 | 10 | 5.0 | 5.0 | 5 |
| 51 | 10 | 5.1 | 6.0 | 6 |
| 3 | 10 | 0.3 | 1.0 | 1 |
| 0 | 10 | 0.0 | 0.0 | **0** |

`total * 1.0` 은 정수를 실수로 바꾸기 위한 것입니다. `total / cri.getAmount()` 로 쓰면 정수 나눗셈이 되어 `47 / 10 = 4` 가 되고, 마지막 페이지의 7개 글이 조회되지 않습니다.

`if (realEnd < this.endPage)` 는 계산된 표시 범위가 실제 페이지 수를 넘을 때 잘라 내는 처리입니다. 글이 47개(5페이지)인데 1단계에서 `endPage` 를 10으로 계산했으므로, 존재하지 않는 6~10페이지 링크가 표시되는 것을 막습니다.

### 3.4 4단계 — 이전·다음 버튼

```java
this.prev = this.startPage > 1;
this.next = this.endPage < realEnd;
```

`prev` 는 표시 범위가 1보다 뒤에서 시작할 때, 즉 앞에 더 볼 페이지가 있을 때 참이 됩니다.

`next` 는 표시 범위의 끝이 실제 마지막보다 앞일 때 참이 됩니다. `endPage` 가 3단계에서 `realEnd` 로 잘렸다면 두 값이 같아지므로 `next` 는 거짓입니다.

---

## 4. 계산 예시

### 4.1 글 47개, 3페이지를 보는 중

```
pageNum = 3, amount = 10, total = 47
```

| 단계 | 계산 | 결과 |
| :--- | :--- | :--- |
| endPage | `ceil(3 / 10.0) * 10` = `ceil(0.3) * 10` = `1 * 10` | 10 |
| startPage | `10 - 9` | 1 |
| realEnd | `ceil(47 / 10.0)` = `ceil(4.7)` | 5 |
| endPage 보정 | `5 < 10` 이므로 endPage 를 5 로 | 5 |
| prev | `1 > 1` | false |
| next | `5 < 5` | false |

화면 출력: `1 2 [3] 4 5` (이전·다음 버튼 없음)

`getSkip()` = `(3 - 1) * 10` = 20 이므로 `LIMIT 20, 10` 이 실행되어 21~30번째 글을 가져옵니다.

### 4.2 글 253개, 15페이지를 보는 중

```
pageNum = 15, amount = 10, total = 253
```

| 단계 | 계산 | 결과 |
| :--- | :--- | :--- |
| endPage | `ceil(15 / 10.0) * 10` = `ceil(1.5) * 10` = `2 * 10` | 20 |
| startPage | `20 - 9` | 11 |
| realEnd | `ceil(253 / 10.0)` = `ceil(25.3)` | 26 |
| endPage 보정 | `26 < 20` 이 거짓이므로 유지 | 20 |
| prev | `11 > 1` | true |
| next | `20 < 26` | true |

화면 출력: `이전 11 12 13 14 [15] 16 17 18 19 20 다음`

### 4.3 글이 0개인 경우

```
pageNum = 1, amount = 10, total = 0
```

| 단계 | 계산 | 결과 |
| :--- | :--- | :--- |
| endPage | `ceil(1 / 10.0) * 10` | 10 |
| startPage | `10 - 9` | 1 |
| realEnd | `ceil(0 / 10.0)` = `ceil(0.0)` | **0** |
| endPage 보정 | `0 < 10` 이므로 endPage 를 0 으로 | 0 |
| prev | `1 > 1` | false |
| next | `0 < 0` | false |

`startPage = 1`, `endPage = 0` 이 됩니다. JSP 의 `<c:forEach begin="1" end="0">` 은 `begin` 이 `end` 보다 크므로 한 번도 반복하지 않습니다. 페이지 번호가 하나도 출력되지 않으며, 이는 글이 없는 상태에 맞는 동작입니다.

---

## 5. 컨트롤러

`src/main/java/org/zerock/controller/BoardController.java`:

```java
@GetMapping("/list")
public void list(Criteria cri, Model model) {
    log.info("list: " + cri);
    model.addAttribute("list", service.getList(cri));

    int total = service.getTotal(cri);
    log.info("total: " + total);
    model.addAttribute("pageMaker", new PageDTO(cri, total));
}
```

두 번의 조회가 이루어집니다.

1. `service.getList(cri)` — 현재 페이지의 글 목록
2. `service.getTotal(cri)` — 전체 글 수

전체 개수를 따로 조회하는 것은 페이징 구현의 일반적인 방식입니다. `LIMIT` 으로 가져온 목록만으로는 전체가 몇 개인지 알 수 없기 때문입니다.

`getTotal` 이 `Criteria` 를 인자로 받지만, 현재 SQL 은 이를 사용하지 않습니다.

```xml
<select id="getTotalCount" resultType="int">
    SELECT COUNT(*) FROM board WHERE seq > 0 AND delflag = false
</select>
```

검색 조건이 추가되면 목록 조회와 개수 조회에 같은 조건을 적용해야 하므로, 인자를 받아 두는 것은 확장을 고려한 구성입니다.

---

## 6. SQL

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

`LIMIT 시작위치, 개수` 는 MySQL 의 문법입니다. 다른 데이터베이스로 옮기면 수정이 필요합니다.

| 데이터베이스 | 문법 |
| :--- | :--- |
| MySQL / MariaDB | `LIMIT 20, 10` |
| PostgreSQL | `LIMIT 10 OFFSET 20` |
| Oracle 12c 이상 | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` |
| SQL Server 2012 이상 | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` |

`ORDER BY` 는 필수입니다. 정렬 없이 `LIMIT` 만 쓰면 데이터베이스가 반환 순서를 보장하지 않으므로, 페이지를 넘길 때 같은 글이 다시 나오거나 일부가 누락될 수 있습니다.

### 6.1 대량 데이터에서의 성능

`LIMIT` 의 시작 위치가 커질수록 데이터베이스는 건너뛸 행까지 모두 읽어야 합니다.

| 쿼리 | 읽는 행 수 |
| :--- | :--- |
| `LIMIT 0, 10` | 10 |
| `LIMIT 1000, 10` | 1010 |
| `LIMIT 100000, 10` | 100010 |

글이 100만 건인 상태에서 마지막 페이지를 조회하면 거의 전체를 훑습니다.

데이터가 많아지면 마지막으로 본 `seq` 를 기준으로 조회하는 방식이 대안이 됩니다.

```sql
SELECT * FROM board
WHERE delflag = false AND seq < #{lastSeq}
ORDER BY seq DESC
LIMIT 10
```

`seq` 가 기본 키이므로 인덱스로 시작 지점을 바로 찾을 수 있어 페이지가 뒤로 갈수록 느려지지 않습니다. 다만 특정 페이지 번호로 바로 이동하는 기능을 제공할 수 없으므로, "더 보기" 방식의 화면에 적합합니다.

---

## 7. JSP 출력

`src/main/webapp/WEB-INF/views/board/list.jsp`:

```jsp
<div class="pagination">
    <c:if test="${pageMaker.prev}">
        <a href="/board/list?pageNum=${pageMaker.startPage - 1}&amount=${pageMaker.cri.amount}"
            class="pagination-item">이전</a>
    </c:if>

    <c:forEach var="num" begin="${pageMaker.startPage}" end="${pageMaker.endPage}">
        <a href="/board/list?pageNum=${num}&amount=${pageMaker.cri.amount}"
            class="pagination-item ${pageMaker.cri.pageNum == num ? 'active' : ''}">${num}</a>
    </c:forEach>
</div>
```

`pageMaker` 는 컨트롤러가 `model.addAttribute("pageMaker", new PageDTO(cri, total))` 로 담은 이름입니다.

`${pageMaker.prev}` 는 `isPrev()` 를 호출합니다. `boolean` 필드의 게터는 `is` 로 시작하며, EL 이 두 형태를 모두 인식합니다.

`${pageMaker.startPage - 1}` 은 이전 묶음의 마지막 페이지 번호입니다. `startPage` 가 11이면 10으로 이동하며, 그 번호가 속한 묶음(1~10)이 표시됩니다.

`${pageMaker.cri.pageNum == num ? 'active' : ''}` 는 현재 페이지에 `active` 라는 CSS 클래스를 붙여 시각적으로 구분합니다.

목록 링크에 `pageNum` 과 `amount` 를 함께 붙이는 이유는, 페이지 크기를 바꾼 상태에서 페이지를 이동해도 그 설정이 유지되게 하기 위해서입니다.

---

## 8. 페이지 상태의 유지

게시글을 조회하거나 수정한 뒤 목록으로 돌아올 때, 원래 보던 페이지로 복귀해야 합니다. 이를 위해 페이지 정보가 링크와 리다이렉트에 계속 전달됩니다.

### 8.1 목록 → 상세

```jsp
<a href='/board/get?seq=<c:out value="${board.seq}"/>&pageNum=${pageMaker.cri.pageNum}&amount=${pageMaker.cri.amount}'>
```

### 8.2 상세 화면에서의 수신

```java
@GetMapping({ "/get", "/modify" })
public void get(@RequestParam("seq") int seq, @ModelAttribute("cri") Criteria cri, Model model) {
    model.addAttribute("board", service.get(seq));
}
```

`@ModelAttribute("cri")` 가 두 가지를 처리합니다. 요청 파라미터로 `Criteria` 를 채우고, 그 객체를 `cri` 라는 이름으로 모델에 넣습니다. JSP 에서 `${cri.pageNum}` 으로 접근할 수 있게 됩니다.

### 8.3 상세 → 목록 / 수정

`get.jsp`:

```jsp
<a href='/board/modify?seq=<c:out value="${board.seq}"/>&pageNum=${cri.pageNum}&amount=${cri.amount}'
   class="btn btn-primary">수정하기</a>
<a href='/board/list?pageNum=${cri.pageNum}&amount=${cri.amount}' class="btn btn-outline">목록으로</a>
```

### 8.4 수정 처리 후 리다이렉트

```java
@PostMapping("/modify")
public String modify(BoardDTO board, @ModelAttribute("cri") Criteria cri, RedirectAttributes rttr) {
    if (service.modify(board)) {
        rttr.addFlashAttribute("result", "success");
    }

    rttr.addAttribute("pageNum", cri.getPageNum());
    rttr.addAttribute("amount", cri.getAmount());

    return "redirect:/board/list";
}
```

`addAttribute` 로 담은 값은 리다이렉트 URL 의 쿼리 스트링에 붙습니다. 최종 이동 주소는 `/board/list?pageNum=3&amount=10` 형태가 됩니다.

`addFlashAttribute` 로 담은 `result` 는 URL 에 나타나지 않고 다음 요청에서 한 번만 모델로 복원됩니다. 성공 알림을 표시하는 데 사용하며, 새로 고침을 해도 알림이 반복되지 않습니다.

두 메서드의 차이는 [[Spring-Web-MVC]] 의 "RedirectAttributes" 절에 정리되어 있습니다.

---

## 9. 댓글 페이징

댓글도 같은 `Criteria` 를 사용하지만 페이지 크기가 코드에 고정되어 있습니다.

```java
@GetMapping(value = "/pages/{bno}/{page}", produces = { MediaType.APPLICATION_JSON_VALUE })
public ResponseEntity<List<ReplyDTO>> getList(@PathVariable("page") int page, @PathVariable("bno") int bno) {
    Criteria cri = new Criteria(page, 10);
    List<ReplyDTO> replies = service.getList(cri, bno);
    return new ResponseEntity<>(replies, HttpStatus.OK);
}
```

```xml
<select id="getListWithPaging" resultMap="replyMap">
    SELECT * FROM reply
    WHERE bno = #{bno}
    ORDER BY rno ASC
    LIMIT #{cri.skip}, #{cri.amount}
</select>
```

`#{cri.skip}` 은 `@Param("cri")` 로 전달된 객체의 `getSkip()` 을 호출합니다.

댓글은 오래된 것부터 정렬(`rno ASC`)됩니다. 게시글 목록이 최신순(`seq DESC`)인 것과 반대이며, 대화의 흐름을 따라 읽도록 하는 일반적인 방식입니다.

**댓글 페이징이 화면에서 완성되지 않았습니다**: `get.jsp` 의 자바스크립트는 `showList(1)` 로 1페이지만 조회하고, 페이지 번호를 출력하는 부분이 없습니다. 댓글이 11개 이상이면 11번째부터는 화면에 나타나지 않습니다.

전체 개수를 구하는 `ReplyMapper.getCountByBno` 메서드와 SQL 이 정의되어 있으나 호출되지 않습니다. 댓글 페이징을 완성하려면 이 메서드를 사용해 전체 개수를 응답에 포함하고, 클라이언트가 페이지 번호를 그려야 합니다.

---

## 10. 사용되지 않는 BoardListPaginDTO

`src/main/java/org/zerock/dto/BoardListPaginDTO.java`:

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class BoardListPaginDTO {

	private List<BoardDTO> dto;
	private int page;	// 페이지 번호
	private int size;
	private int total;
	private int start;
	private int end;

	private boolean prev;
	private boolean next;

	private List<Integer> pageNums;
}
```

목록과 페이징 정보를 하나로 묶는 클래스이지만, 컨트롤러와 서비스 어디에서도 사용되지 않습니다. 현재 구조는 목록(`list`)과 페이징 정보(`pageMaker`)를 모델에 따로 담습니다.

클래스 이름의 `Pagin` 은 `Paging` 의 오타로 보입니다.

REST API 로 목록을 제공한다면 이런 형태의 응답 객체가 유용합니다. 목록과 페이징 정보를 한 번의 응답으로 전달할 수 있기 때문입니다. 현재는 JSP 방식이므로 모델에 따로 담는 방식으로 충분합니다.

---

## 11. 개선 시 확인할 항목

1. **입력값 검증** — `pageNum` 과 `amount` 의 범위를 세터에서 제한합니다.
2. **표시 개수의 상수화** — `PageDTO` 에 박혀 있는 `10` 과 `9` 를 상수로 분리하면 의미가 드러나고 변경이 쉬워집니다.
3. **마지막 페이지 초과 처리** — 존재하는 페이지 수보다 큰 `pageNum` 을 요청하면 빈 목록이 반환됩니다. 마지막 페이지로 보정하거나 404 를 반환하는 방식을 검토할 수 있습니다.
4. **댓글 페이징 완성** — `getCountByBno` 를 사용해 전체 개수를 응답에 포함하고 클라이언트에 페이지 번호를 그립니다.

---

## 12. 관련 문서

- [[Spring-Web-MVC]] — 파라미터 바인딩과 리다이렉트
- [[MyBatis]] — `LIMIT` 절과 파라미터 전달
- [[JSP-and-JSTL]] — `c:forEach` 로 페이지 번호 출력
- [[REST-API-Reference]] — 댓글 목록 엔드포인트
