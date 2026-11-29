# Spring Boot Notes

[Overview](#overview) | [Spring vs Spring Boot](#spring-vs-spring-boot) | [How Spring Boot Works](#how-spring-boot-works) | [Project Structure & Starters](#project-structure--starters) | [Configuration & Profiles](#configuration--profiles) | [API & Layered Architecture](#api--layered-architecture) | [Advanced Web & REST](#advanced-web--rest) | [Spring Data JPA](#spring-data-jpa) | [Validation & Exception Handling](#validation--exception-handling) | [Mini CRUD Project](#mini-crud-project) | [AOP, Scheduling, Async & Caching](#aop-scheduling-async--caching) | [Actuator, Logging, Security & Testing](#actuator-logging-security--testing) | [Packaging & Docker](#packaging--docker) | [Monolithic vs Microservices](#monolithic-vs-microservices) | [Interview Questions](#interview-questions) | [Final Revision Points](#final-revision-points)

> Related notes: [Spring Annotations Quick Reference](./annotation.md)

---

## Overview

Spring Boot is a Java framework built on top of the **Spring Framework**.

It is used to create **standalone, production-ready** applications with minimal configuration.

It is especially popular for:

- REST APIs
- Microservices
- Backend web applications
- Enterprise Java projects

Spring Boot removes boilerplate setup (XML configuration, manual server setup, manual dependency version matching) so developers can focus on business logic.

---

## Why Spring Boot?

### 1. Auto-Configuration

Spring Boot automatically configures beans and components based on the dependencies present on the classpath.

Example: if you add `spring-boot-starter-web`, Spring Boot automatically configures:

- Spring MVC
- `DispatcherServlet`
- Jackson (for JSON serialization/deserialization)
- Embedded Tomcat server

### 2. Embedded Server

Spring Boot includes an embedded servlet container inside the application JAR, so you do not need to install and deploy WAR files to an external Tomcat server manually.

Supported embedded servers:

- **Tomcat** (default)
- **Jetty**
- **Undertow**

### 3. Starter Dependencies

Starter dependencies bundle commonly used, version-compatible libraries together under a single dependency.

Examples:

- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `spring-boot-starter-security`
- `spring-boot-starter-actuator`
- `spring-boot-starter-test`

Benefits:

- Fewer dependency conflicts (versions are managed by `spring-boot-starter-parent`)
- Faster project setup
- Cleaner `pom.xml` / `build.gradle`

### 4. Production-Ready Features

Spring Boot includes **Actuator** for:

- Health checks (`/actuator/health`)
- Metrics (`/actuator/metrics`)
- Application info (`/actuator/info`)
- Environment and bean inspection

### 5. Opinionated Defaults (Convention over Configuration)

Spring Boot provides sensible default settings out of the box (default port `8080`, default logging, default HikariCP connection pool) while allowing easy overrides in `application.properties` or `application.yml`.

---

## Spring vs Spring Boot

| Feature | Spring Framework | Spring Boot |
| --- | --- | --- |
| Configuration | Heavy XML or manual Java `@Configuration` | Auto-configuration + minimal properties |
| Server Setup | External server (Tomcat/JBoss) required | Embedded server (Tomcat/Jetty/Undertow) built in |
| Dependency Management | Manual library + compatible version selection | Starter POMs manage compatible versions |
| `web.xml` / `DispatcherServlet` | Must be configured manually | Configured automatically |
| Deployment | Usually packaged as WAR | Usually packaged as executable fat JAR |
| Production Monitoring | Manual setup | Built-in via Spring Boot Actuator |
| Setup Speed | Slower | Very fast (via Spring Initializr) |

---

## How Spring Boot Works

### `@SpringBootApplication`

Every Spring Boot application starts with a main class annotated with `@SpringBootApplication`:

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

`@SpringBootApplication` is a combination of three annotations:

| Annotation | Role |
| --- | --- |
| `@SpringBootConfiguration` | Marks the class as a Spring configuration source (specialized `@Configuration`) |
| `@EnableAutoConfiguration` | Tells Spring Boot to automatically configure beans based on classpath dependencies |
| `@ComponentScan` | Scans the current package and all sub-packages for `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController` |

### Startup Flow (`SpringApplication.run`)

```text
main() calls SpringApplication.run()
        │
        ▼
Create ApplicationContext (IoC Container)
        │
        ▼
Load application.properties / application.yml & active Profiles
        │
        ▼
Component Scan (@Service, @Repository, @RestController, etc.)
        │
        ▼
Auto-Configuration (evaluates @Conditional* annotations)
        │
        ▼
Start Embedded Server (Tomcat on port 8080)
        │
        ▼
Run CommandLineRunner / ApplicationRunner beans
        │
        ▼
Application Ready to Serve Requests
```

### How Auto-Configuration Works Internally

1. Spring Boot reads auto-configuration classes listed in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (in Spring Boot 3.x).
2. Each auto-configuration class uses **conditional annotations** to decide whether to register a bean:
   - `@ConditionalOnClass` — only if a specific class is on the classpath (e.g., `DataSource`, `DispatcherServlet`)
   - `@ConditionalOnMissingBean` — only if the developer has not already defined their own custom bean
   - `@ConditionalOnProperty` — only if a specific property matches in configuration

This means auto-configuration backs off cleanly whenever you define your own bean.

### Bean Scopes & Lifecycle

| Scope | Meaning |
| --- | --- |
| `singleton` (default) | One shared instance per Spring IoC container |
| `prototype` | New instance created every time the bean is requested |
| `request` | One instance per HTTP request (web apps) |
| `session` | One instance per HTTP session (web apps) |

Lifecycle hooks with `@PostConstruct` and `@PreDestroy`:

```java
@Component
public class CacheWarmup {

    @PostConstruct
    public void init() {
        // Runs once after dependency injection completes
        System.out.println("Warming up cache...");
    }

    @PreDestroy
    public void cleanup() {
        // Runs before bean is destroyed on shutdown
        System.out.println("Releasing resources...");
    }
}
```

### Resolving Multiple Beans (`@Primary` & `@Qualifier`)

When an interface has multiple implementations (e.g., `StripePaymentService` and `RazorpayPaymentService`), Spring throws `NoUniqueBeanDefinitionException` unless disambiguated:

```java
@Service
@Primary // Default bean injected when no @Qualifier is specified
public class StripePaymentService implements PaymentService { }

@Service("razorpay")
public class RazorpayPaymentService implements PaymentService { }
```

```java
@Service
public class CheckoutService {
    private final PaymentService paymentService;

    public CheckoutService(@Qualifier("razorpay") PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

### Spring Boot DevTools

Adding `spring-boot-devtools` improves local development productivity:

- **Automatic Restart** when classpath files change
- **LiveReload** browser refresh support
- Disables template caching (Thymeleaf) in dev mode
- Automatically excluded when packaged as a production JAR

### Configuration Priority Order (Highest → Lowest)

When the same property is set in multiple places, Spring Boot resolves conflicts in this order (higher overrides lower):

1. Command-line arguments (`--server.port=9090`)
2. OS environment variables (`SERVER_PORT=9090`)
3. Profile-specific external/packaged files (`application-prod.properties`)
4. Non-profile `application.properties` / `application.yml`
5. `@PropertySource` / default properties (`SpringApplication.setDefaultProperties`)

---

## Project Structure & Starters

### Standard Maven Layout

```text
student-api/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/
    │   │   └── com/example/studentapi/
    │   │       ├── StudentApiApplication.java   <-- Main class (root package)
    │   │       ├── controller/                  <-- REST controllers
    │   │       ├── service/                     <-- Business logic
    │   │       ├── repository/                  <-- Data access (JPA/JDBC)
    │   │       ├── entity/                      <-- Database entities
    │   │       ├── dto/                         <-- Request/Response DTOs
    │   │       ├── exception/                   <-- Custom exceptions & handler
    │   │       └── config/                      <-- Security, CORS, Beans
    │   └── resources/
    │       ├── application.properties           <-- App configuration
    │       ├── static/                          <-- Static CSS/JS/images
    │       └── templates/                       <-- Thymeleaf HTML templates
    └── test/
        └── java/
            └── com/example/studentapi/          <-- Unit & integration tests
```

> **Best Practice:** Always place `StudentApiApplication` in the **root package** (`com.example.studentapi`) so `@ComponentScan` automatically detects all sub-packages.

### Common Starters in `pom.xml`

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.5</version>
</parent>

<dependencies>
    <!-- REST APIs + Spring MVC + Embedded Tomcat + Jackson -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Database ORM using Hibernate & Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- Bean Validation (@NotBlank, @Email, @Valid) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>

    <!-- Health checks & metrics -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- JUnit 5, Mockito, AssertJ, MockMvc -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

---

## Configuration & Profiles

### `application.properties` vs `application.yml`

Both files live in `src/main/resources/` and configure the same properties. Use one style consistently per project.

**`application.properties`:**

```properties
server.port=8081
spring.application.name=student-api

# Database Configuration (MySQL example)
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=root123

# JPA / Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**Equivalent `application.yml`:**

```yaml
server:
  port: 8081

spring:
  application:
    name: student-api
  datasource:
    url: jdbc:mysql://localhost:3306/studentdb
    username: root
    password: root123
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
```

Common `spring.jpa.hibernate.ddl-auto` values:

- `none` — do nothing (recommended in production with Flyway/Liquibase)
- `validate` — verify schema matches entities
- `update` — update tables automatically (good for local dev)
- `create` — drop and recreate schema on startup
- `create-drop` — create on startup, drop on shutdown (good for tests)

### Reading Properties in Java

#### 1. `@Value` (for single values)

```java
@Service
public class AppInfoService {

    @Value("${spring.application.name}")
    private String appName;

    @Value("${app.max-items:10}") // default value = 10 if missing
    private int maxItems;
}
```

#### 2. `@ConfigurationProperties` (for grouped, type-safe config)

```properties
app.mail.host=smtp.gmail.com
app.mail.port=587
```

```java
@Component
@ConfigurationProperties(prefix = "app.mail")
public class MailProperties {
    private String host;
    private int port;
    // getters and setters
}
```

### Spring Profiles (dev / test / prod)

Profiles allow different configurations for different environments.

Files in `src/main/resources/`:

- `application.properties` (common settings)
- `application-dev.properties` (development DB, debug logs)
- `application-prod.properties` (production DB, minimal logs)

Activate a profile:

```properties
spring.profiles.active=dev
```

Or via command line:

```bash
java -jar app.jar --spring.profiles.active=prod
```

You can also restrict beans to a specific profile using `@Profile`:

```java
@Service
@Profile("dev")
public class MockPaymentService implements PaymentService {
    // active only when 'dev' profile is enabled
}
```

### `CommandLineRunner` & `ApplicationRunner`

Used to execute code once right after the Spring Boot application starts (e.g., seeding initial database records).

```java
@Component
public class DataSeeder implements CommandLineRunner {

    @Override
    public void run(String... args) {
        System.out.println("Application started! Initializing data...");
    }
}
```

---

## API & Layered Architecture

### What is an API?

API stands for **Application Programming Interface**. It is a set of rules that allows two software systems to communicate.

Example:

- A React frontend or mobile app sends an HTTP request to a Spring Boot server.
- The server processes the request and returns a JSON response.

### Types of APIs

- Open API (Public)
- Internal API (Private)
- Partner API
- Composite API
- REST API
- SOAP API
- GraphQL API

### What is a REST API?

REST stands for **Representational State Transfer**. It is an architectural style for building stateless web services over HTTP, usually exchanging JSON data.

#### Common HTTP Methods

| Method | Operation | Idempotent? | Example Endpoint |
| --- | --- | --- | --- |
| `GET` | Read resource(s) | Yes | `GET /api/students` |
| `POST` | Create a new resource | No | `POST /api/students` |
| `PUT` | Replace/update full resource | Yes | `PUT /api/students/1` |
| `PATCH` | Update partial resource | No/Depends | `PATCH /api/students/1` |
| `DELETE` | Delete a resource | Yes | `DELETE /api/students/1` |

#### Common HTTP Status Codes

| Status Code | Meaning | Typical Use Case |
| --- | --- | --- |
| `200 OK` | Success | `GET`, `PUT`, `PATCH` succeeded |
| `201 Created` | Resource created | `POST` created a new record |
| `204 No Content` | Success with empty body | `DELETE` succeeded |
| `400 Bad Request` | Invalid input | Validation failed / malformed JSON |
| `401 Unauthorized` | Authentication required | Missing or invalid JWT/credentials |
| `403 Forbidden` | Access denied | Authenticated user lacks role/permission |
| `404 Not Found` | Resource missing | ID does not exist in database |
| `409 Conflict` | Resource conflict | Duplicate email/username |
| `500 Internal Server Error` | Unhandled server error | Unexpected backend failure |

### Standard Layered Architecture

```text
Client (Browser / Postman / React)
        │
        ▼  HTTP Request (JSON)
Controller Layer (@RestController)
  - Maps URLs, extracts params/body, validates input, returns ResponseEntity
        │
        ▼  DTO / Method Call
Service Layer (@Service)
  - Business logic, rules, @Transactional boundaries, DTO <-> Entity mapping
        │
        ▼  Entity / Query
Repository Layer (@Repository / JpaRepository)
  - Communicates with Database via JPA/Hibernate or JDBC
        │
        ▼  SQL
Database (MySQL / PostgreSQL / H2)
```

### `@Controller` vs `@RestController`

- `@Controller`: Used in traditional MVC apps to return a view name (HTML/JSP/Thymeleaf). Requires `@ResponseBody` on methods to return JSON.
- `@RestController`: Combines `@Controller` + `@ResponseBody`. Every method automatically serializes return objects to JSON/XML.

### Request Data Annotations

| Annotation | Extracts From | Example URL / Input |
| --- | --- | --- |
| `@PathVariable` | URL path segment | `/api/students/10` → `@PathVariable Long id` |
| `@RequestParam` | Query string or form data | `/api/students?course=Java` → `@RequestParam String course` |
| `@RequestBody` | JSON body of request | `{"name":"Rahul"}` → `@RequestBody StudentDto dto` |
| `@RequestHeader` | HTTP header | `Authorization: Bearer ...` |

### Using `ResponseEntity<T>`

`ResponseEntity<T>` gives full control over the **HTTP status code**, **headers**, and **response body**:

```java
@GetMapping("/{id}")
public ResponseEntity<Student> getById(@PathVariable Long id) {
    Student student = service.findById(id);
    return ResponseEntity.ok(student); // 200 OK with body
}

@PostMapping
public ResponseEntity<Student> create(@Valid @RequestBody StudentDto dto) {
    Student saved = service.create(dto);
    return ResponseEntity.status(HttpStatus.CREATED).body(saved); // 201 Created
}
```

### Why Use DTOs (Data Transfer Objects)?

Never expose JPA `@Entity` classes directly in API requests/responses in real-world apps because:

- Entities may contain sensitive fields (`password`, `internalNotes`).
- Exposing entities tightly couples your database schema to your API contract.
- Lazy-loaded JPA relationships can cause serialization errors or infinite JSON recursion.

Use **DTOs** (or Java `record` classes in Java 17+) to define exactly what the API accepts and returns:

```java
public record StudentRequestDto(
    @NotBlank(message = "Name is required") String name,
    @Email(message = "Invalid email") String email,
    @NotBlank String course
) {}

public record StudentResponseDto(Long id, String name, String email, String course) {}
```

### Dependency Injection Best Practice (Constructor Injection)

Prefer **constructor injection** over field injection (`@Autowired` on fields):

- Dependencies can be marked `final` (immutability).
- Easier to write plain unit tests without Spring context.
- Immediately detects circular dependencies at startup.

```java
@Service
public class StudentService {

    private final StudentRepository repository;

    // Single constructor: @Autowired is optional in modern Spring
    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

---

## Advanced Web & REST

### 1. CORS Configuration (Cross-Origin Resource Sharing)

Browsers block requests from a frontend (e.g., `http://localhost:5173` or `3000`) to a backend on a different origin (`http://localhost:8080`) unless CORS is enabled.

**Controller-level:**

```java
@CrossOrigin(origins = "http://localhost:5173")
@RestController
@RequestMapping("/api/students")
public class StudentController { }
```

**Global CORS configuration:**

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173", "http://localhost:3000")
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

### 2. Servlet Filters vs Spring Interceptors

```text
Client Request → Servlet Filter (Tomcat/Servlet level) → DispatcherServlet → HandlerInterceptor → Controller
```

| Feature | Filter (`OncePerRequestFilter`) | Interceptor (`HandlerInterceptor`) |
| --- | --- | --- |
| Level | Servlet container (before Spring MVC) | Spring MVC (around Controller execution) |
| Access to Controller/Handler | No | Yes (`HandlerMethod`, `@Controller` metadata) |
| Common Uses | JWT authentication, request/response logging, rate limiting | Auth checks on routes, audit timing, adding model attributes |

Example `HandlerInterceptor`:

```java
@Component
public class RequestTimingInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        req.setAttribute("startTime", System.currentTimeMillis());
        return true; // continue execution
    }

    @Override
    public void afterCompletion(HttpServletRequest req, HttpServletResponse res, Object handler, Exception ex) {
        long start = (long) req.getAttribute("startTime");
        System.out.println(req.getRequestURI() + " took " + (System.currentTimeMillis() - start) + " ms");
    }
}
```

### 3. File Upload & Download (`MultipartFile`)

```java
@PostMapping("/upload")
public ResponseEntity<String> uploadFile(@RequestParam("file") MultipartFile file) throws IOException {
    if (file.isEmpty()) {
        return ResponseEntity.badRequest().body("File is empty");
    }
    Path target = Paths.get("uploads", file.getOriginalFilename());
    Files.createDirectories(target.getParent());
    Files.copy(file.getInputStream(), target, StandardCopyOption.REPLACE_EXISTING);
    return ResponseEntity.ok("Uploaded: " + file.getOriginalFilename());
}
```

Configure max upload size in `application.properties`:

```properties
spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB
```

### 4. Calling External APIs (`RestClient` & `WebClient`)

- **`RestClient`** (introduced in Spring Boot 3.2): Modern synchronous fluent client replacing `RestTemplate`.
- **`WebClient`** (`spring-boot-starter-webflux`): Non-blocking, reactive HTTP client (also works synchronously with `.block()`).

```java
// Synchronous call with RestClient (Spring Boot 3.2+)
RestClient restClient = RestClient.create("https://jsonplaceholder.typicode.com");

PostDto post = restClient.get()
        .uri("/posts/{id}", 1)
        .retrieve()
        .body(PostDto.class);
```

### 5. Swagger / OpenAPI Documentation

Add `springdoc-openapi-starter-webmvc-ui` in `pom.xml` to auto-generate interactive API docs:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>2.6.0</version>
</dependency>
```

Once running, open:

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON spec: `http://localhost:8080/v3/api-docs`
```

---

## Spring Data JPA

Spring Data JPA eliminates boilerplate DAO/JDBC code by automatically generating repository implementations at runtime.

### Core Entity Annotations

```java
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    private String course;

    // Default constructor required by JPA
    public Student() {}

    // Getters and setters
}
```

### Entity Relationships Quick Summary

| Annotation | Relationship | Example |
| --- | --- | --- |
| `@OneToOne` | One record links to one record | `User` ↔ `Profile` |
| `@OneToMany` | One parent has many children | `Department` → `List<Employee>` |
| `@ManyToOne` | Many children belong to one parent (owns FK) | `Employee` → `Department` |
| `@ManyToMany` | Many records relate to many via join table | `Student` ↔ `Course` |

> **Tip:** Default fetch types in JPA: `@ManyToOne` and `@OneToOne` are `EAGER`; `@OneToMany` and `@ManyToMany` are `LAZY`. Usually set `@ManyToOne(fetch = FetchType.LAZY)` for better performance.

#### Example: Bidirectional `@OneToMany` / `@ManyToOne`

```java
@Entity
public class Department {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();
}

