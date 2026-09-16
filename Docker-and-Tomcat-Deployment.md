# Docker 와 Tomcat 배포

이 문서는 `Dockerfile` 의 멀티 스테이지 빌드와 Tomcat 10.1 배포 구성을 설명합니다.

---

## 1. Dockerfile 전문

```dockerfile
# --- 1단계: 빌드 스테이지 (Maven + Java 21) ---
FROM maven:3.9.6-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

RUN mvn clean package -DskipTests

# --- 2단계: 실행 스테이지 (Tomcat 10.1 + Java 21) ---
FROM tomcat:10.1-jdk21-openjdk-slim

RUN rm -rf /usr/local/tomcat/webapps/*

COPY --from=build /app/target/dc-sf-spring.war /usr/local/tomcat/webapps/ROOT.war

ENV TZ=Asia/Seoul
ENV CATALINA_OPTS="-Djava.security.egd=file:/dev/./urandom -Duser.timezone=Asia/Seoul"
EXPOSE 8080
CMD ["catalina.sh", "run"]
```

---

## 2. 멀티 스테이지 빌드

### 2.1 단일 스테이지의 문제

빌드와 실행을 한 이미지에서 하면 최종 이미지에 다음이 모두 포함됩니다.

- Maven 실행 파일
- 내려받은 의존성 JAR 전체(`~/.m2/repository`)
- 자바 소스 코드
- 컴파일 중간 산출물

실행에 필요한 것은 WAR 파일 하나뿐인데, 나머지가 이미지 크기를 수백 메가바이트 늘립니다. 또한 소스 코드가 이미지에 남아 배포 환경에서 유출될 수 있습니다.

### 2.2 두 단계로 나누는 방식

```dockerfile
FROM maven:3.9.6-eclipse-temurin-21 AS build
```

`AS build` 는 이 단계에 이름을 붙입니다. 다음 단계에서 이 이름으로 파일을 가져옵니다.

```dockerfile
FROM tomcat:10.1-jdk21-openjdk-slim
COPY --from=build /app/target/dc-sf-spring.war /usr/local/tomcat/webapps/ROOT.war
```

`--from=build` 는 build 단계의 파일 시스템에서 파일을 복사하라는 지시입니다. 복사된 WAR 파일만 최종 이미지에 남고, build 단계의 나머지 내용은 버려집니다.

---

## 3. 빌드 단계

### 3.1 베이스 이미지

```dockerfile
FROM maven:3.9.6-eclipse-temurin-21 AS build
```

Maven 3.9.6 과 Eclipse Temurin JDK 21 이 설치된 이미지입니다. Eclipse Temurin 은 Eclipse Adoptium 프로젝트가 배포하는 OpenJDK 빌드입니다.

JDK 버전이 21 인 것은 `pom.xml` 의 `<release>21</release>` 설정과 맞춰야 하기 때문입니다. 이미지의 JDK 가 그보다 낮으면 컴파일이 실패합니다.

### 3.2 소스 복사와 빌드

```dockerfile
WORKDIR /app
COPY . .
RUN mvn clean package -DskipTests
```

`WORKDIR` 은 이후 명령의 기준 디렉터리를 설정합니다. 없으면 생성됩니다.

`COPY . .` 은 빌드 컨텍스트(Dockerfile 이 있는 디렉터리)의 모든 파일을 복사합니다. 저장소에 `.dockerignore` 파일이 없으므로 다음이 모두 복사됩니다.

- `.git/` — 전체 커밋 이력
- `.metadata/` — Eclipse 워크스페이스 메타데이터
- `Spring Legacy Migration_Hayoung.pdf` — 발표 자료
- `docs/` — 문서

이들은 빌드에 필요하지 않으므로 복사 시간과 빌드 캐시 효율을 낮춥니다. `.dockerignore` 를 추가하면 개선됩니다.

```
.git
.metadata
target
docs
*.pdf
*.md
```

