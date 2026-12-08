# p-14181-2 : 스프링부트 REST API 인증/인가 (1부 API KEY, 1강 ~ 24강)

강의를 따라 진행한 과정을 복습용으로 순서대로 기록한 노트입니다.

- 강의 문서 : https://www.slog.gg/p/14181
- 재생목록 : https://www.youtube.com/playlist?list=PLE0hRBClSk5K5O9pugTgH4qaKRZZNjLql
- 기반 프로젝트 : https://slog.gg/p/14172 의 68강 시점. 코드는 https://github.com/jhs512/p-14172-2 의 `068` 태그입니다.
- 강사 저장소 : https://github.com/jhs512/p-14181-2. 태그 `001`, `002`, `004` 등이 강의별 커밋입니다.

## 복습하는 방법

- 커밋 메시지는 `NNN: [type] 설명 (N강)` 형식입니다. `NNN` 은 이 저장소의 커밋 순번이고 강의 번호와 다릅니다.
- 각 강의 섹션의 "커밋" 줄에 이 저장소의 커밋과 강사 태그를 함께 적었습니다.
- 각 단계의 코드를 보려면 `git log --oneline` 으로 커밋을 찾고 `git show <커밋>` 으로 변경 내용을 봅니다.
- 모든 커밋에서 `./gradlew build` 가 테스트까지 통과합니다.

## 전체 흐름 한눈에 보기

1부의 목표는 인증, 즉 요청을 보낸 사람이 누구인지 서버가 알게 하는 것입니다. 인증 방법은 다음 순서로 바뀝니다.

1. 인증하려면 회원이 있어야 한다. 회원 엔티티와 샘플 회원을 만든다. (4강)
2. 글과 댓글에 작성자를 연결한다. (5 ~ 8강)
3. 글 작성 시 `username` 을 받아서 작성자로 쓴다. 다른 회원을 사칭할 수 있다. (9강)
4. `password` 도 받아서 사칭을 막는다. 대신 요청마다 비밀번호를 보내야 한다. (10강)
5. `ServiceException` 과 `GlobalExceptionHandler` 로 오류 응답 형식을 통일한다. (11 ~ 12강)
6. `username/password` 대신 `apiKey` 로 인증한다. (14 ~ 17강)
7. 회원가입과 로그인 API 를 만든다. 로그인하면 `apiKey` 를 발급한다. (18 ~ 20강)
8. Postman 에서 `apiKey` 를 컬렉션 변수로 관리한다. (21 ~ 22강)
9. `apiKey` 를 쿼리 파라미터가 아니라 `Authorization: Bearer {apiKey}` 헤더로 보낸다. (23 ~ 24강)

---

# 1강 : 프로젝트 세팅

- 영상 : https://youtu.be/V5-ar0q1hho
- 커밋 : `001: [feat] 개발 환경 세팅 및 프로젝트 생성`

## 한 일

IntelliJ 나 https://start.spring.io 에서 Spring Boot 프로젝트를 생성합니다.

- JDK 25. 배포판은 상관없습니다.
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

REST API 강의 68강까지 만든 글/댓글 프로젝트를 가져와서 시작점으로 씁니다.
원격 저장소의 태그를 임시 브랜치에 병합하고, 충돌을 해결한 뒤, `--squash` 로 main 에 합칩니다.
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

## 가져온 프로젝트 구조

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
    ├── globalExceptionHandler           예외를 RsData 응답으로 변환
    ├── initData/BaseInitData            샘플 글 3개, 댓글 5개 생성
    ├── jpa/entity/BaseEntity            id, createDate, modifyDate 공통 필드
    ├── rsData/RsData                    공통 응답 포맷 (resultCode, msg, data)
    ├── springDoc/SpringDocConfig        Swagger UI (/swagger-ui/index.html)
    └── webMvc/WebMvcConfig
