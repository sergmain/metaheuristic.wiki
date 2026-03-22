
- [to Index](Home)

## Spring Profiles

- [Overview](#overview)
- [Application profiles](#application-profiles)
  - [dispatcher](#dispatcher)
  - [processor](#processor)
  - [quickstart](#quickstart)
  - [standalone](#standalone)
  - [websocket](#websocket)
  - [disk-storage](#disk-storage)
  - [test](#test)
  - [disable-check-frontend](#disable-check-frontend)
- [Database profiles](#database-profiles)
  - [h2](#h2)
  - [mysql](#mysql)
  - [postgresql](#postgresql)
  - [hsqldb](#hsqldb)
  - [derby](#derby)
  - [generic](#generic)
  - [custom](#custom)
- [Profile combinations](#profile-combinations)
- [Examples](#examples)

### Overview

Metaheuristic uses Spring profiles to control which components are activated at runtime.
Profiles are specified via the `spring.profiles.active` property (command line or `application.properties`).

All allowed profiles are defined in `SpringHelpersUtils.POSSIBLE_PROFILES`. If an unknown profile is provided, a warning is logged at startup.

Profiles fall into two categories: **application profiles** (control which MH components are active) and **database profiles** (select which database engine to use for the dispatcher).

---

### Application profiles

#### dispatcher

Activates the Dispatcher component — the central coordination server that manages SourceCodes, ExecContexts, 
the task execution DAG, variables, functions, and the REST API for Processors.
When this profile is active, the database layer (JPA, Liquibase), security, event bus, and all dispatcher-specific 
services and REST controllers are initialized.

A database profile (e.g., `h2`, `postgresql`, `mysql`) must also be specified when using `dispatcher`.

#### processor

Activates the Processor component — the worker node that connects to a Dispatcher, downloads assigned tasks 
and functions, executes them, and uploads results back. When this profile is active, 
scheduling services for task polling, function downloading, and result reporting are initialized.

Processor does not require a database profile.

#### quickstart

A convenience profile intended for quick evaluation and testing of Metaheuristic. 
It is recognized as a valid profile but does not activate any `@Profile`-conditional beans on its own. 
In practice, `quickstart` is used in combination with other profiles (e.g., `dispatcher`, `processor`, and a database profile) 
in the quick-start documentation to run a single-node instance with both Dispatcher and Processor in one JVM.

#### standalone

Activates Standalone mode — a profile for running Metaheuristic as a desktop application (Electron-based). 
When active, standalone-specific REST controllers (`StandaloneAnonRestController`, `StandaloneAuthRestController`) 
are registered, and a frontend health-check service (`FrontendCheckerService`) periodically pings 
the Angular frontend at `localhost` to verify it is running. If the frontend becomes unreachable for too long, 
the application shuts down.

The `standalone` profile sets `mh.home` to `${user.home}/.metaheuristic`, enables the processor, 
and uses port `64967` by default (via `application-standalone.properties`).

#### websocket

Enables WebSocket support. When active, a `TaskExecutor` and `TaskScheduler` are configured 
(with virtual threads support if `spring.threads.virtual.enabled=true`), and a `ServletServerContainerFactory` is set up.

**Important:** For the WebSocket-based Angular frontend to work, the application must be started with a profile 
combination that includes `websocket`. The `websocket` profile alone configures the task executor/scheduler infrastructure. 
Combined with `dispatcher` (`dispatcher & websocket`), it additionally configures:
- STOMP WebSocket endpoint at `/ws/dispatcher`
- Simple message broker on `/topic`
- `DispatcherWebsocketService` for pushing real-time updates to the UI

#### disk-storage

Switches the dispatcher's blob/variable storage from database to filesystem. 
When active (`dispatcher & disk-storage`), `DiskBlobStorageService` and disk-based cache/variable services are used instead of the default database-backed implementations (`DatabaseBlobStorageService`, `DatabaseBlobPersistService`, `CacheVariableDatabaseStorageService`).

This is useful for deployments where storing large binary data in the database is impractical.

#### test

A profile for running integration tests. Activating this profile loads `application-test.properties` 
which typically overrides database settings (e.g., in-memory H2 with `DB_CLOSE_DELAY=0`), disables file-based logging, 
and adjusts other settings for test isolation.

#### disable-check-frontend

Used only in combination with `standalone`. When present (`standalone & !disable-check-frontend` is false), 
the `FrontendCheckerService` and its scheduled check in `Schedulers` are not activated. 
This prevents the application from shutting down when the Angular frontend is not running — 
useful during development or headless testing of the standalone mode.

---

### Database profiles

Database profiles select which database engine the dispatcher uses. Exactly one database profile should be specified 
when the `dispatcher` profile is active. Each database profile loads its own `application-{profile}.properties` file 
with pre-configured datasource settings.

#### h2

Embedded H2 database. Stores data in `${mh.home}/db-h2/mh`. 
Uses `org.h2.Driver` and `H2Dialect`. Good for development, quick-start, and single-node deployments. 
No external database server required.

#### mysql

MySQL 8+ database. Connects to `localhost:3306/aiai` by default. 
Uses `com.mysql.cj.jdbc.Driver` and `MySQL8Dialect`. 
Activates MySQL-specific variable storage optimizations (`VariableMysqlService`, `VariableBlobMysqlRepository`).

#### postgresql

PostgreSQL database. Activates PostgreSQL-specific variable storage optimizations 
(`VariablePostgresqlService`, `VariableBlobPostgresqlRepository`). 
Connection details must be configured in `application.properties` or via environment variables.

#### hsqldb

Embedded HSQLDB database. Stores data in `${mh.home}/db-hsqldb/mh`. Uses `org.hsqldb.jdbc.JDBCDriver`. 
Supported but not commonly used in production.

#### derby

Embedded Apache Derby database. Stores data in `${mh.home}/db-derby/mh` with `create=true`. 
Supported but not commonly used in production.

#### generic

For connecting to an arbitrary database. All connection parameters are supplied via environment variables:
- `JDBC_DATABASE_URL` — JDBC connection URL
- `MH_JDBC_DRIVER_CLASS_NAME` — JDBC driver class
- `JDBC_DATABASE_USERNAME` — database username
- `JDBC_DATABASE_PASSWORD` — database password
- `MH_HIBERNATE_DIALECT` — Hibernate dialect class

This profile is useful for cloud deployments (e.g., Heroku) where the database URL is injected as an environment variable.

#### custom

Similar to `generic` — intended for fully custom database configurations where none of the specific database profiles apply. 
No `application-custom.properties` is shipped with Metaheuristic; the user is expected to provide all datasource configuration externally.

---

### Profile combinations

Some profiles are designed to work together. Common combinations:

| Combination | Purpose |
|---|---|
| `dispatcher,h2` | Dispatcher with embedded H2 — minimal setup |
| `dispatcher,postgresql` | Dispatcher with PostgreSQL — production |
| `dispatcher,h2,websocket` | Dispatcher with H2 and WebSocket support for Angular UI |
| `processor` | Standalone Processor connecting to a remote Dispatcher |
| `dispatcher,processor,h2` | Single-node: both Dispatcher and Processor in one JVM |
| `standalone,dispatcher,processor,h2` | Desktop (Electron) mode with everything in one JVM |
| `standalone,disable-check-frontend,dispatcher,processor,h2` | Same as above but without frontend health check |
| `dispatcher,disk-storage,h2` | Dispatcher with file-based blob storage instead of DB |

---

### Examples

**Running a Dispatcher with H2 and WebSocket support:**
```
java -Dspring.profiles.active=dispatcher,h2,websocket -jar metaheuristic.jar
```

**Running a Processor only:**
```
java -Dspring.profiles.active=processor -jar metaheuristic.jar
```

**Quick-start (single node, Dispatcher + Processor + H2):**
```
java -Dspring.profiles.active=dispatcher,processor,h2 -jar metaheuristic.jar
```

**Dispatcher with PostgreSQL in production:**
```
java -Dspring.profiles.active=dispatcher,postgresql,websocket -jar metaheuristic.jar
```

**Standalone desktop mode:**
```
java -Dspring.profiles.active=standalone,dispatcher,processor,h2,websocket -jar metaheuristic.jar
```
