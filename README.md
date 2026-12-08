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

---

# 2강 : 기반 프로젝트에서 가져오기

- 영상 : https://youtu.be/68BwCXOrcsg
- 커밋 : `002: [feat] 기반 프로젝트(p-14172-2, 068) 가져오기 (2강)`

## 한 일

이전 강의(REST API 강의 68강)까지 만든 글/댓글 REST API 프로젝트를 그대로 가져와서 출발점으로 삼습니다.
원격 저장소의 태그를 **임시 브랜치에 병합 → 충돌 해결 → main 에 `--squash` 로 합치기** 순서로 진행합니다.
`--squash` 를 쓰면 기반 프로젝트의 커밋 이력은 들어오지 않고 결과물만 커밋 하나(`002`)로 남습니다.

```bash
git remote add base https://github.com/jhs512/p-14172-2
git checkout -b temp
git fetch --no-tags base refs/tags/068
git merge --no-edit --allow-unrelated-histories FETCH_HEAD   # 서로 관련 없는 이력이라 옵션 필요

# 충돌 해결
git checkout HEAD -- gradle/wrapper gradlew gradlew.bat       # 1강의 Gradle Wrapper 유지 (ours)
git checkout --theirs -- .gitignore build.gradle.kts          # 기반 프로젝트 것 사용 (theirs)
git checkout --theirs -- src/main/resources/application.yaml
# 강의 : git rm -- db_dev.mv.db src/test/java/com/back/BackApplicationTests.java
# 이 저장소 : 메인 클래스 이름이 달라서 1강에서 생긴 파일을 지움 (BackApplication.java 는 기반 프로젝트 것을 사용)
git rm -- src/main/java/com/back/P141812Application.java src/test/java/com/back/P141812ApplicationTests.java
```

`build.gradle.kts` 에서 Spring Boot 버전을 `4.2.0`, `description` 을 `"p-14181-2"` 로 고칩니다.

```bash
git add .
git commit -m "fix"            # 충돌 해결 완료 (temp 브랜치)
git checkout main
git merge --squash temp        # temp 의 변경 내용을 스테이징만 함 (커밋은 따로)
git add .
git commit -m "002"
git branch -D temp
git remote remove base
git push origin main
```

## 가져온 프로젝트 구조 (복습 포인트)

```
com.back
├── BackApplication.java                 @SpringBootApplication + @EnableJpaAuditing
├── domain
│   ├── home/home/controller/HomeController
│   └── post
│       ├── post         (Post 엔티티, PostDto, PostRepository, PostService, ApiV1PostController)
│       └── postComment  (PostComment 엔티티, PostCommentDto, ApiV1PostCommentController)
└── global
    ├── aspect/ResponseAspect            RsData 의 statusCode 로 HTTP 응답코드를 맞춰줌
    ├── globalExceptionHandler           예외 → RsData 응답으로 변환
    ├── initData/BaseInitData            샘플 글 3개, 댓글 5개 생성
    ├── jpa/entity/BaseEntity            id, createDate, modifyDate 공통 필드
    ├── rsData/RsData                    공통 응답 포맷 (resultCode, msg, data)
    ├── springDoc/SpringDocConfig        Swagger UI (/swagger-ui/index.html)
    └── webMvc/WebMvcConfig
```

- 추가 의존성 : JPA, Validation, H2(+ h2console), springdoc-openapi
- `application.yaml` 에서 `dev` 프로필을 기본으로 켜고, `application-dev.yaml` 은 파일 DB(`./db_dev`),
  `application-test.yaml` 은 메모리 DB(`jdbc:h2:mem:db_test`) 를 사용합니다.
- `RsData` 의 `resultCode` 가 `"201-1"` 이면 앞부분 `201` 이 HTTP 상태코드가 됩니다. `ResponseAspect` 가 그 값을 응답에 세팅합니다.

```java
public record RsData<T>(String resultCode, @JsonIgnore int statusCode, String msg, T data) {
    public RsData(String resultCode, String msg, T data) {
        this(resultCode, Integer.parseInt(resultCode.split("-", 2)[0]), msg, data);
    }
}
```

---

# 3강 : 커밋 이력 정리 방법 (코드 변경 없음)

- 영상 : https://youtu.be/3PrX2kNVk_k

`--squash` 없이 병합해서 기반 프로젝트의 커밋 이력이 딸려 들어왔다면, `.git` 을 지우고 새로 시작할 수 있습니다.

```bash
practice_repo=내-GitHub-아이디/p-14181-2
gh repo delete "$practice_repo" --yes   # 기존 원격 저장소 삭제
gh repo create "$practice_repo" --public
rm -rf .git
git init -b main
git remote add origin "https://github.com/$practice_repo"
git add .
git commit -m "002"
git push origin main -f
```