@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id") // owns the foreign key column
    private Department department;
}
```

#### Example: `@ManyToMany`

```java
@Entity
public class Course {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;

    @ManyToMany
    @JoinTable(
        name = "student_courses",
        joinColumns = @JoinColumn(name = "course_id"),
        inverseJoinColumns = @JoinColumn(name = "student_id")
    )
    private Set<Student> students = new HashSet<>();
}
```

### The N+1 Query Problem & Solutions

**Problem:** Fetching 10 departments (`1` query) and then accessing `dept.getEmployees()` in a loop fires `10` extra queries (`1 + N` total), hurting database performance.

**Solutions:**

1. **`JOIN FETCH` in JPQL:**

```java
@Query("SELECT d FROM Department d JOIN FETCH d.employees")
List<Department> findAllWithEmployees();
```

2. **`@EntityGraph`:**

```java
@EntityGraph(attributePaths = {"employees"})
List<Department> findAll();
```

### JPA Auditing (`@CreatedDate`, `@LastModifiedDate`)

Automatically track when records are created and updated:

1. Enable auditing on main class or config: `@EnableJpaAuditing`
2. Add `@EntityListeners(AuditingEntityListener.class)` to entity:

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class Auditable {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}
```

### Update / Delete Queries with `@Modifying`

Custom `UPDATE` or `DELETE` JPQL/SQL queries require `@Modifying` and `@Transactional`:

```java
@Modifying
@Transactional
@Query("UPDATE Student s SET s.course = :course WHERE s.id = :id")
int updateCourseById(@Param("id") Long id, @Param("course") String course);
```

### Connection Pooling (HikariCP) & Database Migrations

- **HikariCP** is Spring Boot's default high-performance JDBC connection pool.
- **Flyway / Liquibase**: Version-control database schema changes with SQL migration scripts (e.g., `V1__init.sql`, `V2__add_status.sql` in `src/main/resources/db/migration/`) instead of relying on `ddl-auto=update` in production.

### `JpaRepository` Hierarchy

```text
Repository<T, ID>
    ▲
CrudRepository<T, ID>          (save, findById, findAll, deleteById, count)
    ▲
ListCrudRepository / PagingAndSortingRepository
    ▲
JpaRepository<T, ID>           (adds flush, saveAndFlush, deleteAllInBatch, Pageable support)
```

### Derived Query Methods & `@Query`

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    // 1. Derived query methods (Spring generates SQL from method name)
    Optional<Student> findByEmail(String email);
    List<Student> findByCourseIgnoreCase(String course);
    boolean existsByEmail(String email);

    // 2. Pagination & Sorting
    Page<Student> findByCourse(String course, Pageable pageable);

    // 3. Custom JPQL query (uses Entity & field names, not table/column names)
    @Query("SELECT s FROM Student s WHERE s.name LIKE %:keyword%")
    List<Student> searchByName(@Param("keyword") String keyword);

    // 4. Native SQL query
    @Query(value = "SELECT * FROM students WHERE course = :course", nativeQuery = true)
    List<Student> findNativeByCourse(@Param("course") String course);
}
```

### Pagination Example in Controller

```java
// Request: GET /api/students?page=0&size=5&sort=name,asc
@GetMapping
public Page<Student> getStudents(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "id") String sortBy) {
    Pageable pageable = PageRequest.of(page, size, Sort.by(sortBy).ascending());
    return repository.findAll(pageable);
}
```

### `@Transactional`

Ensures a group of database operations execute atomically: either **all succeed (commit)** or **all fail (rollback)**.

- Placed on `@Service` methods (or class).
- By default, Spring rolls back on **unchecked exceptions (`RuntimeException` / `Error`)**.
- Use `@Transactional(readOnly = true)` for read methods to optimize performance.

---

## Validation & Exception Handling

### Input Validation (`spring-boot-starter-validation`)

Add validation annotations to DTOs and trigger them in the controller using `@Valid`:

```java
public class StudentDto {