`-DskipTests` 로 테스트를 건너뛰는 것은 빌드 단계에 데이터베이스가 없기 때문입니다. 이 프로젝트의 테스트는 실제 MySQL 연결을 필요로 합니다. 자세한 내용은 [[Testing-JUnit-Spring-Test]] 에 있습니다.

### 3.3 레이어 캐시를 활용하는 개선

Docker 는 각 명령의 결과를 레이어로 저장하고, 변경이 없으면 재사용합니다. 현재 구성은 소스를 한 글자만 고쳐도 `COPY . .` 레이어가 무효가 되어 `mvn package` 가 의존성을 처음부터 내려받습니다.

의존성 다운로드를 분리하면 이를 개선할 수 있습니다.

```dockerfile
FROM maven:3.9.6-eclipse-temurin-21 AS build
WORKDIR /app

# pom.xml 만 먼저 복사해 의존성을 내려받습니다
COPY pom.xml .
RUN mvn dependency:go-offline

# 소스는 그 뒤에 복사합니다
COPY src ./src
RUN mvn clean package -DskipTests
```

`pom.xml` 이 바뀌지 않는 한 의존성 다운로드 레이어가 재사용되므로, 소스만 수정했을 때의 빌드가 빨라집니다.

---

## 4. 실행 단계

### 4.1 베이스 이미지

```dockerfile
FROM tomcat:10.1-jdk21-openjdk-slim
```

| 요소 | 값 | 이유 |
| :--- | :--- | :--- |
| Tomcat | 10.1 | `jakarta.servlet` 네임스페이스를 지원하는 최소 버전대 |
| JDK | 21 | `pom.xml` 의 컴파일 대상과 일치 |
| 태그 | `slim` | 불필요한 패키지를 제외한 축소 이미지 |

**Tomcat 10 이상이 필수인 이유**: 이 프로젝트는 `jakarta.servlet` API 를 사용합니다. Tomcat 9 이하는 `javax.servlet` 만 인식하므로 애플리케이션이 동작하지 않습니다. 자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

### 4.2 기본 애플리케이션 제거

```dockerfile
RUN rm -rf /usr/local/tomcat/webapps/*
```

Tomcat 이미지에는 관리 도구(`manager`, `host-manager`)와 예제(`examples`), 기본 페이지(`ROOT`)가 포함되어 있습니다.

이를 제거하는 이유는 두 가지입니다. 첫째, 배포할 WAR 를 `ROOT.war` 로 놓으려면 기존 `ROOT` 디렉터리를 비워야 합니다. 둘째, 관리 도구는 공격 대상이 되므로 운영 환경에 두지 않는 것이 안전합니다.

### 4.3 ROOT.war 로 배포

```dockerfile
COPY --from=build /app/target/dc-sf-spring.war /usr/local/tomcat/webapps/ROOT.war
```

Tomcat 은 `webapps/` 아래의 WAR 파일 이름으로 컨텍스트 경로를 결정합니다.

| WAR 파일 이름 | 접근 주소 |
| :--- | :--- |
| `ROOT.war` | `http://호스트:8080/` |
| `myapp.war` | `http://호스트:8080/myapp/` |

`ROOT.war` 로 놓으면 컨텍스트 경로가 빈 문자열이 됩니다. 이 프로젝트의 JSP 가 `/board/list` 같은 절대 경로 링크를 사용하는데, 그 링크들이 동작하는 것은 이 배포 방식 때문입니다. 다른 이름으로 배포하면 절대 경로 링크가 모두 깨집니다. 자세한 내용은 [[JSP-and-JSTL]] 의 "내장 객체" 절에 있습니다.

`dc-sf-spring.war` 라는 이름은 `pom.xml` 의 `<finalName>` 설정으로 고정된 것입니다. 그 설정을 바꾸면 `Dockerfile` 의 이 줄도 함께 고쳐야 합니다.

### 4.4 환경 변수

```dockerfile
ENV TZ=Asia/Seoul
ENV CATALINA_OPTS="-Djava.security.egd=file:/dev/./urandom -Duser.timezone=Asia/Seoul"
```