```

- 추가 의존성 : JPA, Validation, H2, h2console, springdoc-openapi
- `application.yaml` 은 `dev` 프로필을 기본으로 켭니다.
- `application-dev.yaml` 은 파일 DB `./db_dev` 를, `application-test.yaml` 은 메모리 DB `jdbc:h2:mem:db_test` 를 씁니다.
- `RsData` 의 `resultCode` 가 `"201-1"` 이면 앞부분 `201` 이 HTTP 상태코드가 됩니다. `ResponseAspect` 가 그 값을 HTTP 응답에 넣습니다.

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

강사 코드에서 바로 시작하려면 강사 저장소를 clone 하고 `git checkout 002` 를 실행합니다. 그다음 `.git` 을 지우고 새로 init 합니다.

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

인증과 인가를 하려면 로그인이 먼저 필요합니다. 로그인하려면 회원가입이 필요하고, 회원가입에는 회원 테이블이 필요합니다. 그래서 `Member` 엔티티부터 만듭니다.

## 한 일

- `domain/member/member/entity/Member` : `username`, `password`, `nickname`. `id`, `createDate`, `modifyDate` 는 `BaseEntity` 에서 상속받습니다.
- `MemberRepository extends JpaRepository<Member, Integer>`
- `MemberService` : `count()`, `join(username, password, nickname)`
- `BaseInitData` 를 메서드 세 개로 나눕니다. `work1` 은 회원을, `work2` 는 글과 댓글을 만들고, `work3` 은 아직 비어 있습니다.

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

- `@Transactional` 은 프록시를 거친 호출에만 적용됩니다. 그래서 `@Lazy` 로 주입받은 자기 자신의 프록시 `self` 를 통해 `self.work1()` 로 호출합니다.
- 주의 : 아직 회원가입 시 `username` 중복 체크를 하지 않습니다. 18강과 19강에서 추가합니다.

---

# 5강 : 글과 댓글에 작성자 연결

- 영상 : https://youtu.be/XZQKYqMLrGU
- 커밋 : `004: [feat] 글과 댓글 작성 시 작성자 지정 (5강)` (강사 태그 `005`)

## 한 일

- `Post`, `PostComment` 에 작성자 연관관계를 추가하고, 처음부터 `@ManyToOne(fetch = LAZY)` 로 선언합니다.
  `@ManyToOne` 의 기본값은 EAGER 라서, 글을 조회할 때마다 작성자 회원을 조회하는 쿼리도 함께 나갑니다.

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
- `MemberRepository.findByUsername(String)` 추가. 반환 타입은 `Optional<Member>` 이고, 스프링 데이터 JPA 가 메서드 이름으로 쿼리를 만듭니다.
- 샘플 데이터 : 글 1, 2 는 user1, 글 3 은 user2 가 작성. 댓글은 user1, user2, user3 이 나눠서 작성.
- 컨트롤러는 글과 댓글을 만들 때 작성자를 user1 로 고정합니다. 아직 누가 요청했는지 알 방법이 없기 때문입니다.

```java
Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정
Post post = postService.write(actor, reqBody.title, reqBody.content);
```

> 팁 : 스키마가 바뀌었으므로 로컬 `db_dev.mv.db` 에 예전 데이터가 남아 있으면 작성자가 `null` 인 글이 있을 수 있습니다.
> 그러면 서버를 끄고 `db_dev.mv.db` 를 지운 뒤 다시 실행하세요.

---

# 6강 : 글/댓글 DTO 에 authorId, authorName, postId 추가

- 영상 : https://youtu.be/A83XUt-haxM
- 커밋
  - `005: [feat] PostDto에 authorId, authorName 필드 추가 (6강)` (강사 태그 `006`)
  - `006: [feat] PostCommentDto에 authorId, authorName, postId 필드 추가 (6강)` (강사 태그 `006-2`)

## 한 일 (1) PostDto

- `Member.getName()` 추가. 지금은 `nickname` 을 그대로 반환합니다. 화면에 보일 이름을 `nickname` 필드와 분리해 둔 것입니다.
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

- `PostCommentDto` 에 `authorId`, `authorName`, `postId` 추가. `postId` 로 어느 글의 댓글인지 알 수 있습니다.

```java
postComment.getAuthor().getId(),
postComment.getAuthor().getName(),
postComment.getPost().getId(),
```

## Postman 컬렉션

강의 문서의 Postman Collection 을 Import 합니다. 주소는 https://www.slog.gg/p/14181/raw/1 입니다.
컬렉션 변수 `baseURL` 의 값은 `http://localhost:8080` 입니다. 로그인과 apiKey 관련 요청은 20강부터 씁니다.