    @NotBlank(message = "Name must not be blank")
    @Size(min = 2, max = 50, message = "Name must be 2 to 50 characters")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Please provide a valid email")
    private String email;

    @Min(value = 18, message = "Age must be at least 18")
    private int age;

    // getters and setters
}
```

In the controller:

```java
@PostMapping
public ResponseEntity<Student> create(@Valid @RequestBody StudentDto dto) {
    return ResponseEntity.status(HttpStatus.CREATED).body(service.save(dto));
}
```

### Global Exception Handling (`@RestControllerAdvice`)

Instead of writing `try-catch` blocks in every controller, handle exceptions centrally.

#### 1. Custom Exception

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

#### 2. Error Response Structure

```java
public record ApiError(
    int status,
    String message,
    LocalDateTime timestamp,
    Map<String, String> errors
) {}
```

#### 3. Global Handler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(ResourceNotFoundException ex) {
        ApiError error = new ApiError(
            HttpStatus.NOT_FOUND.value(),
            ex.getMessage(),
            LocalDateTime.now(),
            null
        );
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiError> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> fieldErrors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(err -> fieldErrors.put(err.getField(), err.getDefaultMessage()));

        ApiError error = new ApiError(
            HttpStatus.BAD_REQUEST.value(),
            "Validation failed",
            LocalDateTime.now(),
            fieldErrors
        );
        return ResponseEntity.badRequest().body(error);
    }
}
```

