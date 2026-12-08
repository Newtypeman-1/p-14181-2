# p-14181-2 : 스프링부트 REST API 인증/인가 (1부 API KEY, 1강 ~ 24강)

이 문서는 강의를 따라가며 진행한 과정을 **나중에 다시 복습할 수 있도록** 순서대로 기록한 노트입니다.

- 강의 문서 : https://www.slog.gg/p/14181
- 재생목록 : https://www.youtube.com/playlist?list=PLE0hRBClSk5K5O9pugTgH4qaKRZZNjLql
- 기반 프로젝트 : https://slog.gg/p/14172 (68강 시점, https://github.com/jhs512/p-14172-2 의 `068` 태그)
- 강사 저장소 : https://github.com/jhs512/p-14181-2 (태그 `001`, `002`, `004` ... 가 강의별 커밋)

## 복습하는 방법

- 커밋 하나가 강의의 커밋 하나에 대응합니다. 커밋 메시지는 `NNN: [type] 설명 (N강)` 형식입니다.
- 각 단계의 코드를 보려면 `git log --oneline` 으로 커밋을 찾고 `git show <커밋>` 으로 변경 내용을 봅니다.
- 모든 커밋에서 `./gradlew build`(테스트 포함)가 통과하도록 했습니다.

## 전체 흐름 한눈에 보기

1부의 목표는 "요청을 보낸 사람이 누구인지 서버가 알게 하는 것(인증)"입니다. 다음 순서로 방법이 발전합니다.

1. 회원(Member)이 없으면 인증도 없다 → 회원 엔티티와 샘플 회원 생성 (4강)
2. 글/댓글에 작성자 연결 (5 ~ 8강)
3. 글 작성 시 `username` 을 받아서 작성자로 사용 → 사칭 가능 (9강)
4. `password` 도 받아서 사칭 차단 → 매 요청마다 비밀번호 전송이라는 문제 (10강)
5. 오류 응답 통일 : `ServiceException` + `GlobalExceptionHandler` (11 ~ 12강)
6. `username/password` 대신 `apiKey` 로 인증 (14 ~ 17강)
7. 회원가입 / 로그인 API, 로그인하면 `apiKey` 발급 (18 ~ 20강)
8. Postman 에서 `apiKey` 를 컬렉션 변수로 관리 (21 ~ 22강)
9. `apiKey` 를 쿼리 파라미터가 아니라 `Authorization: Bearer {apiKey}` 헤더로 전달 (23 ~ 24강)

---

# 1강 : 프로젝트 세팅

- 영상 : https://youtu.be/V5-ar0q1hho
- 커밋 : `001: [feat] 개발 환경 세팅 및 프로젝트 생성`

## 한 일

IntelliJ(또는 https://start.spring.io)에서 Spring Boot 프로젝트를 생성합니다.

- JDK 25 (배포판은 상관없음)
- Gradle Kotlin DSL, Spring Boot `4.2.0`
- group `com`, 패키지 `com.back`
- 의존성 : Spring Web(`spring-boot-starter-webmvc`), Lombok, DevTools

```kotlin
// build.gradle.kts (1강 시점)
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    compileOnly("org.projectlombok:lombok")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    annotationProcessor("org.projectlombok:lombok")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    ...
}
```

## Git 연결

```bash
git init -b main
gh repo create p-14181-2 --public --source=. --remote=origin # 본인 계정에 원격 저장소 생성
git add .
git commit -m "001"
git push -u origin main
```

> 메모 : 이 저장소에서는 메인 클래스가 `P141812Application` 으로 생성되었고 Gradle Wrapper 는 `9.9.3` 입니다.
> 강사 코드는 `BackApplication` 이며, 2강에서 기반 프로젝트를 가져오면서 `BackApplication` 으로 맞춥니다.
