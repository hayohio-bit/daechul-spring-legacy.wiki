# Spring AOP

이 문서는 관점 지향 프로그래밍의 개념과, 이 프로젝트에서 AOP 가 사용되는 지점을 설명합니다.

---

## 1. AOP 가 다루는 문제

AOP(Aspect-Oriented Programming, 관점 지향 프로그래밍)는 여러 클래스에 흩어져 반복되는 공통 처리를 한 곳으로 모으는 기법입니다.

트랜잭션 처리를 직접 작성하면 다음과 같은 형태가 됩니다.

```java
public void register(BoardDTO board) {
    Connection con = dataSource.getConnection();
    con.setAutoCommit(false);
    try {
        mapper.insertSelectKey(board);
        con.commit();
    } catch (Exception e) {
        con.rollback();
        throw e;
    } finally {
        con.close();
    }
}
```

실제 업무 로직은 `mapper.insertSelectKey(board)` 한 줄이고 나머지는 트랜잭션 처리입니다. 그리고 이 뼈대는 트랜잭션이 필요한 모든 메서드에 똑같이 반복됩니다.

이렇게 여러 모듈에 걸쳐 반복되는 관심사를 횡단 관심사(cross-cutting concern)라고 부릅니다. 트랜잭션, 보안 검사, 로깅, 성능 측정이 대표적입니다.

AOP 는 이 처리를 별도로 정의하고, "어떤 메서드에 적용할지"를 규칙으로 지정합니다. 업무 로직에는 `@Transactional` 어노테이션 하나만 남습니다.

---

## 2. 용어

| 용어 | 의미 | 이 프로젝트의 예 |
| :--- | :--- | :--- |
| 애스펙트(Aspect) | 횡단 관심사를 담은 모듈 | 트랜잭션 처리, 메서드 보안 |
| 어드바이스(Advice) | 실제로 수행할 부가 처리 | 트랜잭션 시작·커밋·롤백 |
| 조인 포인트(Join point) | 어드바이스를 적용할 수 있는 지점 | 메서드 호출 |
| 포인트컷(Pointcut) | 조인 포인트를 선별하는 조건 | `@Transactional` 이 붙은 메서드 |
| 위빙(Weaving) | 어드바이스를 대상에 결합하는 과정 | 프록시 생성 |

어드바이스는 실행 시점에 따라 나뉩니다.

| 종류 | 실행 시점 |
| :--- | :--- |
| `@Before` | 대상 메서드 실행 전 |
| `@After` | 대상 메서드 실행 후 (성공·실패 무관) |
| `@AfterReturning` | 정상 반환 후 |
| `@AfterThrowing` | 예외 발생 시 |
| `@Around` | 실행 전후를 모두 감쌈 |

`@Around` 는 대상 메서드의 호출 자체를 제어할 수 있으므로 가장 강력합니다. 트랜잭션과 `@PreAuthorize` 는 모두 `@Around` 형태로 구현됩니다. `@PreAuthorize` 는 권한이 없으면 대상 메서드를 아예 호출하지 않아야 하므로, 전후를 감싸는 형태여야 합니다.

---

## 3. 설정

`root-context.xml`:

```xml
<aop:aspectj-autoproxy />
```

이 선언은 `@Aspect` 어노테이션이 붙은 클래스를 찾아 프록시를 생성하는 후처리기를 등록합니다.

XML 의 주석은 "AOP 프록시 (선택이지만 보통 켬)"이라고 적고 있습니다. 현재 저장소에 `@Aspect` 클래스는 존재하지 않으므로 이 선언이 직접 만들어 내는 프록시는 없습니다.

컴포넌트 스캔 대상에 `org.zerock.aop` 패키지가 포함되어 있는 것도 같은 맥락입니다.

```xml
<context:component-scan
    base-package="org.zerock.service,org.zerock.security,org.zerock.aop" />
```

해당 패키지는 저장소에 없습니다. 스캔 대상 패키지가 존재하지 않아도 오류는 발생하지 않으며, AOP 클래스를 추가할 자리를 미리 지정해 둔 설정으로 보입니다.

---

## 4. 의존성