**`TZ`** — 컨테이너 운영체제의 타임존입니다. 컨테이너 이미지의 기본값은 대개 UTC 입니다.

**`-Duser.timezone=Asia/Seoul`** — JVM 의 기본 타임존입니다. `TZ` 와 별도로 지정하는 이유는 JVM 이 항상 시스템 타임존을 따르는 것은 아니기 때문입니다.

이 프로젝트는 타임존을 세 곳에서 설정합니다.

| 계층 | 설정 위치 | 설정 내용 |
| :--- | :--- | :--- |
| 컨테이너 OS | `Dockerfile` | `TZ=Asia/Seoul` |
| JVM | `Dockerfile` | `-Duser.timezone=Asia/Seoul` |
| MySQL 세션 | `root-context.xml` | `SET time_zone = '+09:00'` |
| JDBC 드라이버 | `root-context.xml` | `serverTimezone=Asia/Seoul` |

네 곳이 모두 일치해야 화면에 표시되는 시각이 어긋나지 않습니다. 자세한 내용은 [[HikariCP-and-DataSource]] 에 있습니다.

**`-Djava.security.egd=file:/dev/./urandom`** — 자바의 난수 생성기가 사용할 엔트로피 소스를 지정합니다.

리눅스의 `/dev/random` 은 시스템이 수집한 엔트로피가 부족하면 충분히 모일 때까지 읽기를 차단합니다. 컨테이너처럼 하드웨어 이벤트가 적은 환경에서는 엔트로피가 느리게 쌓이므로, 세션 ID 생성 같은 작업에서 수십 초가 지연될 수 있습니다.

`/dev/urandom` 은 차단하지 않고 즉시 값을 반환합니다. 경로에 `/./` 가 들어간 것은 관용적인 표기입니다. 일부 JVM 버전이 `file:/dev/urandom` 이라는 값을 특별 취급하여 `/dev/random` 으로 되돌리는 동작을 했기 때문에, 그 처리를 우회하려고 `.` 를 끼워 넣는 방식이 퍼졌습니다.

### 4.5 포트와 실행 명령

```dockerfile
EXPOSE 8080
CMD ["catalina.sh", "run"]
```

`EXPOSE` 는 컨테이너가 사용하는 포트를 문서화합니다. 실제 포트 연결은 실행 시점에 `-p` 옵션으로 지정합니다. `EXPOSE` 만으로는 외부에서 접근할 수 없습니다.

`catalina.sh run` 은 Tomcat 을 포그라운드로 실행합니다. `start` 를 쓰면 백그라운드로 실행되고 메인 프로세스가 종료되므로 컨테이너가 바로 멈춥니다. 컨테이너는 메인 프로세스가 살아 있는 동안만 유지됩니다.

---

## 5. 실행 방법

```bash
# 이미지 빌드
docker build -t daechul-spring .

# 로컬 MySQL 에 연결하여 실행
docker run -d -p 8080:8080 \
  -e DB_URL="jdbc:mysql://host.docker.internal:3306/dcdb?serverTimezone=Asia/Seoul&characterEncoding=UTF-8&useUnicode=true" \
  -e DB_USERNAME=dcdb \
  -e DB_PASSWORD=비밀번호 \
  --name daechul \
  daechul-spring

# 로그 확인
docker logs -f daechul
```

`-e` 로 전달한 환경 변수는 `root-context.xml` 의 `${DB_URL:...}` 표기로 읽힙니다. 환경 변수가 없으면 콜론 뒤의 기본값이 적용됩니다.

`host.docker.internal` 은 컨테이너에서 호스트 머신을 가리키는 이름입니다. 컨테이너 안의 `localhost` 는 컨테이너 자신을 의미하므로 호스트의 MySQL 에 연결되지 않습니다.

로그는 표준 출력으로 나가므로 `docker logs` 로 확인합니다. `log4j2.xml` 이 콘솔 어펜더만 사용하는 것이 이 방식에 맞는 구성입니다.

---

## 6. 배포 환경

