# SOURCE-PATHS.md — spring-boot-security-coursework

Where every file in this repository came from, so the organized copy can be
checked against the original material.

## Source archive

`springsecsection2.7z`, held in the project backup
(`~/workspace/github-organization/backup/archives/`). Inside the archive, the
project lived under the top-level folder `springsecsection2/`.

## File mapping (repo path → archive path)

| Repo path | Archive path |
| --- | --- |
| `pom.xml` | `springsecsection2/pom.xml` |
| `mvnw` | `springsecsection2/mvnw` |
| `mvnw.cmd` | `springsecsection2/mvnw.cmd` |
| `.mvn/wrapper/maven-wrapper.properties` | `springsecsection2/.mvn/wrapper/maven-wrapper.properties` |
| `src/main/java/com/eazybytes/EazyBankBackendApplication.java` | `springsecsection2/src/main/java/com/eazybytes/EazyBankBackendApplication.java` |
| `src/main/java/com/eazybytes/config/ProjectSecurityConfig.java` | `springsecsection2/src/main/java/com/eazybytes/config/ProjectSecurityConfig.java` |
| `src/main/java/com/eazybytes/controller/AccountController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/AccountController.java` |
| `src/main/java/com/eazybytes/controller/BalanceController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/BalanceController.java` |
| `src/main/java/com/eazybytes/controller/CardsController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/CardsController.java` |
| `src/main/java/com/eazybytes/controller/ContactController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/ContactController.java` |
| `src/main/java/com/eazybytes/controller/LoansController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/LoansController.java` |
| `src/main/java/com/eazybytes/controller/NoticesController.java` | `springsecsection2/src/main/java/com/eazybytes/controller/NoticesController.java` |
| `src/main/resources/application.properties` | `springsecsection2/src/main/resources/application.properties` — **password redacted** (see below) |
| `src/main/resources/application.properties.example` | Added during organization (copy of the redacted properties file) |
| `src/test/java/com/eazybytes/EazyBankBackendApplicationTests.java` | `springsecsection2/src/test/java/com/eazybytes/EazyBankBackendApplicationTests.java` |
| `README.md` | Added during organization |
| `.gitignore` | Added during organization (source archive's `.gitignore` merged in — see below) |
| `SOURCE-PATHS.md` | This file |

All source and config files from the archive are included. No source file was
left out.

## Credentials redacted

One file in the archive contained a credential value. The value is **not**
reproduced anywhere in this repository; only the file and line are named here:

- `src/main/resources/application.properties`, line 2
  (`spring.security.user.password`) — replaced with the placeholder
  `<CHOOSE_A_PASSWORD>`. The `.example` file carries the same placeholder.
  The username on line 1 is the course's published tutorial default and was
  left as-is in the `.example` file; change both values for any real use.

## Dropped from the archive

- `target/` — compiled `.class` files and build output (regenerable with
  `mvn package`; 13 files dropped).
- `.mvn/wrapper/maven-wrapper.jar` — binary wrapper jar. The connector used
  to push this repository cannot carry binary files, and the jar is
  re-downloadable; run with a locally installed Maven if `./mvnw` cannot
  find it. See README.
- `.classpath`, `.project`, `.settings/` — Eclipse IDE-local files.
- The archive's own `.gitignore` was **not** copied as a file, but its
  contents were merged into the repo `.gitignore` above (the `target/`,
  STS/IntelliJ/NetBeans/VS Code sections are from it, plus standard
  Java/Maven/OS entries added during organization).

## Git history

The archive contained **no Git history** (no `.git` directory), so no commit
history could be preserved. This repository starts with a single organizing
commit. Nothing was squashed — there was simply no history to carry over.

## What was verified

- File names were checked against the archive listing.
- `ProjectSecurityConfig.java` was read and confirms the endpoint rules
  (`/myAccount`, `/myBalance`, `/myLoans`, `/myCards` authenticated;
  `/notices`, `/contact` permitAll; form login + HTTP Basic).
- Each controller was confirmed to be a single `@GetMapping` returning a
  hard-coded placeholder string — no database access anywhere.
- `EazyBankBackendApplicationTests.java` was read and confirms the single
  `@Test contextLoads()` scaffold.
- The project was **not** compiled or run during organization: no Java or
  Maven is installed on the organizing machine. See README "Setup" and the
  handoff report for the exact blockers.