```xml
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjweaver</artifactId>
    <version>${aspectj.version}</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.aspectj</groupId>
    <artifactId>aspectjrt</artifactId>
    <version>${aspectj.version}</version>
</dependency>
```

Spring AOP 와 AspectJ 는 별개의 도구입니다.

| 항목 | Spring AOP | AspectJ |
| :--- | :--- | :--- |
| 위빙 시점 | 실행 중 (프록시 생성) | 컴파일 시 또는 클래스 로딩 시 |
| 적용 대상 | 스프링 빈의 메서드 호출만 | 모든 객체, 필드 접근과 생성자까지 |
| 성능 | 프록시 호출 비용 | 바이트코드에 직접 삽입되어 비용 없음 |
| 설정 복잡도 | 낮음 | 높음(별도 컴파일러 또는 에이전트 필요) |

이 프로젝트는 Spring AOP 를 사용합니다. AspectJ 의존성이 필요한 이유는 포인트컷 표현식의 문법과 파서를 AspectJ 에서 빌려 쓰기 때문입니다.

```java
@Around("execution(* org.zerock.service.*.*(..))")
```

이 표현식의 문법이 AspectJ 의 것이며, Spring 이 이를 해석하는 데 AspectJ 라이브러리를 사용합니다. 위빙 자체는 Spring 이 프록시로 수행합니다.

---

## 5. AOP 가 실제로 동작하는 곳

`@Aspect` 클래스가 없더라도 이 프로젝트에는 AOP 가 이미 동작하고 있습니다.

### 5.1 트랜잭션

```xml
<tx:annotation-driven transaction-manager="transactionManager" />
```

`@Transactional` 이 붙은 빈에 프록시를 생성합니다. 자세한 내용은 [[Transaction-Management]] 에 있습니다.

### 5.2 메서드 보안

```xml
<security:global-method-security pre-post-annotations="enabled" />
```

`@PreAuthorize` 가 붙은 메서드에 프록시를 생성합니다. 프록시는 대상 메서드를 호출하기 전에 표현식을 평가하고, 결과가 거짓이면 `AccessDeniedException` 을 던져 메서드를 실행하지 않습니다. 자세한 내용은 [[Spring-Security]] 에 있습니다.

### 5.3 MyBatis 매퍼

매퍼 인터페이스의 구현체도 동적 프록시입니다. 다만 이는 Spring AOP 가 아니라 MyBatis 가 자바의 `java.lang.reflect.Proxy` 로 직접 만드는 것이며, 어드바이스를 적용하는 것이 아니라 구현 자체를 제공합니다. 자세한 내용은 [[MyBatis]] 에 있습니다.

---

## 6. 프록시 생성 방식

### 6.1 두 가지 방식

| 방식 | 조건 | 생성 방법 |
| :--- | :--- | :--- |
| JDK 동적 프록시 | 대상이 인터페이스를 구현함 | 같은 인터페이스를 구현하는 객체를 실행 중에 생성 |
| CGLIB | 인터페이스가 없음 | 대상 클래스를 상속하는 하위 클래스를 생성 |

이 프로젝트에서는 다음과 같이 적용됩니다.

| 대상 | 인터페이스 | 프록시 방식 |
| :--- | :--- | :--- |
| `BoardServiceImpl` | `BoardService` 구현 | JDK 동적 프록시 |
| `MemberServiceImpl` | `MemberService` 구현 | JDK 동적 프록시 |
| `ReplyServiceImpl` | `ReplyService` 구현 | JDK 동적 프록시 |
| `BoardController` | 없음 | CGLIB |
| `ReplyController` | 없음 | CGLIB |

컨트롤러에 `@PreAuthorize` 가 붙어 있으므로 CGLIB 프록시가 생성됩니다.

### 6.2 CGLIB 의 제약

CGLIB 은 상속으로 프록시를 만들므로 다음 제약이 있습니다.

- `final` 클래스는 상속할 수 없어 프록시를 만들 수 없습니다.
- `final` 메서드는 재정의할 수 없어 어드바이스가 적용되지 않습니다.
- `private` 메서드는 재정의 대상이 아니므로 어드바이스가 적용되지 않습니다.

