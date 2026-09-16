# Maven 빌드

이 문서는 Apache Maven 의 기본 개념과 이 프로젝트의 `pom.xml` 구성을 설명합니다.

---

## 1. Maven 이 하는 일

Maven 은 자바 프로젝트의 빌드 도구입니다. 다음 작업을 자동화합니다.

1. **의존성 관리** — 필요한 라이브러리 목록을 선언하면 원격 저장소에서 내려받고, 그 라이브러리가 다시 필요로 하는 라이브러리까지 함께 가져옵니다.
2. **빌드 수행** — 정해진 순서로 컴파일, 테스트, 패키징을 진행합니다.
3. **표준 디렉터리 구조 적용** — 소스와 리소스의 위치를 관례로 정해 설정을 줄입니다.

### 1.1 표준 디렉터리 구조

```
프로젝트 루트/
├── pom.xml                     빌드 설정
├── src/
│   ├── main/
│   │   ├── java/               제품 소스 코드
│   │   ├── resources/          클래스패스에 포함될 리소스
│   │   └── webapp/             웹 애플리케이션 자원 (WAR 프로젝트)
│   └── test/
│       └── java/               테스트 소스 코드
└── target/                     빌드 산출물 (버전 관리 대상 아님)
```

`src/main/resources` 의 파일들은 빌드 후 클래스패스 루트에 놓입니다. 그래서 `mybatis-config.xml` 을 `classpath:mybatis-config.xml` 로 참조할 수 있습니다.

---

## 2. 프로젝트 좌표

```xml
<groupId>dc-sf-spring</groupId>
<artifactId>dc-sf-spring</artifactId>
<version>0.0.1-SNAPSHOT</version>
<packaging>war</packaging>
```

groupId, artifactId, version 세 값의 조합을 좌표(coordinates)라고 하며, 저장소에서 아티팩트를 식별하는 주소입니다.

관례상 `groupId` 에는 역순 도메인(`org.zerock`, `com.example`)을 사용하지만 이 프로젝트는 `dc-sf-spring` 을 그대로 씁니다. 외부 저장소에 배포하지 않는 프로젝트에서는 문제가 되지 않습니다.

`SNAPSHOT` 접미사는 개발 중인 버전을 뜻합니다. Maven 은 스냅샷 의존성을 매번 최신 상태로 갱신할 수 있는 것으로 간주합니다.

### 2.1 packaging 이 war 인 이유

| 값 | 산출물 | 실행 방식 |
| :--- | :--- | :--- |
| `jar` | `.jar` | 자체 실행하거나 라이브러리로 사용 |
| `war` | `.war` | 서블릿 컨테이너(톰캣)에 배포 |

이 프로젝트는 Spring Boot 를 쓰지 않으므로 내장 톰캣이 없습니다. 외부 톰캣에 배포할 WAR 를 만들어야 하므로 `war` 를 지정합니다.

`<packaging>war</packaging>` 를 선언하면 Maven 이 `maven-war-plugin` 을 기본 패키징 플러그인으로 사용하고, `src/main/webapp` 의 내용을 WAR 에 포함합니다.

### 2.2 WAR 파일의 내부 구조

```
dc-sf-spring.war
├── META-INF/
│   └── context.xml             톰캣 전용 설정
├── WEB-INF/
│   ├── web.xml                 배포 서술자
│   ├── classes/                컴파일된 클래스 + src/main/resources 내용
│   │   ├── org/zerock/...
│   │   ├── mapper/*.xml
│   │   ├── mybatis-config.xml
│   │   ├── log4j2.xml
│   │   └── db/schema.sql
│   ├── lib/                    의존 JAR (provided 스코프 제외)
│   ├── spring/*.xml            스프링 설정
│   └── views/**/*.jsp          JSP 뷰
└── resources/                  CSS, JS, 이미지
```

`WEB-INF` 아래의 파일은 브라우저가 URL 로 직접 요청할 수 없습니다. JSP 와 설정 파일이 그곳에 놓이는 이유입니다.

---

## 3. 의존성 관리

### 3.1 버전 속성

```xml
<properties>
    <spring.version>6.2.14</spring.version>
</properties>

<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>${spring.version}</version>
</dependency>
```

같은 프레임워크의 모듈은 버전을 맞춰야 하므로, 값을 한 곳에 모아 두고 참조하는 방식이 안전합니다. Spring 모듈 아홉 개가 모두 `${spring.version}` 을 참조하므로 버전을 올릴 때 한 줄만 고치면 됩니다.

### 3.2 스코프

| 스코프 | 컴파일 시 | 테스트 시 | 패키징 포함 | 이 프로젝트의 사용 예 |
| :--- | :---: | :---: | :---: | :--- |
| `compile` (기본) | 포함 | 포함 | 포함 | Spring, MyBatis, Jackson |
| `provided` | 포함 | 포함 | **제외** | `jakarta.servlet-api`, `lombok` |
| `runtime` | 제외 | 포함 | 포함 | `aspectjweaver` |
| `test` | 제외 | 포함 | 제외 | `junit-jupiter-api`, `spring-test` |

