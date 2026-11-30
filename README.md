GitHub Repo: https://github.com/<your-username>/<your-repo-name>

# Spring Boot Cognitive Skills Assessment: Answers

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API

---

## Q1. Framework Basics (Main Class)

**Errors**

1. The class has no `@SpringBootApplication`. This annotation combines `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`. Without it there is no auto-configuration (no embedded Tomcat, no `DispatcherServlet`, no DataSource) and no component scanning, so the app starts an empty context and exits, or fails to behave as a Boot web app.
2. Missing imports: `org.springframework.boot.SpringApplication` and `org.springframework.boot.autoconfigure.SpringBootApplication`, which causes a compile error.

**Fix**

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

Passing `args` is also good practice so command-line properties are honored.

---

## Q2. Annotation: Stereotypes

**Problems**

1. `OrderService` is annotated with `@Repository`, but it is a business-logic class and should use `@Service`. `@Repository` is meant for the persistence layer (it also adds persistence exception translation).
2. `OrderRepository` has no stereotype annotation (`@Repository`/`@Component`), so component scanning never registers it as a bean. Injection fails with `NoSuchBeanDefinitionException` (wrapped in `UnsatisfiedDependencyException`).
3. Minor: missing imports (`List`, `ArrayList`, `Autowired`). Field injection is also discouraged in favor of constructor injection.

**Fix**

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() { return new ArrayList<>(); }
}
```

---

## Q3. Dependency Injection

**Runtime error:** `NullPointerException` (surfaced as `BeanInstantiationException` during startup).

**Why:** Spring creates the object by calling the constructor first, and only afterwards performs field injection. When the constructor runs `gateway.init()`, `gateway` is still `null`.

**Fix 1: Constructor injection**

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        this.gateway.init();   // dependency is already available
    }
}
```

**Fix 2: Lifecycle callback (`@PostConstruct`)**

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct   // jakarta.annotation.PostConstruct (javax.* on Boot 2.x)
    public void init() {
        gateway.init();   // runs after injection is complete
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException`. It is thrown inside `UnsatisfiedDependencyException` at startup, with the message "expected single matching bean but found 2: emailNotifier, smsNotifier".

**Cause:** Two beans implement `Notifier`, and the constructor parameter is typed as the interface, so Spring cannot decide which one to inject.

**Fix 1: `@Primary` on the default implementation**

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

**Fix 2: `@Qualifier` at the injection point**

```java
@Service
public class AlertService {
    private final Notifier notifier;

    public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
        this.notifier = notifier;
    }
}
```

Other valid options: name the parameter after the bean (`Notifier emailNotifier`), or inject `List<Notifier>` / `Map<String, Notifier>` to use all of them.

---

## Q5. IoC: Bean Configuration

**What violates IoC:** `ReportService` creates its own dependency with `new AppConfig().dataSource()`. Instead of the container supplying the dependency, the class takes control of creating it.

**Why this bypasses the container / creates multiple instances**

- `new AppConfig()` is a plain object, not the Spring-managed CGLIB-proxied `@Configuration` class, so `@Bean` singleton semantics are not applied.
- Every call creates a **new** `HikariDataSource` (a new connection pool each time), which leaks connections and threads.
- The manually created object is not managed by Spring. It has no lifecycle callbacks (no `close()`/destroy on shutdown), no property binding, and no post-processing.
- It is hard to test or replace with a mock.

**Fix:** let the container inject the managed singleton bean.

```java
@Configuration
public class AppConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://localhost:5432/mydb");
        ds.setUsername("user");
        ds.setPassword("pass");
        return ds;
    }
}

@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

Note: the original `new HikariDataSource()` has no JDBC URL or credentials configured. In Spring Boot, the simplest approach is to define `spring.datasource.*` properties and let auto-configuration create the pool.

---

## Q6. JPA: Entity Mapping

**Errors**