`README.md` 에 배포 주소가 있습니다.

```
https://daechul-spring-legacy.onrender.com/
```

> 무료 호스팅 특성상 첫 접속 시 콜드스타트(Cold Start)로 인해 약 30~50초의 로딩이 발생할 수 있습니다.

콜드스타트는 일정 시간 요청이 없어 중지된 컨테이너가 다음 요청에서 다시 시작되는 현상입니다. 그 시간 동안 다음 작업이 순차적으로 진행됩니다.

1. 컨테이너 시작
2. Tomcat 시작
3. WAR 압축 해제
4. TLD 및 어노테이션 스캔
5. 스프링 루트 컨텍스트 생성 (데이터소스 연결, 매퍼 스캔, 스키마 스크립트 실행)
6. `DispatcherServlet` 초기화 및 서블릿 컨텍스트 생성

`META-INF/context.xml` 의 TLD 스캔 억제 설정이 4번 단계를 줄이려는 조치입니다.

```xml
<JarScanner>
    <JarScanFilter defaultTldScan="false" defaultPluggabilityScan="false"
                   tldScan="jstl*.jar,jakarta.servlet.jsp.jstl*.jar,spring-webmvc*.jar,spring-security-taglibs*.jar" />
</JarScanner>
```

자세한 내용은 [[Jakarta-EE-and-Servlet]] 에 있습니다.

---

## 7. 개선을 검토할 항목

### 7.1 .dockerignore 추가

현재 `.git`, `.metadata`, PDF 파일까지 모두 빌드 컨텍스트로 전송됩니다. `.dockerignore` 파일로 제외하면 빌드 시간과 캐시 효율이 개선됩니다.

### 7.2 레이어 캐시 활용

`pom.xml` 을 먼저 복사해 의존성을 내려받는 구조로 바꾸면, 소스만 수정했을 때 의존성 다운로드를 건너뜁니다.

### 7.3 헬스체크

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s \
  CMD curl -f http://localhost:8080/ || exit 1
```

컨테이너가 살아 있으면서도 애플리케이션이 응답하지 않는 상태를 감지할 수 있습니다. `--start-period` 는 시작 직후의 검사 실패를 무시하는 시간이며, 이 프로젝트의 시작 시간을 고려해 여유 있게 설정해야 합니다.

### 7.4 JVM 메모리 설정

컨테이너에 메모리 제한이 걸린 환경에서는 JVM 의 힙 크기를 명시하는 편이 안전합니다.

```dockerfile
ENV CATALINA_OPTS="... -XX:MaxRAMPercentage=75.0"
```

`-XX:MaxRAMPercentage` 는 컨테이너에 할당된 메모리의 비율로 최대 힙을 지정합니다. 고정 값(`-Xmx512m`)보다 유연합니다.

### 7.5 비 root 사용자 실행

Tomcat 공식 이미지는 root 로 실행됩니다. 보안상 별도 사용자를 만들어 권한을 낮추는 것이 권장됩니다.

```dockerfile
RUN useradd -r -u 1001 tomcat && chown -R tomcat:tomcat /usr/local/tomcat
USER tomcat
```

### 7.6 비밀번호 기본값 제거

`root-context.xml` 의 `${DB_PASSWORD:1234}` 는 환경 변수가 없을 때 `1234` 를 사용합니다. 배포 환경에서 환경 변수 설정을 빠뜨리면 이 값으로 연결을 시도하게 되고, 실패 원인이 드러나지 않습니다.

기본값을 제거하면 환경 변수 누락이 시작 시점에 오류로 드러납니다.

---

## 8. 관련 문서

- [[Maven-Build]] — WAR 생성과 `finalName`
- [[Jakarta-EE-and-Servlet]] — Tomcat 버전 요구 사항
- [[HikariCP-and-DataSource]] — 환경 변수 기반 연결 설정
- [[Logging-Log4j2]] — 컨테이너 로그
- [[Testing-JUnit-Spring-Test]] — 테스트를 건너뛰는 이유