---

# 7강 : DTO 스펙이 바뀌면 테스트에도 반영

- 영상 : https://youtu.be/B4llOdqnQBY
- 커밋 : `007: [test] 글/댓글 DTO 변경사항을 테스트에 반영 (7강)` (강사 태그 `007`)

## 한 일

6강에서 DTO 에 필드를 추가했으므로, `MockMvc` 와 `jsonPath` 로 작성한 컨트롤러 테스트에서도 새 필드를 검증합니다.

```java
.andExpect(jsonPath("$.data.authorId").value(post.getAuthor().getId()))
.andExpect(jsonPath("$.data.authorName").value(post.getAuthor().getName()))
// 댓글은 추가로
.andExpect(jsonPath("$.data.postId").value(postComment.getPost().getId()))
```

- 다건 조회는 `"$[%d].authorId".formatted(i)` 처럼 인덱스로 검증합니다.
- 테스트 실행 : `./gradlew test`. 테스트는 `test` 프로필로 메모리 DB 를 씁니다.

---

# 8강 : DTO 에는 필요한 데이터만 담는다 (코드 변경 없음)

- 영상 : https://youtu.be/gq94Fi0mUew

엔티티를 통째로 응답하거나 DTO 안에 연관 엔티티 `author`, `post` 를 객체째로 넣으면 필요 없는 정보까지 노출됩니다.
JSON 도 커지고, LAZY 로딩과 순환참조 문제도 생깁니다.
그래서 최소공개원칙에 따라 `authorId`, `authorName`, `postId` 처럼 필요한 값만 중첩 없이 담습니다.

4번 댓글의 적당한 예 :

```json
{ "id": 4, "createDate": "...", "modifyDate": "...",
  "authorId": 5, "authorName": "유저3", "postId": 2, "content": "댓글 2-1" }
```

과한 예는 `"author": { id, createDate, modifyDate, name }` 나 `"post": { ..., "author": { ... } }` 처럼 중첩 객체를 통째로 넣은 것입니다.

---

# 9강 : 글 작성 시 username 파라미터로 작성자 지정

- 영상 : https://youtu.be/8Bht_HaQBrw
- 커밋
  - `008: [feat] 글 작성 시 username 파라미터를 입력받아 작성자로 사용 (9강)` (강사 태그 `009`)
  - `009: [feat] ConstraintViolationException 예외 응답 처리 (9강)` (강사 태그 `009-2`)

## 한 일 (1) username 파라미터

서버에 요청자를 알려주는 가장 단순한 방법은 요청에 `username` 을 같이 보내는 것입니다. 이 `username` 이 신분증 역할을 합니다.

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
- `@Valid` 는 `@RequestBody` 객체를 검증하고, 클래스에 붙인 `@Validated` 는 단순 파라미터를 검증합니다. 검증에 실패하면 던지는 예외가 다릅니다.
  - `@RequestBody @Valid` 실패 : `MethodArgumentNotValidException`
  - 메서드 파라미터 검증 실패 : `ConstraintViolationException`. 다음 절에서 처리합니다.

## 한 일 (2) ConstraintViolationException 응답 처리

`username` 없이 요청하면 `ConstraintViolationException` 이 발생하고, 처리하지 않으면 서버가 500 을 응답합니다.
`GlobalExceptionHandler` 에서 이 예외를 400 응답으로 바꿉니다. 메시지는 기존 `MethodArgumentNotValidException` 처리와 같은 `필드-코드-메시지` 형식입니다.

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

## 남은 문제

- 사칭이 가능하다. user2 가 `?username=user1` 을 보내면 user1 로 글을 쓸 수 있다.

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

## 남은 문제