`@Transactional` 이나 `@PreAuthorize` 를 `private` 메서드에 붙이면 아무 효과가 없습니다. 오류도 발생하지 않으므로 발견이 늦어집니다.

### 6.3 JDK 동적 프록시의 제약

인터페이스에 선언된 메서드만 프록시를 거칩니다. 구현체에만 있고 인터페이스에는 없는 메서드는 외부에서 호출할 수 없습니다. 프록시가 인터페이스 타입이기 때문입니다.

서비스에 메서드를 추가할 때 인터페이스에도 함께 선언해야 하는 이유가 여기에 있습니다.

---

## 7. 추가할 만한 애스펙트

`org.zerock.aop` 패키지가 스캔 대상으로 지정되어 있으므로, 애스펙트를 추가한다면 그 패키지에 두면 됩니다.

### 7.1 실행 시간 측정

```java
package org.zerock.aop;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.springframework.stereotype.Component;
import lombok.extern.log4j.Log4j2;

@Aspect
@Component
@Log4j2
public class LogAspect {

    @Around("execution(* org.zerock.service.*.*(..))")
    public Object logTime(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.currentTimeMillis();
        try {
            return pjp.proceed();
        } finally {
            long elapsed = System.currentTimeMillis() - start;
            log.info("{} 실행 시간: {}ms", pjp.getSignature().toShortString(), elapsed);
        }
    }
}
```

`pjp.proceed()` 가 대상 메서드를 실제로 호출합니다. 이 호출을 생략하면 대상 메서드가 실행되지 않습니다.

`finally` 블록에 측정 코드를 두었으므로 예외가 발생한 경우에도 시간이 기록됩니다.

### 7.2 포인트컷 표현식 문법

```
execution(* org.zerock.service.*.*(..))
    │      │        │          │  │  └─ 매개변수: 개수와 타입 무관
    │      │        │          │  └──── 메서드 이름: 전부
    │      │        │          └─────── 클래스 이름: 전부
    │      │        └────────────────── 패키지
    │      └─────────────────────────── 반환 타입: 전부
    └────────────────────────────────── 메서드 실행 지점
```

`..` 은 두 곳에서 의미가 다릅니다. 패키지 자리에서는 하위 패키지를 포함하고(`org.zerock..`), 매개변수 자리에서는 임의 개수의 매개변수를 의미합니다.

어노테이션을 기준으로 선별할 수도 있습니다.

```java
@Around("@annotation(org.springframework.transaction.annotation.Transactional)")
```

### 7.3 적용 순서

여러 애스펙트가 같은 메서드에 적용되면 순서가 문제가 됩니다. `@Order` 로 지정합니다.

```java
@Aspect
@Component
@Order(1)   // 숫자가 작을수록 바깥쪽
public class LogAspect { ... }
```

트랜잭션과 함께 쓸 때 주의가 필요합니다. 로깅 애스펙트가 트랜잭션보다 안쪽에 있으면 커밋 이후의 처리 시간이 측정에서 빠집니다.

---

## 8. AOP 사용 시 유의 사항

**프록시를 거치지 않는 호출**: 같은 클래스 안에서의 메서드 호출(`this.method()`)은 프록시를 거치지 않으므로 어드바이스가 적용되지 않습니다. 자세한 내용은 [[Transaction-Management]] 의 "자기 호출 문제" 절에 있습니다.

**디버깅의 어려움**: 스택 트레이스에 프록시 클래스가 끼어들어 호출 경로가 길어집니다. `BoardServiceImpl$$SpringCGLIB$$0` 같은 이름이 보이면 프록시입니다.

**포인트컷 범위**: 표현식을 넓게 잡으면 의도하지 않은 메서드에까지 적용됩니다. 로깅 애스펙트를 모든 빈에 적용하면 스프링 내부 빈의 호출까지 기록되어 로그가 사용하기 어려워집니다.

---

## 9. 관련 문서

- [[Transaction-Management]] — AOP 로 구현된 트랜잭션
- [[Spring-Security]] — AOP 로 구현된 메서드 보안
- [[Spring-Framework-Core]] — 빈과 프록시
- [[Logging-Log4j2]] — 로깅 애스펙트의 출력