강사 코드에서 바로 시작하고 싶다면 강사 저장소를 clone 한 뒤 `git checkout 002` 후 `.git` 을 지우고 새로 init 하면 됩니다.

---

# 4강 : 회원 엔티티와 샘플 회원 5명

- 영상 : https://youtu.be/ZFiV9WNTcnk
- 커밋 : `003: [feat] 회원 엔티티 추가 및 샘플 회원 5명 생성 (4강)` (강사 태그 `004`)

## 개념 : 로그인 / 인증 / 인가

| 용어 | 비유 | 의미 |
|---|---|---|
| 로그인 | 신분증 발급 | 신원정보와 권한이 담긴 신분증을 받는 행위 |
| 인증(Authentication) | 신분증 확인 | 신분증이 있는지, 유효한지, 요청자가 누구인지 확인 |
| 인가(Authorization) | 권한 체크 | 그 요청자가 해당 작업을 할 권한이 있는지 확인 |

인증/인가 → 로그인이 먼저 필요 → 로그인하려면 회원가입 필요 → 회원 테이블 필요 → **`Member` 엔티티부터 만든다.**

## 한 일

- `domain/member/member/entity/Member` : `username`, `password`, `nickname` (BaseEntity 상속으로 id/createDate/modifyDate 자동)
- `MemberRepository extends JpaRepository<Member, Integer>`
- `MemberService` : `count()`, `join(username, password, nickname)`
- `BaseInitData` 를 `work1`(회원) → `work2`(글/댓글) → `work3`(비어있음) 로 분리

```java
@Transactional
public void work1() {
    if (memberService.count() > 0) return;   // 이미 있으면 다시 만들지 않음

    memberService.join("system", "1234", "시스템"); // 이것의 용도는 추후에 설명
    memberService.join("admin", "1234", "관리자");
    memberService.join("user1", "1234", "유저1");
    memberService.join("user2", "1234", "유저2");
    memberService.join("user3", "1234", "유저3");
}
```

- `self.work1()` 처럼 **자기 자신의 프록시(`@Lazy self`)** 를 통해 호출해야 `@Transactional` 이 적용됩니다.
- 주의 : 아직 회원가입 시 `username` 중복체크를 하지 않습니다. (18 ~ 19강에서 처리)

---

# 5강 : 글과 댓글에 작성자 연결

- 영상 : https://youtu.be/XZQKYqMLrGU
- 커밋 : `004: [feat] 글과 댓글 작성 시 작성자 지정 (5강)` (강사 태그 `005`)

## 한 일

- `Post`, `PostComment` 에 작성자 연관관계 추가. 처음부터 **`@ManyToOne(fetch = LAZY)`** 로 선언합니다.
  (기본값 EAGER 는 글을 조회할 때마다 회원까지 즉시 조회해서 불필요한 쿼리가 늘어남)

```java
public class Post extends BaseEntity {
    @ManyToOne(fetch = LAZY)
    private Member author;
    ...
    public PostComment addComment(Member author, String content) { ... }
}
```

- 생성자/서비스 시그니처에 `Member author` 추가
  - `postService.write(author, title, content)`
  - `postService.writeComment(author, post, content)`
- `MemberRepository.findByUsername(String)` → `Optional<Member>` (스프링 데이터 JPA 메서드 이름 규칙으로 쿼리 자동 생성)
- 샘플 데이터 : 글 1, 2 는 user1, 글 3 은 user2 가 작성. 댓글도 적절히 분배.
- 컨트롤러에서 글/댓글을 만들 때는 **일단 작성자를 user1 로 고정** 합니다. (누가 요청했는지 아직 알 방법이 없기 때문)

```java
Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정
Post post = postService.write(actor, reqBody.title, reqBody.content);
```

> 팁 : 스키마가 바뀌었으므로 로컬 `db_dev.mv.db` 에 예전 데이터가 남아 있으면 작성자가 `null` 인 글이 있을 수 있습니다.
> 꼬였다면 서버를 끄고 `db_dev.mv.db` 를 지운 뒤 다시 실행하세요.

---

# 6강 : 글/댓글 DTO 에 authorId, authorName (댓글은 postId 도) 추가

- 영상 : https://youtu.be/A83XUt-haxM
- 커밋
  - `005: [feat] PostDto에 authorId, authorName 필드 추가 (6강)` (강사 태그 `006`)
  - `006: [feat] PostCommentDto에 authorId, authorName, postId 필드 추가 (6강)` (강사 태그 `006-2`)

## 한 일 (1) PostDto

- `Member.getName()` 추가 : 지금은 `nickname` 을 그대로 돌려줍니다. 화면에 보일 "이름" 이라는 개념을 따로 둔 것.
- `PostDto` 에 `authorId`, `authorName` 추가