**`provided` 를 반드시 써야 하는 경우**: 서블릿 API 는 톰캣이 자체적으로 제공합니다. WAR 의 `WEB-INF/lib` 에 같은 API 를 넣으면 클래스 로더가 어느 쪽을 로드할지에 따라 동작이 달라지고, 대개 `ClassCastException` 이나 `LinkageError` 로 이어집니다.

**Lombok 이 `provided` 인 이유**: Lombok 은 컴파일 시점에 코드를 생성하고 나면 실행 시점에 필요하지 않습니다. WAR 에 넣어도 동작은 하지만 불필요합니다.

**`aspectjweaver` 가 `runtime` 인 이유**: 애플리케이션 코드가 AspectJ 클래스를 직접 import 하지 않으므로 컴파일에는 필요 없고, 실행 중 포인트컷 표현식 해석에만 필요합니다.

### 3.3 추이적 의존성과 exclusion

Maven 은 선언한 의존성이 필요로 하는 라이브러리까지 자동으로 가져옵니다. 이를 추이적 의존성(transitive dependency)이라고 합니다. 편리하지만 원하지 않는 라이브러리가 딸려 오는 경우가 있습니다.

```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-taglibs</artifactId>
    <version>${spring-security.version}</version>
    <exclusions>
        <exclusion>
            <groupId>javax.servlet</groupId>
            <artifactId>javax.servlet-api</artifactId>
        </exclusion>
        <exclusion>
            <groupId>javax.servlet.jsp</groupId>
            <artifactId>javax.servlet.jsp-api</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

`spring-security-taglibs` 가 구 네임스페이스(`javax.servlet`)의 API 를 끌어오면, 이 프로젝트가 사용하는 `jakarta.servlet` API 와 동시에 클래스패스에 존재하게 됩니다. 두 API 는 패키지 이름만 다르고 클래스 이름은 같으므로, 컴파일과 실행 과정에서 어느 쪽을 참조하는지가 불명확해집니다. `<exclusion>` 은 해당 하위 의존성을 빌드 경로에서 제외합니다.

현재 의존성 트리를 확인하는 명령은 다음과 같습니다.

```bash
mvn dependency:tree
```

특정 라이브러리가 어디에서 들어왔는지 추적할 때 사용합니다.

---

## 4. 빌드 라이프사이클

Maven 의 기본 라이프사이클은 정해진 단계(phase)의 나열입니다. 어떤 단계를 실행하면 그 앞의 단계가 모두 먼저 실행됩니다.

| 단계 | 수행 내용 |
| :--- | :--- |
| `validate` | 프로젝트 구조와 설정을 검증합니다 |
| `compile` | `src/main/java` 를 컴파일해 `target/classes` 에 넣습니다 |
| `test` | `src/test/java` 를 컴파일하고 테스트를 실행합니다 |
| `package` | 컴파일 결과를 WAR 로 묶어 `target/` 에 만듭니다 |
| `verify` | 통합 테스트 등 검증을 수행합니다 |
| `install` | 산출물을 로컬 저장소(`~/.m2/repository`)에 설치합니다 |
| `deploy` | 원격 저장소에 배포합니다 |

`clean` 은 별도 라이프사이클이며 `target/` 디렉터리를 삭제합니다.

### 4.1 자주 쓰는 명령

```bash
mvn clean package            # target 삭제 후 WAR 생성 (테스트 포함)
mvn clean package -DskipTests  # 테스트를 건너뛰고 WAR 생성
mvn test                     # 테스트만 실행
mvn dependency:tree          # 의존성 트리 출력
mvn help:effective-pom       # 상속과 기본값이 반영된 최종 pom 확인
```

`Dockerfile` 은 두 번째 형태를 사용합니다.

```dockerfile
RUN mvn clean package -DskipTests
```

테스트를 건너뛰는 이유는 이 프로젝트의 테스트가 실제 데이터베이스 연결을 필요로 하기 때문입니다. Docker 빌드 단계에는 데이터베이스가 없으므로 테스트를 실행하면 실패합니다. 자세한 내용은 [[Testing-JUnit-Spring-Test]] 에 있습니다.

`-DskipTests` 와 `-Dmaven.test.skip=true` 는 다릅니다. 전자는 테스트를 컴파일하되 실행만 건너뛰고, 후자는 컴파일까지 건너뜁니다. 전자를 쓰면 테스트 코드의 컴파일 오류는 빌드 단계에서 발견됩니다.

---

## 5. 빌드 플러그인

### 5.1 maven-compiler-plugin (3.13.0)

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

`<annotationProcessorPaths>` 는 어노테이션 프로세서를 명시적으로 지정합니다. 이 설정이 없으면 컴파일러가 클래스패스 전체를 훑어 프로세서를 찾습니다. 대개는 동작하지만, 다른 의존성이 자체 프로세서를 포함하고 있으면 예기치 않은 프로세서가 함께 실행될 수 있습니다. 명시적으로 지정하면 Lombok 만 실행됩니다.

커밋 `64824ed chore: configure lombok annotation processor path in maven compiler plugin` 이 이 설정을 추가한 기록입니다.

`-parameters` 인자의 필요성은 [[Java-21]] 에서 설명합니다.

### 5.2 maven-war-plugin (3.4.0)

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <version>3.4.0</version>
    <configuration>
        <failOnMissingWebXml>false</failOnMissingWebXml>
        <warSourceDirectory>src/main/webapp</warSourceDirectory>
    </configuration>
</plugin>
```

