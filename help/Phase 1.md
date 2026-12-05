# Phase 1 — Spring Boot REST API with JPA
## Step 0: Prerequisites
Make sure you have:

- **JDK 17** or higher installed (`java -version` to check, this example project was created on **JDK 17**)

- **Maven** installed (`mvn -version`) — or use the Maven wrapper generated with the project

- An IDE — IntelliJ IDEA (Community is fine) or VS Code with the Java extension pack (I used VS Code for this project)

- **Postman** or **curl** for testing

---

## Step 1: Create the project
The easiest way is **Spring Initializr** ([start.spring.io](https://start.spring.io)). Choose:

- **Project:** Maven

- **Language:** Java

- **Spring Boot:** 4.1.2 (the version maybe higher)

- **Group:** `com.example`

- **Artifact:** `assettracker`

- **Packaging:** Jar

- **Java:** 17 or higher (this project was created on 17)

**Dependencies to add:**

- Spring Web

- Spring Data JPA

- H2 Database (for development — we'll keep it simple)

- Spring Boot DevTools (optional, for hot reload)

- Validation (for input validation)

Download, unzip, and open in your IDE. Alternatively, generate it from the command line:

```
bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa,h2,validation,devtools \
  -d type=maven-project \
  -d language=java \
  -d bootVersion=4.1.2 \
  -d javaVersion=17 \
  -d groupId=com.example \
  -d artifactId=assettracker \
  -o assettracker.zip
unzip assettracker.zip -d assettracker
cd assettracker
```

---

## Step 2: Understand the structure
After generation, you'll have:

```
assettracker/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/assettracker/
    │   │   └── AssetTrackerApplication.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/example/assettracker/
            └── AssetTrackerApplicationTests.java
```

`AssetTrackerApplication.java` is the entry point — the `@SpringBootApplication` annotation starts the embedded Tomcat server and scans for components.

---

## Step 3: Configure the database
Open `src/main/resources/application.properties` and add:

```
# H2 in-memory database for development
spring.datasource.url=jdbc:h2:mem:assettracker
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# H2 web console (optional, handy for inspecting data)
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```
**What this does:**

- `jdbc:h2:mem:assettracker` — an in-memory database; data disappears on restart, which is fine for learning.

- `ddl-auto=update` — Hibernate automatically creates/updates tables based on your entity classes.

- `show-sql=true` — prints the SQL Hibernate generates, so you can see what's happening.

- The H2 console lets you browse the data at `http://localhost:8080/h2-console`.

**One caveat**

The setting `spring.jpa.hibernate.ddl-auto=update` - which is fine for **development**, but worth understanding the trade-off:

- `update` lets Hibernate modify the schema automatically — convenient, but can cause surprises (e.g., it won't drop columns, and changes can be inconsistent across environments).

- For **production**, you'd use `validate` (or `none`) and manage schema changes with a migration tool like **Flyway**.

> [!TIP]
> **Optional Additions (Not Required)**
> 
> If you want a slightly more polished dev setup, consider:
> ```
> # Nicer SQL logging format
> spring.jpa.properties.hibernate.use_sql_comments=true
> 
> # Only show SQL from your own packages (less noise from Hibernate internals)
> logging.level.org.hibernate.SQL=debug
> logging.level.org.hibernate.type.descriptor.sql.BasicBinder=trace
> ```
> The second one is especially useful — it shows the **actual parameter values** bound to your queries, which helps when debugging.

---

## Step 4: Create the entity
Create a new package `com.example.assettracker.constants` and an enum `AssetStatus.java`.
```
package com.example.assettracker.constants;

public enum AssetStatus {
    IN_USE, AVAILABLE, IN_REPAIR, RETIRED
}
```
Then create a new package `com.example.assettracker.model` and a class `Asset.java`, define the property `status` with enum `AssetStatus`:
```
    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private AssetStatus status;
```
**What this does:**

- `@Entity` tells JPA this class maps to a database table.

- `@Id` + `@GeneratedValue` makes `id` an auto-incrementing primary key.

- `@Column(nullable = false)` enforces required fields.

- `@Column(unique = true)` enforces unique constraint.

- `@NotBlank` triggers validation when we add `@Valid` in the controller.

**Consider enum for `status`**

This is a design choice worth thinking about. Typos like "IN_USE" vs "INUSE" will silently create inconsistent data if `status` is free-text string.

- **Benefits**: compile-time safety, automatic validation, self-documenting code.

- **Trade-off**: less flexible if statuses change often — but for statuses, enums are almost always right.

**Consider of unique constraint**

If it's a real business rule, a property should be unique. With H2 + `ddl-auto=update`, the unique constraint will apply — inserting duplicates will throw a `DataIntegrityViolationException`. This should be handled in `GlobalExceptionHandler` (return 409 Conflict).

---

## Step 5: Create the repository
Create a package `com.example.assettracker.repository` and an interface `AssetRepository.java`:
```
package com.example.assettracker.repository;

import com.example.assettracker.model.Asset;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

@Repository
public interface AssetRepository extends JpaRepository<Asset, Long> {
}
```
**What this does:** 

- `JpaRepository` gives you `findAll()`, `findById()`, `save()`, `deleteById()`, and more — for free. No implementation needed. This is one of Spring Data's biggest wins.

- `@Repository` — technically optional (Spring Data detects repository interfaces automatically), but harmless and explicit; many teams include it.

- `findByStatus(AssetStatus status)` - Spring Data derives the query from the method name: it becomes `SELECT * FROM assets WHERE status = ?`. No implementation, no SQL, no `@Query` needed. Also, since the `status` is enum so the method is **type-safe**: a typo in the status value becomes a compile error rather than an empty result at runtime. That's a strong argument for the enum approach.

> [!TIP]
> **How Derived Queries Work**
> 
> Spring Data parses the method name(for example, `List<Asset> findByStatus(AssetStatus status)`):
> 
> - `findBy` → the query type (also `readBy`, `getBy`, `queryBy` — all equivalent)
> 
> - `Status` → the property to filter on (must match an entity field exactly, case-sensitive)
> 
> - Returns `List<Asset>` → the result type
> 
> You can chain conditions too, e.g.:
> ```
> List<Asset> findByStatusOrderByNameAsc(AssetStatus status);
> List<Asset> findByStatusAndType(AssetStatus status, String type);
> List<Asset> findByAssignedToIgnoreCase(String assignedTo);
> List<Asset> findBySerialNumber(String serialNumber);   // handy if you add the unique constraint
> Optional<Asset> findBySerialNumber(String serialNumber); // cleaner for single-result lookups
> ```
> A few useful conventions to know:
> 
> - `Optional<T>` return type for queries that should return at most one row — avoids `null` handling. You can check if an `Optional<T>` is empty or present using `.isEmpty()` (Java 11+) or `.isPresent()` (Java 8+), though functional methods like `.ifPresent()` are generally preferred over `if` statements.
> 
> - `IgnoreCase` suffix for case-insensitive matching
> 
> - `OrderBy...Asc/Desc` for sorting, e.g. `findByStatusOrderByNameAsc(AssetStatus status)`
> 
> - `@Query` when the derived name gets unwieldy or you need a join/custom SQL

---

## Step 6: Create the Exception Handler
Create a package `com.example.assettracker.exception`, add customer exceptions classes `RecordNotFoundException.java` and `DuplicateRecordException.java`, create a class `GlobalExceptionHandler.java` to handle the exceptions.

Open `src/main/resources/application.properties` and add:
```
# Error handling
spring.mvc.throw-exception-if-no-handler-found=true
spring.web.resources.add-mappings=false
```
**What this does:** 

- `@ControllerAdvice` annotation to return clean error responses (for example: hitting a nonexistent path like `http://localhost:8080/api/nonexistent` would return 404 with a JSON message) instead of the default whitelabel error page.

- Customer exeptions extend `RuntimeException`. Spring's exception handling (and `@ExceptionHandler`) works best with unchecked exceptions; no need for `throws` clauses everywhere.

- **Optional** - add a `serialVersionUID` field in customer exception, since `RuntimeException` implements `Serializable`. This silences IDE warnings and is good hygiene if the exception ever gets serialized (e.g., across a network boundary or in certain logging frameworks). For a learning project it's optional, but it's a habit worth forming — some code-review standards require it.

**One caveat** 

Disabling static resource mappings means the app won't serve static files (e.g., from `src/main/resources/static`). That's fine for now since this is an API-only project — but keep it in mind if you later add a frontend (Phase 3) served from the same app. At that point, you'll want to **remove or relax** `spring.web.resources.add-mappings=false`, or **serve the frontend separately**.

---

## Step 7: Create the service layer
Create a package `com.example.assettracker.service` and a class `AssetService.java`.

**What this does:** 

The service layer holds business logic. Right now it's thin, but keeping it separate from the controller is good practice — later, if you add rules (e.g., "can't delete an assigned asset"), they live here.

**Why constructor injection?** 

It's the idiomatic Spring way to inject dependencies — clean, testable, and explicit.

**Worth to know:**
- In **Spring Data JPA 3.x** (Spring Boot 3.x), `deleteById()` behavior: it calls `findById()` internally and throws `EmptyResultDataAccessException` if the entity doesn't exist. So in this case the client gets Spring's default 500 error, not a clean 404. In older Spring Data versions, `deleteById()` silently no-op'd on missing IDs. Either way, checking explicitly and throw `RecordNotFoundException` before calling `deleteById()` is clearer and version-independent. This way, a DELETE on a missing asset returns clean 404 JSON, matching the other endpoints.

- **`update()` — the `map()`/`orElseThrow()` chain**: The current code works, but there's a subtle thing worth knowing: inside `.map()`, if `assetRepository.save()` itself throws (e.g., a constraint violation), it propagates correctly. And `.orElseThrow()` on the `Optional` is lazy — it only evaluates when empty.

- **Consider `@Transactional` (for later)**: For a single `save()` call, you don't need it — Spring Data repositories are transactional per-operation. But once you have multi-step operations (e.g., the duplicate pre-check above, or a delete that touches multiple tables), you'd add `@Transactional` on the service method to ensure atomicity.

- **`findBy` methods — consider validating the input**: If a caller passes non-exists property value to call, you'll get an empty list — which is arguably correct. But if a property is set to an enum such as `Status`, an invalid value becomes a clean **400 Bad Request** automatically (Spring can't bind it), which is better API behavior. Another argument for the enum.

---

## Step 8: Create the REST controller
Create a package `com.example.assettracker.controller` and a class `AssetController.java`.

**What this does:**

- **Constructor injection** — consistent with the rest of the app.

- `@RestController` — this class handles HTTP requests and returns JSON (Spring serializes it automatically).

- `@RequestMapping("/api/assets")` — all endpoints live under this base path.

- `@GetMapping`, `@PostMapping`, etc. — map HTTP verbs to methods.

- `@PathVariable` — binds `{id}` from the URL.

- `@RequestParam(required = false)` — binds `status` from the URL.

- `@RequestBody` — deserializes JSON from the request body into a Java object.

- `@Valid` — triggers bean validation (`@NotBlank` on the entity).

- **Consider a `PUT` vs `PATCH` distinction (for later)**: The `update()` replaces all fields, which is proper `PUT` semantics. Just be aware that if you ever want partial updates, that's `PATCH` with different logic.

---

## Step 9: Run the application
From the project root:

```
bash
./mvnw spring-boot:run
```
(or `mvn spring-boot:run` if you have Maven installed globally)

Spring Boot should start up on port 8080. If you see `Started AssetTrackerApplication`, you're good.

---

## Step 10: Test the API
**Create an asset:**
```
bash
curl -X POST http://localhost:8080/api/assets \
  -H "Content-Type: application/json" \
  -d '{"name":"Dell Laptop","type":"LAPTOP","status":"IN_USE","assignedTo":"Alice"}'
```
Expected: a JSON response with an id and the fields you sent, status `201 Created`.

**List all assets:**
```
bash
curl http://localhost:8080/api/assets
```

**List all assets with status "IN_USE":**
```
bash
curl http://localhost:8080/api/assets?status=IN_USE
```

**Get one by ID:**
```
bash
curl http://localhost:8080/api/assets/1
```

**Update:**
```
bash
curl -X PUT http://localhost:8080/api/assets/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"Dell Laptop","type":"LAPTOP","status":"IN_REPAIR","assignedTo":"Alice"}'
```

**Delete:**
```
bash
curl -X DELETE http://localhost:8080/api/assets/1
```

**Other test examples:**

- `POST /api/assets` with valid and blank-`name` payloads

- `GET /api/assets/999` → should return a clean 404 JSON

- `DELETE /api/assets/999` → should return a clean 404 JSON

- `GET /api/nonexistent` → verify the 404 handler actually fires

**Inspect the data in the H2 console:** 

Open `http://localhost:8080/h2-console`, use JDBC URL `jdbc:h2:mem:assettracker`, username `sa`, empty password.

---

## What You've Just Learned

By far, you've now touched:

Concept | Where It Appeared
---|---
Spring Boot auto-configuration | The app "just works" with `application.properties`
Dependency injection | Constructor injection in service and controller
JPA / Hibernate	| `@Entity`, `@Id`, auto-generated tables
Spring Data repositories | `JpaRepository` gives CRUD for free
Layered architecture | Controller → Service → Repository
REST conventions | Proper verbs, status codes, resource paths
JSON serialization | Automatic via Jackson (bundled with Spring Web)
Bean validation | `@Valid` + `@NotBlank`
Maven | `pom.xml` manages all dependencies

That's a genuinely solid foundation for the rest of the project.