```java
public record PostDto(int id, LocalDateTime createDate, LocalDateTime modifyDate,
                      int authorId, String authorName, String title, String content) {
    public PostDto(Post post) {
        this(post.getId(), post.getCreateDate(), post.getModifyDate(),
             post.getAuthor().getId(), post.getAuthor().getName(),
             post.getTitle(), post.getContent());
    }
}
```

## 한 일 (2) PostCommentDto

- `PostCommentDto` 에 `authorId`, `authorName`, `postId` 추가 (어느 글의 댓글인지도 알려줌)

```java
postComment.getAuthor().getId(),
postComment.getAuthor().getName(),
postComment.getPost().getId(),
```

## Postman 컬렉션

강의 문서의 Postman Collection(https://www.slog.gg/p/14181/raw/1)을 Import 해서 사용합니다.
컬렉션 변수 `baseURL` = `http://localhost:8080`. (로그인/apiKey 관련 요청은 뒤 강의에서 사용)

---

# 7강 : DTO 스펙이 바뀌면 테스트에도 반영

- 영상 : https://youtu.be/B4llOdqnQBY
- 커밋 : `007: [test] 글/댓글 DTO 변경사항을 테스트에 반영 (7강)` (강사 태그 `007`)

## 한 일

6강에서 DTO 에 필드를 추가했으니, 컨트롤러 테스트(`MockMvc` + `jsonPath`)에서도 새 필드를 검증합니다.

```java
.andExpect(jsonPath("$.data.authorId").value(post.getAuthor().getId()))
.andExpect(jsonPath("$.data.authorName").value(post.getAuthor().getName()))
// 댓글은 추가로
.andExpect(jsonPath("$.data.postId").value(postComment.getPost().getId()))
```

- 다건 조회는 `"$[%d].authorId".formatted(i)` 처럼 인덱스로 검증합니다.
- 테스트 실행 : `./gradlew test` (테스트는 `test` 프로필 = 메모리 DB 사용)

---

# 8강 : DTO 에는 꼭 필요한 데이터만 (최소공개원칙, 코드 변경 없음)

- 영상 : https://youtu.be/gq94Fi0mUew

엔티티를 통째로 응답하거나 DTO 안에 연관 엔티티(`author`, `post`)를 객체째로 넣으면, 필요 없는 정보까지 노출되고
JSON 이 커지며 LAZY 로딩/순환참조 문제도 생깁니다. 그래서 `authorId`, `authorName`, `postId` 처럼 **필요한 값만 평평하게** 담습니다.

적당한 예 (4번 댓글)

```json
{ "id": 4, "createDate": "...", "modifyDate": "...",
  "authorId": 5, "authorName": "유저3", "postId": 2, "content": "댓글 2-1" }
```

과한 예 : `"author": { id, createDate, modifyDate, name }`, `"post": { ..., "author": { ... } }` 처럼 중첩 객체가 통째로 들어감

---

# 9강 : 글 작성 시 username 파라미터로 작성자 지정

- 영상 : https://youtu.be/8Bht_HaQBrw
- 커밋
  - `008: [feat] 글 작성 시 username 파라미터를 입력받아 작성자로 사용 (9강)` (강사 태그 `009`)
  - `009: [feat] ConstraintViolationException 예외 응답 처리 (9강)` (강사 태그 `009-2`)

## 한 일 (1) username 파라미터

"누가 요청했는지" 를 서버에 알려주는 가장 단순한 방법 : 요청에 `username` 을 같이 보낸다. (= 일종의 신분증)

```java
@RestController
@Validated                         // 메서드 파라미터(@RequestBody 가 아닌 것)에 붙인 검증 어노테이션을 동작시킴
@RequestMapping("/api/v1/posts")
public class ApiV1PostController {
    public RsData<PostDto> write(
            @RequestBody @Valid PostWriteReqBody reqBody,
            @NotBlank @Size(min = 2, max = 30) String username   // 쿼리 파라미터 ?username=user1
    ) {
        Member actor = memberService.findByUsername(username).get();
        ...
```

- 테스트 : `post("/api/v1/posts?username=user1")`
- `@Valid` 는 `@RequestBody` 객체 검증, `@Validated`(클래스) 는 단순 파라미터 검증 → 실패 시 예외 종류가 다릅니다.
  - `@RequestBody @Valid` 실패 → `MethodArgumentNotValidException`
  - 메서드 파라미터 검증 실패 → `ConstraintViolationException` (아래에서 처리)

## 한 일 (2) ConstraintViolationException 응답 처리

`username` 없이 요청하면 `ConstraintViolationException` 이 터지는데, 처리하지 않으면 500 이 나갑니다.
`GlobalExceptionHandler` 에서 기존 `MethodArgumentNotValidException` 과 **같은 형식(`필드-코드-메시지`)** 의 400 응답으로 바꿉니다.

```java
@ExceptionHandler(ConstraintViolationException.class)
public ResponseEntity<RsData<Void>> handle(ConstraintViolationException ex) {
    String message = ex.getConstraintViolations().stream()
            .map(violation -> {
                // propertyPath 예: "write.username" → "username"
                String field = violation.getPropertyPath().toString().split("\\.", 2)[1];
                // messageTemplate 예: "{jakarta.validation.constraints.NotBlank.message}" → "NotBlank"
                String[] bits = violation.getMessageTemplate().split("\\.");
                String code = bits[bits.length - 2];
                return "%s-%s-%s".formatted(field, code, violation.getMessage());
            })
            .sorted(Comparator.comparing(String::toString))
            .collect(Collectors.joining("\n"));

    return new ResponseEntity<>(new RsData<>("400-1", message), BAD_REQUEST);
}
```

## 문제 발생

- **사칭이 가능하다.** user2 가 `?username=user1` 을 보내면 user1 인 척 글을 쓸 수 있다.

---

# 10강 : 비밀번호까지 입력받아 사칭 차단

- 영상 : https://youtu.be/JHlXCQMVfw4
- 커밋 : `010: [feat] 글 작성 시 password도 입력받아 사칭 방지 (10강)` (강사 태그 `010`)

## 한 일

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password
) {
    Member actor = memberService.findByUsername(username).get();
    if (!actor.getPassword().equals(password)) throw new IllegalArgumentException("비밀번호가 일치하지 않습니다.");
    ...
```

- 테스트 : `post("/api/v1/posts?username=user1&password=1234")`

## 문제 상황 정리

- ~~사칭이 가능하다.~~ → 비밀번호까지 알아야 하므로 사칭이 쉽지 않다.
- **오류 메시지가 통일되지 않는다.**
  - username 이 틀리면 `NoSuchElementException` → `404-1 해당 데이터가 존재하지 않습니다.`
  - password 가 틀리면 `IllegalArgumentException` → 처리되지 않아 500 에러
- 매 요청마다 username/password 를 포함시켜야 한다.
- 클라이언트에 username/password 가 저장되어야 한다.

---

# 11강 : 오류 메시지 통일 (ServiceException)

- 영상 : https://youtu.be/_qejWm7bw9w
- 커밋
  - `011: [feat] resultCode와 msg를 담는 ServiceException 도입 (11강)` (강사 태그 `011`)
  - `012: [feat] GlobalExceptionHandler에 ServiceException 처리 추가 (11강)` (강사 태그 `011-2`)
  - `013: [refactor] HttpServletResponse로 응답코드 직접 설정 (11강)` (강사 태그 `011-3`)

## 한 일 (1) ServiceException

비즈니스 로직에서 "이런 결과코드와 메시지로 실패시켜라" 를 표현하는 예외를 만듭니다.

```java
package com.back.global.exception;

public class ServiceException extends RuntimeException {
    private final String resultCode;
    private final String msg;

    public ServiceException(String resultCode, String msg) {
        super(resultCode + " : " + msg);
        this.resultCode = resultCode;
        this.msg = msg;
    }

    public RsData<Void> getRsData() {
        return new RsData<>(resultCode, msg, null);
    }
}
```

컨트롤러에서는 `401` (인증 실패) 계열 코드로 통일합니다.

```java
Member actor = memberService.findByUsername(username)
        .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 회원입니다."));
if (!actor.getPassword().equals(password)) throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
```

## 한 일 (2) GlobalExceptionHandler 에서 ServiceException 처리

```java
@ExceptionHandler(ServiceException.class)
public ResponseEntity<RsData<Void>> handle(ServiceException ex) {
    return new ResponseEntity<>(ex.getRsData(), BAD_REQUEST);
}
```

→ 응답 본문은 `{"resultCode":"401-1","msg":"존재하지 않는 회원입니다."}` 로 통일되었지만,
**HTTP 상태코드는 항상 400** 으로 고정되어 resultCode(401)와 어긋나는 문제가 남습니다.

## 한 일 (3) HttpServletResponse 로 응답코드를 직접 설정

- `@ControllerAdvice` → **`@RestControllerAdvice`** (= `@ControllerAdvice` + `@ResponseBody`) 로 바꿔서
  `ResponseEntity` 없이 `RsData` 를 그대로 리턴해도 JSON 으로 응답됩니다.
- 상태코드는 `RsData.statusCode()` (resultCode 앞부분) 로 직접 세팅합니다.

```java
@ExceptionHandler(ServiceException.class)
public RsData<Void> handle(ServiceException ex, HttpServletResponse response) {
    RsData<Void> rsData = ex.getRsData();
    response.setStatus(rsData.statusCode());   // "401-1" → 401
    return rsData;
}
```

## 문제 상황 정리

- ~~사칭이 가능하다.~~
- ~~오류 메시지가 통일되지 않는다.~~ → `ServiceException` 으로 통일
- 매 요청마다 username/password 를 포함시켜야 한다.
- 클라이언트(스마트폰/웹브라우저)에 username/password 가 저장되어야 한다.

---

# 12강 : ServiceException 을 따로 만든 이유 (코드 변경 없음)

- 영상 : https://youtu.be/vq_dk9mt3Sw

`IllegalArgumentException` 같은 기존 예외는 메시지만 담을 수 있습니다.
`ServiceException` 은 **resultCode 까지** 담을 수 있어서, 예외 하나로 "HTTP 상태코드 + 세부 결과코드 + 메시지" 를
그대로 `RsData` 응답으로 바꿀 수 있습니다. (`401-1` 존재하지 않는 회원 / `401-2` 비밀번호 불일치 처럼 세분화 가능)

---

# 13강 : 지금까지 총정리 (코드 변경 없음)

- 영상 : https://youtu.be/bVMXkHafkTA

- 사용자에게 글을 쓸 때마다 username/password 를 입력하라고 할 수는 없다.
  - 로그인에 성공하면 사용자를 구분할 수 있는 정보를 클라이언트에 저장해 두고, 이후 모든 API 호출에 포함시켜야 한다.
- **서버(스프링부트)는 금붕어다.** 기억력이 없어서 스스로 사용자를 구분하지 못한다.
- 그래서 모든 요청에는 "누가 보냈는지" 에 대한 정보(= 인증정보, 신분증)가 있어야 한다. 현재는 그것이 username/password.
- 그런데 매 요청마다 username/password 가 네트워크로 오가고, 앱이 그것을 저장하고 있는 것은 보안상 좋지 않다.
- **해결 방향 : 인증정보로 username/password 대신 API KEY 를 사용한다.**

---

# 14강 : 회원에게 apiKey 추가, username/apiKey 유니크

- 영상 : https://youtu.be/A6vmdg69CeQ
- 커밋 : `014: [feat] 회원에 apiKey 추가 및 username, apiKey 유니크 설정 (14강)` (강사 태그 `014`)

## 한 일

```java
public class Member extends BaseEntity {
    @Column(unique = true)
    private String username;
    private String password;
    private String nickname;
    @Column(unique = true)
    private String apiKey;

    public Member(String username, String password, String nickname) {
        ...
        this.apiKey = UUID.randomUUID().toString();   // 가입 시 무작위 키 발급
    }
}
```

- `apiKey` 는 회원마다 고유한, 추측하기 어려운 문자열(UUID). 이 값 하나로 "누구인지" 를 식별합니다.
- `@Column(unique = true)` → DB 에 유니크 제약조건 생성. 같은 username/apiKey 를 가진 회원이 둘 생길 수 없음.

> 팁 : `ddl-auto: update` 는 기존 테이블에 유니크 제약/컬럼을 깔끔하게 추가하지 못할 수 있습니다.
> 기존 회원에게는 apiKey 가 `null` 이 됩니다. 서버를 끄고 `db_dev.mv.db` 를 지우고 다시 실행하세요.

---

# 15강 : 글 작성 시 username/password 대신 apiKey 로 인증

- 영상 : https://youtu.be/lJZqDIX7c5w
- 커밋 : `015: [feat] 글 작성 시 username/password 대신 apiKey로 인증 (15강)` (강사 태그 `015`)

## 한 일

- `MemberRepository.findByApiKey`, `MemberService.findByApiKey` 추가
- 글 작성 API 의 인증 파라미터를 `apiKey` 하나로 교체 (UUID 는 36자라 `@Size(min = 30, max = 50)`)

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) String apiKey
) {
    Member actor = memberService.findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
    ...
```

- 테스트 : DB 에서 user1 의 apiKey 를 꺼내서 `post("/api/v1/posts?apiKey=" + actorApiKey)` 로 요청

## 문제 상황 정리

- ~~매 요청마다 username/password 를 포함시켜야 한다.~~ → apiKey 를 포함 (apiKey 유출도 문제지만 비밀번호 유출보다는 낫다)
- ~~클라이언트에 username/password 가 저장되어야 한다.~~ → apiKey 를 저장

---

# 16강 : apiKey 라고 탈취가 어려워지는 것은 아니다 (코드 변경 없음)

- 영상 : https://youtu.be/mDzZ14NudX8

해커 입장에서 apiKey 를 훔치는 난이도는 username/password 와 비슷합니다. 다만 **피해 규모가 작아집니다.**
비밀번호는 다른 사이트에도 재사용되는 경우가 많지만, apiKey 는 이 서비스에서만 의미가 있고 재발급으로 무효화할 수 있습니다.

---

# 17강 : apiKey 는 외워서 쓰기 어렵다 (코드 변경 없음)

- 영상 : https://youtu.be/NLKU6LH_K34

## 문제 발생

- 사용자는 username/password 는 외우지만, UUID 형태의 apiKey 는 외울 수 없다.
- 해결책 : **username/password 로 `로그인` 하면 apiKey 를 돌려주는 API** 를 만든다. → 그 전에 회원가입부터 (18강)

---

# 18강 : 회원가입 기능 (테스트 먼저 → 구현)

- 영상 : https://youtu.be/J6gOK4puiHA
- 커밋 : `016: [feat] 회원가입 기능 테스트 케이스 추가 및 구현 (18강)` (강사 태그 `018` + `018-2`)

> 강의는 "테스트 추가(018)" 와 "구현(018-2)" 을 두 커밋으로 나눕니다. 018 만 적용하면 테스트가 실패해서 빌드가 깨지므로,
> 이 저장소에서는 **모든 커밋이 빌드 통과** 하도록 두 단계를 한 커밋으로 합쳤습니다. 복습할 때는 아래 순서대로 따라 해보세요.

## 1단계 (RED) : 테스트부터 작성

빈 컨트롤러 `ApiV1MemberController` (`/api/v1/members`) 만 만들고 테스트를 먼저 작성합니다.

```java
@ActiveProfiles("test")
@SpringBootTest
@AutoConfigureMockMvc
@Transactional
public class ApiV1MemberControllerTest {
    @Test
    @DisplayName("회원가입")
    void t1() throws Exception {
        ResultActions resultActions = mvc.perform(
                post("/api/v1/members")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                { "username": "usernew", "password": "1234", "nickname": "무명" }
                                """)
        ).andDo(print());

        Member member = memberService.findByUsername("usernew").get();

        resultActions
                .andExpect(handler().handlerType(ApiV1MemberController.class))
                .andExpect(handler().methodName("join"))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.resultCode").value("201-1"))
                .andExpect(jsonPath("$.msg").value("%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName())))
                .andExpect(jsonPath("$.data.id").value(member.getId()))
                .andExpect(jsonPath("$.data.name").value(member.getName()));
    }
}
```

이 상태에서 `./gradlew test` → `NoSuchElementException` 으로 실패 (아직 가입 API 가 없으니 usernew 회원이 없음)

## 2단계 (GREEN) : 구현

`MemberDto` : 회원 정보 중 공개해도 되는 것만 (`id`, `createDate`, `modifyDate`, `name`). **password, apiKey 는 절대 넣지 않음.**

```java
public record MemberDto(int id, LocalDateTime createDate, LocalDateTime modifyDate, String name) {
    public MemberDto(Member member) {
        this(member.getId(), member.getCreateDate(), member.getModifyDate(), member.getName());
    }
}
```

컨트롤러

```java
public record MemberJoinReqBody(
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password,
        @NotBlank @Size(min = 2, max = 30) String nickname
) {}

@PostMapping
@Transactional
public RsData<MemberDto> join(@RequestBody @Valid MemberJoinReqBody reqBody) {
    memberService.findByUsername(reqBody.username)
            .ifPresent(_ -> {                       // Java 22+ 이름 없는 변수 `_`
                throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
            });

    Member member = memberService.join(reqBody.username(), reqBody.password(), reqBody.nickname());

    return new RsData<>(
            "201-1",
            "%s님 환영합니다. 회원가입이 완료되었습니다.".formatted(member.getName()),
            new MemberDto(member)
    );
}
```

- 아이디 중복이면 `409 Conflict` (`409-1`)

---

# 19강 : username 중복 체크를 컨트롤러 → 서비스로 이동

- 영상 : https://youtu.be/Tn60irEELfc
- 커밋 : `017: [refactor] username 중복 체크 로직을 컨트롤러에서 서비스로 이동 (19강)` (강사 태그 `019`)

## 한 일

"아이디는 중복될 수 없다" 는 **비즈니스 규칙** 이므로 서비스에 있어야 합니다.
컨트롤러에만 있으면 `BaseInitData` 처럼 서비스를 직접 호출하는 곳에서는 중복 체크가 빠집니다.

```java
// MemberService
public Member join(String username, String password, String nickname) {
    findByUsername(username)
            .ifPresent(_ -> {
                throw new ServiceException("409-1", "이미 존재하는 아이디입니다.");
            });

    Member member = new Member(username, password, nickname);
    return memberRepository.save(member);
}
```

- 컨트롤러는 `memberService.join(...)` 만 호출. 테스트는 그대로 통과 → 리팩터링이 동작을 바꾸지 않았음을 확인.

---

# 20강 : 로그인 기능 (테스트 먼저 → 구현)

- 영상 : https://youtu.be/PDlci1-dK04
- 커밋 : `018: [feat] 로그인 기능 테스트 케이스 추가 및 구현 (20강)` (강사 태그 `020` + `020-2`)

> 18강과 같은 이유로 테스트 커밋과 구현 커밋을 하나로 합쳤습니다.

## 1단계 (RED) : 로그인 테스트

```java
@Test
@DisplayName("로그인")
void t2() throws Exception {
    ResultActions resultActions = mvc.perform(
            post("/api/v1/members/login")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content("""
                            { "username": "user1", "password": "1234" }
                            """)
    ).andDo(print());

    Member member = memberService.findByUsername("user1").get();

    resultActions
            .andExpect(handler().methodName("login"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.resultCode").value("200-1"))
            .andExpect(jsonPath("$.msg").value("%s님 환영합니다.".formatted(member.getName())))
            .andExpect(jsonPath("$.data.item.id").value(member.getId()))
            .andExpect(jsonPath("$.data.item.name").value(member.getName()))
            .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()));   // 핵심 : 로그인하면 apiKey 를 받는다
}
```

## 2단계 (GREEN) : 구현

```java
public record MemberLoginReqBody(
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password
) {}

public record MemberLoginResBody(MemberDto item, String apiKey) {}

@PostMapping("/login")
@Transactional(readOnly = true)
public RsData<MemberLoginResBody> login(@RequestBody @Valid MemberLoginReqBody reqBody) {
    Member member = memberService.findByUsername(reqBody.username())
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));

    if (!member.getPassword().equals(reqBody.password()))
        throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");

    return new RsData<>(
            "200-1",
            "%s님 환영합니다.".formatted(member.getName()),
            new MemberLoginResBody(new MemberDto(member), member.getApiKey())
    );
}
```

- 이제 흐름 : **로그인(username/password) → apiKey 발급 → 이후 요청에는 apiKey 만 사용** (17강 문제 해결)
- 응답 예

```json
{
  "resultCode": "200-1",
  "msg": "유저1님 환영합니다.",
  "data": {
    "item": { "id": 3, "createDate": "...", "modifyDate": "...", "name": "유저1" },
    "apiKey": "6f1c...-...."
  }
}
```

---

# 21강 : Postman 컬렉션 변수 `apiKey` 사용 (코드 변경 없음)

- 영상 : https://youtu.be/FSsJq1C3mhs
- 커밋 : `019: [docs] Postman 컬렉션 변수 apiKey 설정 방법 정리 (21~22강)`

## 한 일 (Postman)

1. 컬렉션(`p-14181-2`) → `Variables` 탭에서 변수 `apiKey` 추가
2. 모든 요청의 URL 에 `?apiKey={{apiKey}}` 추가 (예 : `{{baseURL}}/api/v1/posts?apiKey={{apiKey}}`)
3. `로그인` 요청을 보내서 응답의 `data.apiKey` 값을 복사 → 컬렉션 변수 `apiKey` 의 값에 붙여넣기

- 한계 : 다른 회원으로 바꾸려면 로그인 후 얻은 apiKey 를 **매번 손으로** 컬렉션 변수에 복사해야 한다.

---

# 22강 : 로그인 성공 시 `apiKey` 컬렉션 변수 자동 갱신 (코드 변경 없음)

- 영상 : https://youtu.be/N7x2iBGPOgU

`로그인` 요청 → `Scripts` 탭 → **Post-response** 에 아래 스크립트를 넣습니다.

```js
// ✅ 200(OK)이 아니면 바로 종료(early return)
if (pm.response.code !== 200) {
  console.log(`응답 코드가 200이 아님: ${pm.response.code}`);
  return;
}

// ✅ 200일 때만 apiKey 추출
const apiKey = pm.response.json()?.data?.apiKey;

if (!apiKey) {
  console.warn("apiKey가 응답에 없습니다.");
  return;
}

// ✅ 컬렉션 변수 저장
pm.collectionVariables.set("apiKey", apiKey);
console.log(`apiKey 교체 : ${apiKey}`);
```

- 이제 `로그인` 요청만 보내면 `{{apiKey}}` 가 자동으로 그 회원의 키로 바뀝니다.
- 확인 : Postman 하단 `Console` 에서 `apiKey 교체 : ...` 로그

---

# 23강 : 인증정보는 헤더의 `Authorization` 에 담는다

- 영상 : https://youtu.be/EPhLjqrhjAI
- 커밋 : `020: [feat] 글 작성 시 apiKey를 Authorization 헤더로 전달 (23강)` (강사 태그 `023`)

## 개념

- **HTTP 헤더는 일종의 해시맵** : `이름: 값` 쌍. 이름은 대소문자 구분 없음(RFC), 같은 이름이 여러 개일 수도 있음. 요청/응답 모두에 존재.
- 헤더에 담기는 것들
  - 인증 : `Authorization`, `Cookie`, `X-API-Key`
  - 콘텐츠 : `Content-Type`, `Content-Length`
  - 캐싱 : `Cache-Control`, `ETag`
  - 요청 정보 : `User-Agent`, `Accept`
  - CORS : `Access-Control-Allow-Origin` ...
- 관례적으로 API 인증정보는 **`Authorization: Bearer {토큰}`** 형식으로 보냅니다.
  - **Bearer = 소지자.** 이 토큰을 가진 사람이면 누구든 접근 가능하다는 뜻 (현금처럼).
  - 쿼리스트링(`?apiKey=...`)은 서버 로그, 브라우저 히스토리 등에 URL 째로 남기 쉬워서 인증정보를 두기에 좋지 않습니다.
- `@RequestHeader("Authorization") String authorization` : 헤더 값을 컨트롤러 파라미터로 받음
  - `required = false`, `defaultValue = "..."` 옵션 가능

## 한 일

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) @RequestHeader("Authorization") String authorization
) {
    String apiKey = authorization.replace("Bearer ", "");   // "Bearer xxxx" → "xxxx"
    Member actor = memberService.findByApiKey(apiKey)
            .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));
    ...