---

## Mini CRUD Project

Complete Spring Boot REST API for **Student Management** using H2 / MySQL and Spring Data JPA.

### 1. Dependencies (`pom.xml`)

Include:
- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-validation`
- `com.h2database:h2` (in-memory DB for quick testing) or `com.mysql:mysql-connector-j`

### 2. Configuration (`application.properties` with H2)

```properties
spring.datasource.url=jdbc:h2:mem:studentdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 3. Entity (`Student.java`)

```java
@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Invalid email format")
    @Column(unique = true, nullable = false)
    private String email;

    @NotBlank(message = "Course is required")
    private String course;

    public Student() {}

    // Getters and Setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getCourse() { return course; }
    public void setCourse(String course) { this.course = course; }
}
```

### 4. Repository (`StudentRepository.java`)

```java
public interface StudentRepository extends JpaRepository<Student, Long> {
    boolean existsByEmail(String email);
}
```

### 5. Service (`StudentService.java`)

```java
@Service
@Transactional
public class StudentService {

    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }

    public Student create(Student student) {
        if (repository.existsByEmail(student.getEmail())) {
            throw new IllegalArgumentException("Email already registered");
        }
        return repository.save(student);
    }

    @Transactional(readOnly = true)
    public List<Student> getAll() {
        return repository.findAll();
    }

    @Transactional(readOnly = true)
    public Student getById(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Student not found with id: " + id));
    }

    public Student update(Long id, Student updated) {
        Student existing = getById(id);
        existing.setName(updated.getName());
        existing.setEmail(updated.getEmail());
        existing.setCourse(updated.getCourse());
        return repository.save(existing);
    }

    public void delete(Long id) {
        Student existing = getById(id);
        repository.delete(existing);
    }
}
```

### 6. Controller (`StudentController.java`)

```java
@RestController
@RequestMapping("/api/students")
public class StudentController {

    private final StudentService service;

    public StudentController(StudentService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<Student> create(@Valid @RequestBody Student student) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.create(student));
    }

    @GetMapping
    public ResponseEntity<List<Student>> getAll() {
        return ResponseEntity.ok(service.getAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<Student> getById(@PathVariable Long id) {
        return ResponseEntity.ok(service.getById(id));
    }

    @PutMapping("/{id}")
    public ResponseEntity<Student> update(@PathVariable Long id, @Valid @RequestBody Student student) {
        return ResponseEntity.ok(service.update(id, student));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 7. Sample Test Request & Response

**Request:** `POST http://localhost:8080/api/students`

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "course": "Spring Boot"
}
```

**Response (`201 Created`):**

```json
{
  "id": 1,
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "course": "Spring Boot"
}
```

---

## AOP, Scheduling, Async & Caching

### 1. Spring AOP (Aspect-Oriented Programming)

AOP separates cross-cutting concerns (logging, execution timing, auditing, security) from business logic.

Add starter: `spring-boot-starter-aop`

```java
@Aspect
@Component
public class LoggingAspect {

