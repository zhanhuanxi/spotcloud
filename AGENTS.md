# AGENTS.md

## Cursor Cloud specific instructions

### Overview
Spring Cloud microservices demo (Spring Boot 2.0.5 / Spring Cloud Finchley.SR1, Java 8). Four independent Maven projects, each with its own `mvnw` wrapper (there is no aggregator/reactor `pom.xml`, so build/test each project from its own directory):

| Project | Port | Role | Builds? |
|---|---|---|---|
| `spoteurekaservice` | 8888 | Eureka registry (`@EnableEurekaServer`) + Spring Security | NO (see caveat) |
| `spotcloudconfig` | 8895 | Config Server (git-backed) + Eureka client + Spring Cloud Bus (AMQP) | yes |
| `spotuser` | 8890 | Web service, config client, `/hello` endpoint | yes |
| `.` (root `spotcloud`) | n/a | Empty Spring Boot starter app | yes |

### Java version (critical)
This codebase requires **Java 8** (Spring Boot 2.0.5 does not run on the VM's default Java 21). `JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64` is exported in `~/.bashrc`. If you launch a non-interactive shell that doesn't source it, set `JAVA_HOME` to JDK 8 before any `./mvnw` build/run, otherwise compilation fails.

### Build / test / run (per project, from its directory)
- Build: `./mvnw -DskipTests package`
- Test: `./mvnw test` (tests are `@SpringBootTest` context-load checks)
- Run: `java -jar target/<artifact>-0.0.1-SNAPSHOT.jar`
- There is no separate lint tooling configured; compilation via `./mvnw` is the only static check.

### Startup order & dependencies (non-obvious)
- Start `spotcloudconfig` (8895) **before** `spotuser` (8890): `spotuser`'s `bootstrap.yml` fetches `nickName` from the config server at startup, and fails to start if it cannot reach it.
- `spotcloudconfig` serves config from the **external git repo** `https://github.com/zhanhuanxi/spot.git` (path `spotCloudConfig`), so the config server needs outbound internet. The remote `spotuser-dev` config sets `nickName: 123` (this overrides the local `spotuser-dev.*` files, so `/hello` returns `hello 123`, not `hello world`).
- Both config and user services point at Eureka (8888) and an **external RabbitMQ** (`47.93.20.204:5672`). Neither is required locally: Eureka registration failures and RabbitMQ connection errors are logged loudly but are non-fatal — the apps still start and serve requests. Do not treat those WARN/ERROR stacktraces as startup failures.

### Authentication
Spring Security is on the classpath for `spotuser`, so all of its endpoints (including `/hello`) require HTTP Basic auth `admin` / `Cube4302`. Example: `curl -u admin:Cube4302 http://localhost:8890/hello` → `hello 123`.

### Known broken module: `spoteurekaservice`
`spoteurekaservice` does **not compile**: its `WebSecurityConfig.java` imports Spring Security classes, but its `pom.xml` is missing `spring-boot-starter-security` (its `pom.xml` also has the wrong `artifactId`/`name` `spotuser`). This is a pre-existing source/dependency defect in the repo, not an environment problem. The config and user services tolerate Eureka being down, so the demo flow works without it.