```

테스트는 쿼리 파라미터 대신 헤더로 보냅니다.

```java
post("/api/v1/posts")
        .header("Authorization", "Bearer " + actorApiKey)
```

- 제목 누락(t7) / 내용 누락(t8) / 잘못된 JSON(t9) 테스트에도 헤더를 추가했습니다.
  인증은 정상인 요청에서 **검증하려는 오류 하나만** 발생하도록 만들기 위해서입니다.
  (`@RequestHeader` 는 기본이 필수(`required = true`)라 헤더가 없으면 `MissingRequestHeaderException` 이 날 수 있음)

---

# 24강 : Postman 에서 Authorization 은 `Authorization` 탭에서 설정 (코드 변경 없음)

- 영상 : https://youtu.be/cGmOeRj_d3k
- 커밋 : `022: [docs] Postman Authorization 탭 Bearer Token 설정 방법 정리 (24강)`

## 한 일 (Postman)

1. 23강에서 `Headers` 탭에 직접 넣었던 `Authorization` 값을 **제거**
2. 컬렉션(`p-14181-2`) → `Authorization` 탭 → Auth Type : **`Bearer Token`**
3. `Token` 입력란에 `{{apiKey}}`
4. 각 요청은 Auth Type 을 `Inherit auth from parent` 로 두면 컬렉션 설정을 물려받음
   → 모든 요청에 자동으로 `Authorization: Bearer {{apiKey}}` 헤더가 붙습니다.
5. 21강에서 URL 에 붙였던 `?apiKey={{apiKey}}` 도 이제 필요 없으므로 제거

결과적으로 Postman 사용 흐름은 다음과 같습니다.

```
[로그인] POST /api/v1/members/login {username, password}
   └─ Post-response 스크립트가 data.apiKey → 컬렉션 변수 apiKey 저장