`failOnMissingWebXml=false` 는 `web.xml` 이 없어도 빌드를 진행하라는 설정입니다. 서블릿 3.0 부터 자바 설정만으로 웹 애플리케이션을 구성할 수 있게 되어 `web.xml` 이 선택 사항이 되었기 때문에, 최신 플러그인의 기본값도 `false` 입니다. 이 프로젝트는 `web.xml` 을 사용하므로 이 설정이 실제로 작동할 일은 없습니다.

`warSourceDirectory` 는 기본값과 같은 경로를 지정한 것이므로 생략해도 동작에 차이가 없습니다.

### 5.3 finalName

```xml
<build>
    <finalName>dc-sf-spring</finalName>
    ...
</build>
```

이 설정이 없으면 산출물 이름은 `artifactId-version.war` 형식인 `dc-sf-spring-0.0.1-SNAPSHOT.war` 가 됩니다. `finalName` 을 지정하면 `dc-sf-spring.war` 로 고정됩니다.

배포 스크립트가 파일 이름을 고정된 문자열로 참조할 수 있게 하려는 설정입니다.

```dockerfile
COPY --from=build /app/target/dc-sf-spring.war /usr/local/tomcat/webapps/ROOT.war
```

`finalName` 을 바꾸면 `Dockerfile` 의 이 줄도 함께 고쳐야 합니다. 두 파일 사이에 문자열로만 연결된 의존 관계가 있으므로 주의가 필요합니다.

### 5.4 maven-resources-plugin (3.3.1)

```xml
<configuration>
    <encoding>UTF-8</encoding>
</configuration>
```

리소스 파일을 복사할 때 사용할 인코딩을 지정합니다. `<properties>` 의 `project.build.sourceEncoding` 이 이미 UTF-8 로 설정되어 있으므로 중복 지정이지만, 명시해 두면 플랫폼 기본 인코딩에 영향을 받지 않습니다.

한글이 포함된 SQL 이나 설정 파일이 깨지는 문제는 대부분 인코딩 설정 누락에서 비롯됩니다.

### 5.5 maven-surefire-plugin (3.2.5)

테스트를 실행하는 플러그인입니다. 별도 설정 없이 버전만 지정되어 있습니다.

Surefire 는 기본적으로 `*Test.java`, `Test*.java`, `*Tests.java`, `*TestCase.java` 패턴의 클래스를 테스트로 인식합니다. 이 프로젝트의 테스트 클래스가 `BoardMapperTests`, `DBTests` 처럼 `Tests` 로 끝나므로 패턴에 맞습니다.

JUnit 5 이상을 실행하려면 Surefire 2.22.0 이상이 필요합니다. 3.2.5 는 그 조건을 충족합니다.

---

## 6. 로컬 저장소

Maven 은 내려받은 라이브러리를 `~/.m2/repository` 에 보관하고 재사용합니다. 같은 라이브러리를 여러 프로젝트가 쓰더라도 한 번만 내려받습니다.

빌드가 의존성 관련 오류로 실패하고 원인을 찾기 어려울 때, 해당 라이브러리의 로컬 캐시 디렉터리를 삭제하고 다시 빌드하면 해결되는 경우가 있습니다. 내려받는 중 중단되어 파일이 손상된 상태가 남을 수 있기 때문입니다.

```bash
mvn clean package -U
```

`-U` 는 스냅샷 의존성을 강제로 갱신하는 옵션입니다.

---

## 7. 저장소에 포함된 불필요한 파일

저장소 루트에 `.metadata/` 디렉터리가 커밋되어 있습니다. 이는 Eclipse IDE 의 워크스페이스 메타데이터로, 개발자 개인의 IDE 상태(열린 파일, 창 배치, 인덱스)를 담고 있습니다.

이 디렉터리는 빌드에 필요하지 않고, 개발자마다 내용이 달라 병합 충돌의 원인이 됩니다. `.gitignore` 에 추가하고 추적에서 제외하는 것이 일반적입니다.

```gitignore
.metadata/
target/
*.class
.settings/
.project
.classpath
```

이미 커밋된 파일은 `.gitignore` 만으로는 추적이 해제되지 않으므로 별도의 인덱스 삭제 작업이 필요합니다. 이 작업은 이력을 변경하므로 협업 중인 저장소에서는 다른 참여자와 조율한 뒤 수행해야 합니다.

---

## 8. 관련 문서

- [[Tech-Stack-Overview]] — 전체 의존성 목록
- [[Java-21]] — 컴파일러 설정
- [[Lombok]] — 어노테이션 프로세서
- [[Docker-and-Tomcat-Deployment]] — 빌드 결과의 배포
