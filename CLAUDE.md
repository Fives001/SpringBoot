# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this project is

A small Spring Boot 3 learning/practice project (`springBootPackage002`, package
`com.springboot.fives`) with two unrelated feature areas bolted together:

1. **`list` package** — a web crawler that scrapes article listings from
   `terms.naver.com` (Naver Encyclopedia) with JSoup, stores them in a MariaDB
   table (`terms_naver`), downloads thumbnail images to a local filesystem
   path, and serves a paginated list/detail view via JSP.
2. **`login` package** — a bare-bones member login/registration flow backed
   by a `member` table, originally intended to use Spring Security but
   currently running with security **disabled**.

There is no real domain boundary enforced between the two — treat this as a
single-module demo app, not a production service.

## Tech stack

- Java 17, Spring Boot 3.0.2 (`spring-boot-starter-parent`)
- Maven (use the wrapper: `./mvnw`)
- View layer: JSP (`spring-boot-starter-web` + `tomcat-embed-jasper` +
  `jakarta.servlet.jsp.jstl`), templates under `src/main/webapp/WEB-INF/views`
- Persistence: **plain JDBC** (`java.sql.DriverManager`), not Spring Data /
  JPA. `spring-boot-starter-jdbc` and H2 are on the classpath but the actual
  runtime database is MariaDB (`mariadb-java-client`); a leftover MySQL
  connector dependency is unused.
- HTML scraping: JSoup
- JSON: Gson (not Jackson, despite Spring Boot defaults)
- Lombok for VO boilerplate (`@Getter`/`@Setter`/`@Builder`)

## Project layout

```
src/main/java/com/springboot/fives/
  SpringBootPackage002Application.java   # @SpringBootApplication entry point
  config/
    SpringSecurityConfig.java            # Spring Security config — DISABLED (see below)
  list/
    controller/WebcrawlerController.java # /i, /list/s, /list/d, /t routes
    service/WebcrawlerService.java       # JSoup scraping + raw JDBC CRUD against terms_naver
    vo/PageInfoVO.java, TermsNaverVO.java
  login/
    controller/LoginController.java      # /member/login, /member/checkMember, /member/memberRegist
    controller/MemberRestConroller.java  # /member/saveMember (REST, returns Gson JSON) [class name is misspelled]
    service/MemberService.java           # raw JDBC against `member` table
    service/CustomUserDetailsService.java# entirely commented out (dead UserDetailsService stub)
    service/test.java                    # scratch/throwaway Gson experiment, not wired into the app
    vo/User.java
  paging/
    PageNavigation.java                  # builds pagination HTML / anchors from PageInfoVO
    WNAnchor.java                        # pagination state holder (legacy WISEnut-style code, m_ prefixed fields)

src/main/resources/
  application.properties                 # server + datasource + H2 console + security config
  static/css, static/js                  # bootstrap/jquery vendor assets
  static/images                          # crawler-downloaded thumbnails (checked into git; don't add more)

src/main/webapp/WEB-INF/views/
  list/s2.jsp, list/detail.jsp           # crawler list/detail pages actually served
  list/s.jsp                             # legacy view, superseded by s2.jsp for /list/s
  member/login.jsp, member/memberRegist.jsp

src/test/java/.../SpringBootPackage002ApplicationTests.java  # only a context-loads smoke test
```

## Build, run, test

```bash
./mvnw clean install        # build
./mvnw spring-boot:run       # run (listens on port 8000, see application.properties)
./mvnw test                  # run tests (currently just a context-load smoke test)
```

- App runs at `http://localhost:8000`.
- H2 console is enabled at `/h2-console/` (`spring.h2.console.enabled=true`), but the
  app's actual `spring.datasource.*` points at a local MariaDB instance
  (`jdbc:mariadb://localhost:3306/study`), not H2 — H2 is unused at runtime
  unless you change the datasource. A running MariaDB with a `study` schema
  containing `terms_naver` and `member` tables is required for the app to do
  anything useful beyond serving static pages.
- `thumbnail.image.download.local.path` in `application.properties` is a
  **hardcoded Windows path** (`D:\eclipse-workspace\...`). This will fail on
  any other machine/OS — update it to a path valid for your environment
  before exercising `/i` or `/t`.

## Key conventions (as currently practiced in this codebase)