    private static final Logger log = LoggerFactory.getLogger(LoggingAspect.class);

    @Around("execution(* com.example.studentapi.service.*.*(..))")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed(); // execute target method
        long elapsed = System.currentTimeMillis() - start;
        log.info("{} executed in {} ms", joinPoint.getSignature().getName(), elapsed);
        return result;
    }
}
```

Common Advice annotations:

- `@Before` — runs before target method
- `@After` — runs after target method (success or exception)
- `@AfterReturning` — runs only when method returns normally
- `@AfterThrowing` — runs when method throws an exception
- `@Around` — wraps method execution (most powerful)

### 2. Task Scheduling (`@Scheduled`)

1. Add `@EnableScheduling` to `@SpringBootApplication` or a `@Configuration` class.
2. Annotate a `void` no-arg method with `@Scheduled`:

```java
@Component
public class CleanupJob {

    @Scheduled(fixedRate = 60000) // every 60 seconds from start
    public void syncCache() { }

    @Scheduled(fixedDelay = 30000) // 30s after previous execution finishes
    public void pollQueue() { }

    @Scheduled(cron = "0 0 2 * * *") // daily at 2:00 AM
    public void nightlyCleanup() { }
}
```

### 3. Asynchronous Methods (`@Async`)

Runs slow tasks (sending emails, generating reports) in a background thread so the HTTP request returns immediately.

1. Add `@EnableAsync` on main/config class.
2. Annotate service method with `@Async` (must be called from another bean, not self-invocation):

```java
@Service
public class EmailService {

    @Async
    public CompletableFuture<Void> sendWelcomeEmail(String email) {
        // runs on separate thread pool
        return CompletableFuture.completedFuture(null);
    }
}
```

### 4. Spring Caching

1. Add `@EnableCaching` on main/config class (uses simple `ConcurrentHashMap` in-memory by default, or Redis via `spring-boot-starter-data-redis`).

```java
@Service
public class ProductService {

    @Cacheable(value = "products", key = "#id")
    public Product getById(Long id) {
        return repository.findById(id).orElseThrow(); // skipped if cached
    }

    @CachePut(value = "products", key = "#product.id")
    public Product update(Product product) {
        return repository.save(product); // updates cache
    }

    @CacheEvict(value = "products", key = "#id")
    public void delete(Long id) {
        repository.deleteById(id); // removes from cache
    }
}
```

---

## Actuator, Logging, Security & Testing

### 1. Spring Boot Actuator

Add `spring-boot-starter-actuator` to expose production monitoring endpoints.

```properties
# Expose health, info, and metrics endpoints
management.endpoints.web.exposure.include=health,info,metrics
management.endpoint.health.show-details=always
```

Key endpoints:

- `GET /actuator/health` — app + DB + disk status (`UP` / `DOWN`)
- `GET /actuator/info` — app metadata
- `GET /actuator/metrics` — JVM memory, CPU, HTTP request metrics

### 2. Logging (SLF4J + Logback)

Spring Boot configures SLF4J with Logback automatically.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {
    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public void placeOrder(Long orderId) {
        log.info("Placing order with id={}", orderId);
    }
}
```

Configure log levels in `application.properties`:

```properties
logging.level.root=INFO
logging.level.com.example.studentapi=DEBUG
logging.file.name=logs/app.log
```

### 3. Spring Security & JWT Authentication