- ~~사칭이 가능하다.~~ 해결. 비밀번호까지 알아야 하므로 사칭이 어렵다.
- 오류 응답 형식이 통일되지 않는다.
  - username 이 틀리면 `NoSuchElementException` 이 발생하고 `404-1 해당 데이터가 존재하지 않습니다.` 를 응답한다.
  - password 가 틀리면 `IllegalArgumentException` 이 발생하는데, 처리하는 핸들러가 없어서 500 을 응답한다.
- 요청마다 username/password 를 포함해야 한다.
- 클라이언트(스마트폰, 웹브라우저)가 username/password 를 저장해야 한다.

---

# 11강 : 오류 메시지 통일 (ServiceException)

- 영상 : https://youtu.be/_qejWm7bw9w
- 커밋
  - `011: [feat] resultCode와 msg를 담는 ServiceException 도입 (11강)` (강사 태그 `011`)
  - `012: [feat] GlobalExceptionHandler에 ServiceException 처리 추가 (11강)` (강사 태그 `011-2`)
  - `013: [refactor] HttpServletResponse로 응답코드 직접 설정 (11강)` (강사 태그 `011-3`)

## 한 일 (1) ServiceException

실패할 때 resultCode 와 메시지를 함께 담아 던지는 예외 `ServiceException` 을 만듭니다.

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

컨트롤러는 인증 실패를 뜻하는 `401` 계열 resultCode 를 씁니다.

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

응답 본문은 `{"resultCode":"401-1","msg":"존재하지 않는 회원입니다."}` 형식으로 통일되었습니다.
하지만 HTTP 상태코드가 항상 400 이라서 resultCode 의 401 과 맞지 않습니다.

## 한 일 (3) HttpServletResponse 로 HTTP 상태코드를 직접 설정

- `@ControllerAdvice` 를 `@RestControllerAdvice` 로 바꿉니다. `@RestControllerAdvice` 는 `@ControllerAdvice` 에 `@ResponseBody` 를 더한 것이라서, `ResponseEntity` 없이 `RsData` 를 반환해도 JSON 으로 응답합니다.
- HTTP 상태코드는 `RsData.statusCode()` 값, 즉 resultCode 앞부분으로 직접 설정합니다.

```java
@ExceptionHandler(ServiceException.class)
public RsData<Void> handle(ServiceException ex, HttpServletResponse response) {
    RsData<Void> rsData = ex.getRsData();
    response.setStatus(rsData.statusCode());   // "401-1" → 401
    return rsData;
}
```

## 남은 문제

- ~~사칭이 가능하다.~~
- ~~오류 응답 형식이 통일되지 않는다.~~ 해결. `ServiceException` 으로 통일했다.
- 요청마다 username/password 를 포함해야 한다.
- 클라이언트(스마트폰, 웹브라우저)가 username/password 를 저장해야 한다.

---

# 12강 : ServiceException 을 따로 만든 이유 (코드 변경 없음)

- 영상 : https://youtu.be/vq_dk9mt3Sw

`IllegalArgumentException` 같은 기존 예외는 메시지만 담습니다.
`ServiceException` 은 resultCode 도 담기 때문에, 예외 하나를 HTTP 상태코드와 세부 결과코드와 메시지를 갖춘 `RsData` 응답으로 바꿀 수 있습니다.
예를 들어 같은 401 이라도 `401-1` 은 존재하지 않는 회원, `401-2` 는 비밀번호 불일치로 나눌 수 있습니다.

---

# 13강 : 지금까지 총정리 (코드 변경 없음)

- 영상 : https://youtu.be/bVMXkHafkTA

- 사용자에게 글을 쓸 때마다 username/password 를 입력하라고 할 수는 없다.
  - 로그인에 성공하면 사용자를 구분할 수 있는 정보를 클라이언트에 저장해 두고, 이후 모든 API 호출에 포함시켜야 한다.
- 스프링부트 서버는 이전 요청을 기억하지 않는다. 강의는 이것을 금붕어에 비유한다. 그래서 서버 스스로는 요청자를 구분하지 못한다.
- 그래서 모든 요청에 요청자 정보가 있어야 한다. 이 정보를 인증정보라 하고, 강의에서는 신분증이라고 부른다. 지금 인증정보는 username/password 다.
- 하지만 요청마다 username/password 가 네트워크로 오가고 앱이 그 값을 저장하는 구조는 보안상 위험하다.
- 해결 방향 : 인증정보로 username/password 대신 apiKey 를 쓴다.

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