- **No service interfaces** — `@Service` classes are concrete classes used
  directly; controllers `@Autowired` the concrete service type.
- **No repository/DAO layer** — services open a raw `java.sql.Connection`
  per method call via `DriverManager.getConnection(...)` using `@Value`-injected
  datasource properties, run a `PreparedStatement`, and close everything
  manually in the same method. Despite `spring-boot-starter-jdbc` being a
  dependency, `JdbcTemplate`/`DataSource` beans are **not** used anywhere.
- **VOs use Lombok** (`@Getter @Setter`, plus `@Builder`/`@Data` on
  `PageInfoVO`) instead of manual accessors or records.
- **View resolution** is JSP via `ModelAndView` with string view names (e.g.
  `mv.setViewName("/list/s2")`), matching `spring.mvc.view.prefix`/`suffix` in
  `application.properties`.
- Mixed Korean/English comments and console `System.out.println` debugging
  are used throughout instead of a logger — match the existing style if
  editing nearby code rather than introducing SLF4J wholesale, unless asked
  to clean it up.

## Known issues / things NOT to copy as patterns

These exist in the current code and explain odd behavior you may see — call
them out if relevant, but don't "fix" them silently as a side effect of an
unrelated task:

- **SQL injection**: `WebcrawlerService` and `PageInfoVO.getQuery()` build
  SQL by string concatenation (e.g. `"...title like '%"+pageInfoVO.getQuery()+"%'"`,
  `"limit "+pageInfoVO.getStartCount()+","+pageInfoVO.getPageViewCount()`) instead of
  using bind parameters for those values. Do not replicate this pattern in
  new code — use `PreparedStatement` parameters for all user-supplied input.
- **Spring Security is effectively disabled**: `SpringSecurityConfig` has
  `@Configuration`/`@EnableWebSecurity` and its Spring Security imports
  commented out, so the `filterChain` bean is never registered and nothing in
  this class executes. There is currently no authentication/authorization
  enforced anywhere in the app, and `MemberService`/`LoginController` do
  session-less, unencrypted password comparison via raw SQL. Login state is
  not actually verified or persisted beyond a redirect.
- `CustomUserDetailsService` is fully commented out and unused; treat it as
  inert until/unless someone re-enables Spring Security properly.
- `login/service/test.java` is scratch code (a lowercase class name `test`)
  not referenced by any controller — don't extend it; if Spring Security
  work resumes, this should likely be deleted rather than wired in.
- `MemberRestConroller` has a typo in its class name (`Conroller`); changing
  it is a rename across one file with no other references today, but check
  before renaming in case external tooling/IDE config depends on the name.
- `@Autowired` fields on `WebcrawlerController.webcrawlerService` and
  `PageNavigation` are declared `final`; this works only because Spring uses
  reflection field injection, not because it's idiomatic — prefer constructor
  injection for any new controller/service code.
- `MemberService.checkMember`/`getUserInfo` have an unreachable
  `else if (resultCnt == 1)` branch (duplicate of the preceding `if`) — likely
  meant to be `resultCnt == 0`. Don't assume the existing behavior is correct
  if you're asked to touch this method.
- `application.properties` contains a plaintext DB password and a default
  Spring Security basic-auth user/password — treat as dev-only credentials,
  never commit real secrets here.
- `src/main/resources/static/images/` contains ~150 scraped JPGs already
  committed to git; avoid bulk-adding more crawler output to version control.

## When making changes

- Match the existing layer style (controller → service → raw JDBC) unless
  the task explicitly asks for a refactor (e.g., introducing `JdbcTemplate`,
  a repository layer, or fixing SQL injection) — don't mix idioms within a
  single change.
- If you do fix a SQL-injection spot or refactor JDBC access, prefer
  `JdbcTemplate` (already on the classpath via `spring-boot-starter-jdbc`)
  over hand-rolled `Connection`/`PreparedStatement` plumbing.
- There's no formatter/linter config (no checkstyle, no `.editorconfig`) —
  follow the surrounding file's indentation and bracing style.
- Tests are minimal (one smoke test). If you add non-trivial logic
  (especially in `paging` or service query-building), add a focused JUnit
  test under `src/test/java/com/springboot/fives/...` rather than relying on
  manual verification only.