With `spring-boot-starter-security`, all endpoints are secured by default. In Spring Boot 3 / Spring Security 6, configure security via a `SecurityFilterChain` bean (no `WebSecurityConfigurerAdapter`):

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity // enables @PreAuthorize
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;

    public SecurityConfig(JwtAuthFilter jwtAuthFilter) {
        this.jwtAuthFilter = jwtAuthFilter;
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(csrf -> csrf.disable()) // disabled for stateless JWT REST APIs
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**", "/actuator/health", "/swagger-ui/**", "/v3/api-docs/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

JWT Authentication Flow:

```text
1. Client sends POST /api/auth/login (username + password)
2. AuthenticationManager validates via UserDetailsService + BCryptPasswordEncoder
3. Server generates signed JWT (Header.Payload.Signature) and returns it
4. Client sends JWT in every request header: Authorization: Bearer <token>
5. JwtAuthFilter (extends OncePerRequestFilter) verifies JWT signature & expiry
6. JwtAuthFilter populates SecurityContextHolder with user & roles
7. Controller / @PreAuthorize("hasRole('ADMIN')") runs
```

Example `JwtAuthFilter` skeleton:

```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthFilter(JwtService jwtService, UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String authHeader = request.getHeader("Authorization");
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7);
        String username = jwtService.extractUsername(token);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails user = userDetailsService.loadUserByUsername(username);
            if (jwtService.isTokenValid(token, user)) {
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }
        chain.doFilter(request, response);
    }
}
```

### 4. Testing in Spring Boot

| Annotation | What It Loads | Use Case |
| --- | --- | --- |
| `@ExtendWith(MockitoExtension.class)` | No Spring context (fastest) | Pure unit tests for Service logic |
| `@WebMvcTest(StudentController.class)` | Only web/controller layer + `MockMvc` | Testing routes, status codes, validation |
| `@DataJpaTest` | Only JPA entities & repositories + H2 | Testing custom queries & mappings |
| `@SpringBootTest` | Full application context | End-to-end integration testing |

#### Unit Test Example (JUnit 5 + Mockito)

```java
@ExtendWith(MockitoExtension.class)
class StudentServiceTest {

    @Mock
    private StudentRepository repository;

    @InjectMocks
    private StudentService service;

    @Test
    void getById_throwsWhenNotFound() {
        when(repository.findById(99L)).thenReturn(Optional.empty());
        assertThrows(ResourceNotFoundException.class, () -> service.getById(99L));
    }
}
```

#### Controller Test Example (`@WebMvcTest` + `MockMvc`)

```java
@WebMvcTest(StudentController.class)
class StudentControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean // use @MockBean in Spring Boot < 3.4
    private StudentService service;

    @Test
    void getById_returnsOk() throws Exception {
        Student student = new Student();
        student.setId(1L);
        student.setName("Rahul");
        when(service.getById(1L)).thenReturn(student);

        mockMvc.perform(get("/api/students/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.name").value("Rahul"));
    }
}
```

---

## Packaging & Docker

### Running & Building with Maven

```bash
# Run in development
mvn spring-boot:run

# Run tests and build executable fat JAR in target/
mvn clean package

# Run the packaged JAR with a specific profile
java -jar target/student-api-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

Inside the fat JAR, `spring-boot-maven-plugin` packages:

- `BOOT-INF/classes/` — your compiled classes & resources
- `BOOT-INF/lib/` — all dependency JARs (including embedded Tomcat)
- `org/springframework/boot/loader/` — Spring Boot launcher

### Multi-Stage `Dockerfile` for Spring Boot

```dockerfile
# Stage 1: Build JAR
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Lightweight Runtime
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## Monolithic vs Microservices

### Monolithic Architecture

A monolithic application is built and deployed as one single unit containing UI, business logic, and data access in one codebase.

**Benefits:**

- Simple to build, test, and deploy initially
- Low infrastructure and operational cost
- Easier debugging in small/medium projects

**Limitations:**

- Hard to scale individual modules independently
- Slower deployments as codebase grows
- Tight coupling and risk of single point of failure
- Difficult to adopt different tech stacks per module

### Microservices Architecture

Microservices divide an application into small, independent services, where each service owns one business capability and often its own database.

Example (E-Commerce):

- User Service
- Product Service
- Cart Service
- Order Service
- Payment Service
- Notification Service

**Advantages:**

- Independent scaling (scale Payment/Order separately)
- Independent deployment & faster team velocity
- Fault isolation
- Technology flexibility per service

**Disadvantages:**

- Complex distributed management & DevOps
- Network latency between services
- Distributed data consistency challenges (Saga pattern / eventual consistency)
- Harder debugging & tracing across services

### Common Spring Cloud Tools for Microservices

| Need | Tool |
| --- | --- |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway |
| Inter-Service Calls | OpenFeign / `RestClient` / `WebClient` |
| Centralized Config | Spring Cloud Config Server |
| Circuit Breaker / Resilience | Resilience4j |
| Distributed Tracing | Micrometer Tracing + Zipkin |

---

## Interview Questions

### Q1. What is Spring Boot?

Spring Boot is an opinionated Java framework built on top of the Spring Framework. It lets developers build standalone, production-ready applications quickly with auto-configuration, embedded servers, and starter dependencies.

### Q2. What is the difference between Spring and Spring Boot?

Spring requires manual XML/Java configuration, external server setup, and manual dependency version management. Spring Boot builds on Spring and automates configuration, embeds Tomcat/Jetty/Undertow, and provides starter POMs and Actuator.

### Q3. How does `@SpringBootApplication` work?

It is a meta-annotation combining `@SpringBootConfiguration` (marks configuration class), `@EnableAutoConfiguration` (automatically configures beans from classpath dependencies), and `@ComponentScan` (scans current and sub-packages for Spring beans).

### Q4. How does Spring Boot Auto-Configuration work?

Spring Boot checks libraries on the classpath and existing beans in the context using `@Conditional*` annotations (such as `@ConditionalOnClass` and `@ConditionalOnMissingBean`) inside auto-configuration classes listed in `AutoConfiguration.imports`.

### Q5. What are Spring Boot Starter Dependencies?

Starters are curated dependency descriptors (e.g., `spring-boot-starter-web`, `spring-boot-starter-data-jpa`) that bundle all commonly needed libraries with compatible versions so developers avoid version conflicts.

### Q6. What is the difference between `@Controller` and `@RestController`?

`@Controller` is used in MVC applications to return view names (JSP/Thymeleaf), whereas `@RestController` is `@Controller + @ResponseBody` and directly serializes return objects as JSON/XML into the HTTP response body.

### Q7. What is the difference between `@PathVariable` and `@RequestParam`?

- `@PathVariable` extracts values from the URI path (e.g., `/users/{id}` → `/users/5`).
- `@RequestParam` extracts query parameters or form parameters (e.g., `/users?role=admin`).

### Q8. What is `ResponseEntity`?

`ResponseEntity<T>` represents the entire HTTP response: status code, headers, and body. It gives controllers explicit control over returning codes like `200 OK`, `201 Created`, `204 No Content`, or `404 Not Found`.

### Q9. Why is Constructor Injection preferred over Field Injection (`@Autowired`)?

Constructor injection supports `final` immutable fields, makes dependencies explicit, prevents `NullPointerException` when testing without the Spring container, and detects circular dependencies at startup.

### Q10. What is the difference between `application.properties` and `application.yml`?

Both configure Spring Boot properties; `.properties` uses flat `key=value` syntax while `.yml` uses hierarchical indentation and supports multi-document profiles in a single file. If both exist, `.properties` takes precedence over `.yml` for conflicting keys.

### Q11. What are Spring Profiles?

Profiles allow grouping configuration and beans for specific environments (`dev`, `test`, `prod`) using files like `application-dev.properties` and activating them via `spring.profiles.active`.

### Q12. What is the difference between `CrudRepository` and `JpaRepository`?

`CrudRepository` provides basic CRUD operations (`save`, `findById`, `deleteById`). `JpaRepository` extends `CrudRepository` and `PagingAndSortingRepository`, adding pagination, sorting, batch deletes, and `flush()` / `saveAndFlush()`.

### Q13. How do you handle exceptions globally in Spring Boot REST APIs?

Using `@RestControllerAdvice` combined with `@ExceptionHandler` methods to catch specific exceptions (e.g., `ResourceNotFoundException`, `MethodArgumentNotValidException`) and return clean, consistent `ResponseEntity` error objects.

### Q14. What is the difference between `@Valid` and `@Validated`?

`@Valid` is a standard Jakarta Bean Validation annotation used on method parameters or nested fields. `@Validated` is a Spring annotation that additionally supports validation **groups** and class-level method validation on `@Service` classes.

### Q15. What is Spring Boot Actuator?

Actuator provides production-ready management and monitoring endpoints such as `/actuator/health`, `/actuator/metrics`, `/actuator/info`, and `/actuator/env` to inspect a running application.

### Q16. How do you change the default port or context path in Spring Boot?

In `application.properties`:

```properties
server.port=9090
server.servlet.context-path=/api
```

### Q17. What is Monolithic vs Microservices Architecture?

- **Monolithic:** Entire application (UI, business logic, data layer) built and deployed as a single unit.
- **Microservices:** Application split into small, independent, loosely coupled services communicating over APIs, each owning a single business capability.

### Q18. What is the difference between `PUT` and `PATCH`?

`PUT` replaces the entire resource with the new payload (idempotent), while `PATCH` applies a partial update to specific fields of an existing resource.

### Q19. What is the N+1 query problem in JPA and how do you fix it?

When fetching a parent entity (`1` query) and lazily loading its child collection for `N` parents in a loop, Hibernate fires `N` additional queries (`1 + N` total). Fix it using `JOIN FETCH` in JPQL or `@EntityGraph`.

### Q20. What is the difference between a Servlet Filter and a Spring Interceptor?

A Servlet Filter runs at the servlet container level before `DispatcherServlet` (good for JWT auth, CORS, logging). A `HandlerInterceptor` runs inside Spring MVC right before and after controller methods and has access to the `HandlerMethod`.

### Q21. How does `@Transactional` work and what are common pitfalls?

`@Transactional` wraps a method in a database transaction using an AOP proxy, committing on success and rolling back on unchecked `RuntimeException`s. Common pitfalls: calling a `@Transactional` method from inside the same class (self-invocation bypasses the proxy) and expecting rollback on checked exceptions without `rollbackFor`.

### Q22. What is the difference between `@Primary` and `@Qualifier`?

`@Primary` designates a default bean when multiple candidates of the same type exist. `@Qualifier("beanName")` explicitly selects which bean to inject at a specific injection point and takes precedence over `@Primary`.

### Q23. How do `@Cacheable` and `@CacheEvict` work?

`@Cacheable` checks if the method result for a given key is already in cache and returns it without executing the method. `@CacheEvict` removes stale entries from the cache when data is updated or deleted.

### Q24. What is the difference between `@WebMvcTest` and `@SpringBootTest`?

`@WebMvcTest` is a slice test that loads only the web layer (controllers, filters, `MockMvc`) and requires mocking services, making it very fast. `@SpringBootTest` boots the entire application context for full integration testing.

### Q25. How do you make a Spring Boot REST API secure with JWT?

Configure a stateless `SecurityFilterChain` (`SessionCreationPolicy.STATELESS`, CSRF disabled), authenticate login credentials with `AuthenticationManager` and `BCryptPasswordEncoder`, return a signed JWT, and validate `Authorization: Bearer <token>` on each request using a `OncePerRequestFilter` that populates `SecurityContextHolder`.

---

## Final Revision Points

- Spring Boot is built on top of the Spring Framework to create standalone, production-ready applications with minimal configuration.
- `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`.
- Starter dependencies manage compatible library versions automatically; embedded servers (Tomcat by default) remove manual WAR deployment.
- Use **layered architecture**: `Controller → Service → Repository → Database`, passing **DTOs** instead of exposing entities directly.
- Prefer **constructor injection** over `@Autowired` field injection, and use `@Primary` / `@Qualifier` when multiple beans exist.
- Use `JpaRepository` for CRUD, derived queries, `@Query`, `Pageable` pagination, and `JOIN FETCH` / `@EntityGraph` to avoid the N+1 problem.
- Validate inputs with `@Valid` + Jakarta annotations and handle errors centrally with `@RestControllerAdvice`.
- Use `@Aspect` for AOP cross-cutting concerns, `@Scheduled` for cron/interval jobs, `@Async` for background tasks, and `@Cacheable` for caching.
- Secure REST APIs with Spring Security 6 `SecurityFilterChain`, `BCryptPasswordEncoder`, and stateless JWT filters.
- Test fast with Mockito unit tests, `@WebMvcTest`, `@DataJpaTest`, and full `@SpringBootTest` integration tests.
- Monitor apps with **Actuator** (`/actuator/health`, `/actuator/metrics`) and deploy using fat JARs (`mvn clean package`) or multi-stage Docker images.