- `apiKey` 는 회원마다 다른 UUID 문자열이라 추측하기 어렵습니다. 서버는 이 값 하나로 회원을 식별합니다.
- `@Column(unique = true)` 는 DB 에 유니크 제약조건을 만듭니다. 같은 username 이나 apiKey 를 가진 회원은 둘이 될 수 없습니다.

> 팁 : 예전 `db_dev.mv.db` 가 남아 있으면 `ddl-auto: update` 는 컬럼만 추가하고, 기존 회원의 apiKey 는 `null` 로 남습니다.
> 서버를 끄고 `db_dev.mv.db` 를 지운 뒤 다시 실행하세요.

---

# 15강 : 글 작성 시 username/password 대신 apiKey 로 인증

- 영상 : https://youtu.be/lJZqDIX7c5w
- 커밋 : `015: [feat] 글 작성 시 username/password 대신 apiKey로 인증 (15강)` (강사 태그 `015`)

## 한 일

- `MemberRepository.findByApiKey`, `MemberService.findByApiKey` 추가
- 글 작성 API 의 인증 파라미터를 `apiKey` 하나로 바꿉니다. UUID 는 36자이므로 `@Size(min = 30, max = 50)` 로 검증합니다.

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

## 남은 문제

- ~~요청마다 username/password 를 포함해야 한다.~~ 해결. 대신 apiKey 를 포함한다. apiKey 가 유출돼도 비밀번호 유출보다는 피해가 작다.
- ~~클라이언트(스마트폰, 웹브라우저)가 username/password 를 저장해야 한다.~~ 해결. 대신 apiKey 를 저장한다.

---

# 16강 : apiKey 라고 탈취가 어려워지는 것은 아니다 (코드 변경 없음)

- 영상 : https://youtu.be/mDzZ14NudX8

해커가 apiKey 를 훔치는 난이도는 username/password 를 훔치는 난이도와 비슷합니다. 차이는 피해 규모입니다.
사람들은 같은 비밀번호를 다른 사이트에서도 쓰는 경우가 많습니다. apiKey 는 이 서비스에서만 쓰이고, 새로 발급하면 이전 키를 무효로 만들 수 있습니다.

---

# 17강 : apiKey 는 외워서 쓰기 어렵다 (코드 변경 없음)

- 영상 : https://youtu.be/NLKU6LH_K34

## 남은 문제

- 사용자는 username/password 는 외우지만, UUID 형태의 apiKey 는 외울 수 없다.
- 해결책 : username/password 로 로그인하면 apiKey 를 반환하는 API 를 만든다. 그 전에 18강에서 회원가입부터 만든다.

---

# 18강 : 회원가입 기능, 테스트를 먼저 쓰고 구현

- 영상 : https://youtu.be/J6gOK4puiHA
- 커밋 : `016: [feat] 회원가입 기능 테스트 케이스 추가 및 구현 (18강)` (강사 태그 `018` + `018-2`)

> 강의는 테스트 추가(태그 `018`)와 구현(태그 `018-2`)을 두 커밋으로 나눕니다. `018` 만 적용하면 테스트가 실패해서 빌드가 깨집니다.
> 이 저장소는 모든 커밋에서 빌드가 통과하도록 두 단계를 한 커밋으로 합쳤습니다. 복습할 때는 아래 1단계와 2단계를 순서대로 따라 하세요.

## 1단계 (RED) : 테스트부터 작성

`/api/v1/members` 를 담당하는 빈 컨트롤러 `ApiV1MemberController` 만 만들고 테스트를 먼저 작성합니다.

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

이 상태에서 `./gradlew test` 를 실행하면 `NoSuchElementException` 으로 실패합니다. 가입 API 가 없어서 usernew 회원이 만들어지지 않았기 때문입니다.

## 2단계 (GREEN) : 구현

`MemberDto` 에는 공개해도 되는 `id`, `createDate`, `modifyDate`, `name` 만 담습니다. password 와 apiKey 는 넣지 않습니다.