[글 작성] POST /api/v1/posts {title, content}
   └─ 컬렉션 Authorization(Bearer {{apiKey}}) 이 헤더에 자동 첨부
```

---

# 1 ~ 24강 정리 : 지금까지의 인증 구조

| 단계 | 요청에 담는 인증정보 | 문제점 / 개선 |
|---|---|---|
| 5강 | 없음 (작성자 user1 고정) | 누가 썼는지 알 수 없음 |
| 9강 | `?username=` | 사칭 가능 |
| 10강 | `?username=&password=` | 매 요청 비밀번호 전송, 클라이언트에 비밀번호 저장, 오류 형식 불일치 |
| 11강 | (오류 통일) | `ServiceException` + `@RestControllerAdvice` |
| 15강 | `?apiKey=` | 비밀번호 대신 키. 단, 키는 외우기 어려움 |
| 20강 | 로그인 → apiKey 발급 | 사용자는 username/password 만 기억하면 됨 |
| 23강 | `Authorization: Bearer {apiKey}` 헤더 | 표준 방식. URL 에 인증정보가 남지 않음 |

남은 숙제 (25강 이후) : 다른 API(수정/삭제/댓글)에도 인증 적용, 권한(인가) 체크, 반복되는 인증 코드 정리 등.

## 실행 / 확인 방법

```bash
./gradlew build          # 컴파일 + 전체 테스트
./gradlew bootRun        # http://localhost:8080
```

- Swagger : http://localhost:8080/swagger-ui/index.html
- H2 콘솔 : http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, user `sa`)
- 샘플 회원 : `system`, `admin`, `user1`, `user2`, `user3` (비밀번호 모두 `1234`)

```bash
# 로그인해서 apiKey 받기
curl -s -X POST localhost:8080/api/v1/members/login -H 'Content-Type: application/json' -d '{"username":"user1","password":"1234"}'
# 받은 apiKey 로 글 작성
curl -s -X POST localhost:8080/api/v1/posts -H 'Content-Type: application/json' -H 'Authorization: Bearer <apiKey>' -d '{"title":"제목","content":"내용"}'
```
