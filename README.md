# Spring Boot Security Coursework — EazyBank

A Spring Boot + Spring Security learning project ("EazyBank") from the
EazyBytes course: a secured backend with form login and HTTP Basic auth, where
some endpoints require authentication and others are public.

## Origin — please read first

This is **coursework**, not a product and **not** the Loyalty To Locs
capstone. It is the EazyBytes "EazyBank" Spring Security section-2 exercise
that Ranae worked through during her training. Every endpoint returns a
hard-coded placeholder string — there is **no database, no JPA, and no
customer/cart code** in this project. Keep it for what it is: a record of
security configuration learned, not a banking application.

## What it does

- Configured to start a Spring Boot web app on port **8999** (configured,
  not run in this workspace).
- `SecurityFilterChain` (`config/ProjectSecurityConfig.java`):
  - `/myAccount`, `/myBalance`, `/myLoans`, `/myCards` — require authentication
  - `/notices`, `/contact` — open to everyone (`permitAll`)
  - Form login + HTTP Basic auth enabled.
- Each controller has a single `@GetMapping` returning a hard-coded string,
  e.g. `"Here are the account details from the DB"` — that text is a
  placeholder; **no database call happens**.

## Tech

- Java 17, Spring Boot 3.0.0 (`spring-boot-starter-parent`)
- `spring-boot-starter-security`, `spring-boot-starter-web`,
  `spring-boot-devtools`, `spring-boot-starter-test`, `spring-security-test`
- Maven wrapper (`mvnw` / `mvnw.cmd`) included

## Project layout

| Path | What it is |
| --- | --- |
| `pom.xml` | Maven build; Spring Boot 3.0.0, Java 17 |
| `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties` | Maven wrapper (the wrapper jar is excluded — see note below) |
| `src/main/java/com/eazybytes/EazyBankBackendApplication.java` | `@SpringBootApplication` entry point |
| `src/main/java/com/eazybytes/config/ProjectSecurityConfig.java` | `SecurityFilterChain` (see "What it does") |
| `src/main/java/com/eazybytes/controller/AccountController.java` | `GET /myAccount` → placeholder string |
| `src/main/java/com/eazybytes/controller/BalanceController.java` | `GET /myBalance` → placeholder string |
| `src/main/java/com/eazybytes/controller/CardsController.java` | `GET /myCards` → placeholder string |
| `src/main/java/com/eazybytes/controller/ContactController.java` | `GET /contact` → placeholder string |
| `src/main/java/com/eazybytes/controller/LoansController.java` | `GET /myLoans` → placeholder string |
| `src/main/java/com/eazybytes/controller/NoticesController.java` | `GET /notices` → placeholder string |
| `src/main/resources/application.properties` | Port 8999 + default tutorial login (password redacted — see below) |
| `src/test/java/com/eazybytes/EazyBankBackendApplicationTests.java` | One `@Test contextLoads()` scaffold |

## Setup

1. Install **Java 17** (required — Spring Boot 3 does not run on Java 8).
2. Copy `src/main/resources/application.properties.example` to
   `application.properties` and set a password of your own. The committed
   properties file ships with a placeholder password. (That copy step is
   redundant as committed: the real file already exists with the same
   placeholder password.)
3. Build and run:
   ```bash
   ./mvnw spring-boot:run
   ```
   (On Windows: `mvnw.cmd spring-boot:run`. If `./mvnw` says permission
   denied after cloning, run `chmod +x mvnw` first — the executable bit is
   not preserved by the upload.)
4. Visit `http://localhost:8999/notices` (public, no login) and
   `http://localhost:8999/myAccount` (prompts for login).

> Note: the Maven wrapper jar (`.mvn/wrapper/maven-wrapper.jar`) is a binary
> and is not committed. If `./mvnw` cannot find it, install Maven directly
> and run `mvn spring-boot:run` instead.

## Working vs. planned

**Working (as coursework):** the app is configured to start, the security
filter chain is configured to apply
(authenticated vs. public endpoints), and the placeholder endpoints respond.
The only test is the `contextLoads()` scaffold, which verifies the application
context starts.

**Not present:** there is no database, no user store beyond the single
in-memory default login in `application.properties`, no real account/balance/
loan/card data, and no business logic. Turning this into a real banking
backend would be new work, not a restore of something lost.

## Known limitations

- Placeholder responses only — no data layer of any kind.
- A single hard-coded default login; not suitable for any real use.
- No tests beyond the `contextLoads()` scaffold. (This is the only `@Test`
  found anywhere in the organized projects.)
- Spring Boot 3.0.0 / Spring Security 6-era defaults; the commented-out
  alternative configurations in `ProjectSecurityConfig.java` (deny-all,
  permit-all) are tutorial illustrations, not live code.

## Source

Organized from the backup archive `springsecsection2.7z`. See
`SOURCE-PATHS.md` for the file-by-file source mapping. Compiled output
(`target/`) and Eclipse IDE files (`.classpath`, `.project`, `.settings/`)
from the archive were dropped — they are generated or editor-local. No
original Git history survived in the archive, so this repository starts
fresh; see `SOURCE-PATHS.md`.