1. **No `@Id`.** Every entity needs a primary key, otherwise Hibernate throws `AnnotationException: No identifier specified for entity`.
2. **Syntax error:** missing semicolon after `private String email`.
3. **Missing JPA imports** (`jakarta.persistence.Entity`, `Id`, `Column`, etc.; `javax.persistence.*` on Boot 2.x).
4. No `@GeneratedValue` for the key, so the id would have to be assigned manually.
5. No getters/setters. They are not strictly required with field access, but they are needed for normal use, JSON serialization, and Spring Data.
6. Inconsistent mapping: only `email` has `@Column`. This works, but explicit mappings (and `@Table`) are cleaner. The entity also needs an `age` field for Q7's query.

**Fix**

```java
import jakarta.persistence.*;

@Entity
@Table(name = "students")
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "name")
    private String name;

    @Column(name = "email")
    private String email;

    @Column(name = "age")
    private int age;

    public Student() {}

    // getters and setters
    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }
}
```

---

## Q7. JPA: Repository

**Errors**

1. `StudentRepository` is declared as a **class** with `extends`. Spring Data repositories must be **interfaces**, and an interface extends another interface.
2. `@Repository` is unnecessary. Spring Data creates the implementation proxy automatically.
3. `JpaRepository<Student>` is missing the second generic parameter (the ID type): it must be `JpaRepository<Student, Long>`.
4. `findByNameAndAge(String name)` has one parameter, but the derived query needs two (one per property in the method name). Spring Data fails at startup with an error about the parameter count / `IllegalArgumentException`. `Student` must also have an `age` property.

**Fix**

```java
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, int age);
}
```

---

## Q8. JDBC

**Two major problems**

1. **SQL injection (security).** The query concatenates user input: `city = '" + city + "'`. An input like `' OR '1'='1` returns every row, and worse input can modify or drop data.
2. **Resource leak.** `Connection`, `Statement` and `ResultSet` are never closed. Under load this exhausts the connection pool or database.

**Fix 1: Plain JDBC with `PreparedStatement` and try-with-resources**

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {

        ps.setString(1, city);

        try (ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**Fix 2: Spring `JdbcTemplate`** (handles parameter binding and resource cleanup)

```java
@Repository
public class UserDao {

    private final JdbcTemplate jdbcTemplate;

    public UserDao(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<String> getNames(String city) {
        return jdbcTemplate.queryForList(
            "SELECT name FROM users WHERE city = ?", String.class, city);
    }
}
```

---

## Q9. REST API: Controller

**Errors**

1. **`@Controller` instead of `@RestController`.** With `@Controller`, the returned `User` is treated as a view name and Spring tries to resolve a template, which results in an error or 404 instead of JSON. The fix is `@RestController`, or `@ResponseBody` on each method.
2. **`getUser(Long id)` has no `@PathVariable`.** The `{id}` in the URL is not bound to the parameter, so `GET /api/users/5` passes `id = null` (Spring treats the unannotated parameter as an optional query param `?id=`).
3. **`create(User user)` has no `@RequestBody`.** Without it, Spring tries form/query-parameter binding (`@ModelAttribute`), so the JSON body is ignored and the `User` has empty or default fields.
4. Design improvements: return `ResponseEntity` with proper status (`201 Created` for POST, `404` if not found), and use constructor injection.

**Fix**

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Three problems**

1. **Unsafe Optional handling.** `repo.findById(id).get()` throws `NoSuchElementException` when the product doesn't exist, which becomes a `500 Internal Server Error`. A missing resource should return `404 Not Found`.
2. **Wrong HTTP method and URI convention for deletion.** `@PostMapping("/delete/{id}")` puts a verb in the URI and uses POST. REST uses `DELETE /api/products/{id}`.
3. **Wrong response and status codes.** The delete endpoint returns the plain string `"deleted"` with `200 OK`. It should return `204 No Content` (or `200` with a meaningful body), and `404` if the product doesn't exist. Also, `deleteById` on a missing id may throw (`EmptyResultDataAccessException` in older Spring Data), so check existence first.

Minor: use constructor injection instead of field `@Autowired`.

**Fix**

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();   // 204
    }
}
```

Alternative for centralized error handling: throw a custom `ResourceNotFoundException` (annotated with `@ResponseStatus(HttpStatus.NOT_FOUND)`) from `orElseThrow(...)` and handle it in a `@RestControllerAdvice`.