```java
public record MemberDto(int id, LocalDateTime createDate, LocalDateTime modifyDate, String name) {
    public MemberDto(Member member) {
        this(member.getId(), member.getCreateDate(), member.getModifyDate(), member.getName());
    }
}
```

컨트롤러 :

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

- username 이 이미 있으면 `409-1` 로 응답합니다. HTTP 상태코드는 409 Conflict 입니다.

---

# 19강 : username 중복 체크를 컨트롤러에서 서비스로 이동

- 영상 : https://youtu.be/Tn60irEELfc
- 커밋 : `017: [refactor] username 중복 체크 로직을 컨트롤러에서 서비스로 이동 (19강)` (강사 태그 `019`)

## 한 일

username 이 중복될 수 없다는 것은 비즈니스 규칙이므로 서비스에 둡니다.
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

- 컨트롤러는 `memberService.join(...)` 만 호출합니다. 테스트를 고치지 않아도 통과하므로, 이 리팩터링이 동작을 바꾸지 않았다는 것을 확인할 수 있습니다.

---

# 20강 : 로그인 기능, 테스트를 먼저 쓰고 구현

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

- 이제 사용자는 username/password 로 로그인해서 apiKey 를 받고, 이후 요청에는 apiKey 만 보냅니다. 17강의 문제가 해결됩니다.
- 응답 예 :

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

1. 컬렉션 `p-14181-2` 의 `Variables` 탭에서 변수 `apiKey` 를 추가합니다.
2. 모든 요청의 URL 에 `?apiKey={{apiKey}}` 를 붙입니다. 예 : `{{baseURL}}/api/v1/posts?apiKey={{apiKey}}`
3. `로그인` 요청을 보내고, 응답의 `data.apiKey` 값을 복사해서 컬렉션 변수 `apiKey` 에 붙여넣습니다.

- 한계 : 다른 회원으로 바꿀 때마다 로그인해서 얻은 apiKey 를 직접 복사해 넣어야 한다.

---

# 22강 : 로그인 성공 시 `apiKey` 컬렉션 변수 자동 갱신 (코드 변경 없음)

- 영상 : https://youtu.be/N7x2iBGPOgU

`로그인` 요청의 `Scripts` 탭에서 `Post-response` 에 아래 스크립트를 넣습니다.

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
- 확인 : Postman 하단 `Console` 에 `apiKey 교체 : ...` 로그가 찍힙니다.

---

# 23강 : 인증정보는 헤더의 `Authorization` 에 담는다

- 영상 : https://youtu.be/EPhLjqrhjAI
- 커밋 : `020: [feat] 글 작성 시 apiKey를 Authorization 헤더로 전달 (23강)` (강사 태그 `023`)

## 개념

- HTTP 헤더는 `이름: 값` 쌍의 모음이라 해시맵과 비슷합니다. RFC 에 따라 이름은 대소문자를 구분하지 않고, 같은 이름이 여러 번 나올 수 있습니다. 요청과 응답 모두 헤더를 가집니다.
- 헤더에 담기는 정보의 예 :
  - 인증 : `Authorization`, `Cookie`, `X-API-Key`
  - 콘텐츠 : `Content-Type`, `Content-Length`
  - 캐싱 : `Cache-Control`, `ETag`
  - 요청 정보 : `User-Agent`, `Accept`
  - CORS : `Access-Control-Allow-Origin`
- API 인증정보는 관례적으로 `Authorization: Bearer {토큰}` 형식으로 보냅니다.
  - Bearer 는 소지자라는 뜻입니다. 이 토큰을 가진 사람이면 누구든 접근할 수 있습니다. 강의는 현금에 비유합니다.
  - `?apiKey=...` 같은 쿼리스트링은 URL 의 일부라서 서버 로그와 브라우저 히스토리에 남습니다. 그래서 인증정보를 두기에 좋지 않습니다.
- `@RequestHeader("Authorization") String authorization` 은 헤더 값을 컨트롤러 파라미터로 받습니다.
  - `required = false` 와 `defaultValue = "..."` 옵션을 쓸 수 있습니다.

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

- 제목 누락 t7, 내용 누락 t8, 잘못된 JSON t9 테스트에도 헤더를 추가했습니다.
  인증은 정상인 요청에서 검증하려는 오류 하나만 발생하게 하려는 것입니다.
  `@RequestHeader` 는 기본값이 `required = true` 라서, 헤더가 없으면 `MissingRequestHeaderException` 이 발생할 수 있습니다.

---

# 24강 : Postman 에서 Authorization 은 `Authorization` 탭에서 설정 (코드 변경 없음)

- 영상 : https://youtu.be/cGmOeRj_d3k
- 커밋 : `022: [docs] Postman Authorization 탭 Bearer Token 설정 방법 정리 (24강)`

## 한 일 (Postman)

1. 23강에서 `Headers` 탭에 직접 넣었던 `Authorization` 값을 지웁니다.
2. 컬렉션 `p-14181-2` 의 `Authorization` 탭에서 Auth Type 을 `Bearer Token` 으로 고릅니다.
3. `Token` 입력란에 `{{apiKey}}` 를 넣습니다.
4. 각 요청의 Auth Type 을 `Inherit auth from parent` 로 두면 컬렉션 설정을 물려받습니다.
   그러면 모든 요청에 `Authorization: Bearer {{apiKey}}` 헤더가 붙습니다.
5. 21강에서 URL 에 붙였던 `?apiKey={{apiKey}}` 는 더 이상 필요 없으므로 지웁니다.

Postman 사용 흐름은 다음과 같습니다.

```
[로그인] POST /api/v1/members/login {username, password}
   └─ Post-response 스크립트가 data.apiKey 를 컬렉션 변수 apiKey 에 저장
[글 작성] POST /api/v1/posts {title, content}
   └─ 컬렉션의 Authorization 설정이 Bearer {{apiKey}} 헤더를 붙임
```

---

# 1 ~ 24강 정리 : 지금까지의 인증 구조

| 단계 | 요청에 담는 인증정보 | 문제점 / 개선 |
|---|---|---|
| 5강 | 없음 (작성자 user1 고정) | 누가 썼는지 알 수 없음 |
| 9강 | `?username=` | 사칭 가능 |
| 10강 | `?username=&password=` | 매 요청 비밀번호 전송, 클라이언트에 비밀번호 저장, 오류 형식 불일치 |
| 11강 | 변화 없음 | `ServiceException` + `@RestControllerAdvice` |
| 15강 | `?apiKey=` | 비밀번호 대신 키를 보냄. 키는 외우기 어려움 |
| 20강 | 로그인하면 apiKey 발급 | 사용자는 username/password 만 기억하면 됨 |
| 23강 | `Authorization: Bearer {apiKey}` 헤더 | 관례적인 방식. URL 에 인증정보가 남지 않음 |

강의 문서의 이후 순서 : 1부는 40강까지 apiKey 방식을 이어갑니다. 2부(41 ~ 59강)는 HTTP ONLY 쿠키, 3부(60 ~ 89강)는 Access Token(JWT), 4부(90 ~ 132강)는 스프링 시큐리티를 다룹니다.

## 실행 / 확인 방법

```bash
./gradlew build          # 컴파일 + 전체 테스트
./gradlew bootRun        # http://localhost:8080
```

- Swagger : http://localhost:8080/swagger-ui/index.html
- H2 콘솔 : http://localhost:8080/h2-console. JDBC URL 은 `jdbc:h2:./db_dev`, 사용자는 `sa` 입니다.
- 샘플 회원 : `system`, `admin`, `user1`, `user2`, `user3`. 비밀번호는 모두 `1234` 입니다.

```bash
# 로그인해서 apiKey 받기
curl -s -X POST localhost:8080/api/v1/members/login -H 'Content-Type: application/json' -d '{"username":"user1","password":"1234"}'
# 받은 apiKey 로 글 작성
curl -s -X POST localhost:8080/api/v1/posts -H 'Content-Type: application/json' -H 'Authorization: Bearer <apiKey>' -d '{"title":"제목","content":"내용"}'
```
