Repo link: https://github.com//

Spring Boot

Topics: Framework, JPA, Annotation, Dependency Injection, IoC, JDBC, REST API.

Q1. Framework
Issues

1. There is no `@SpringBootApplication`. This is a shortcut for `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`. Its absence means that no auto-configuration occurs (so no embedded Tomcat, no DispatcherServlet and no DataSource); and no component scanning. Hence the app initiates a blank context and then shuts down, or does not operate as a Spring Boot web app.
2. Required imports are missing: `org.springframework.boot.SpringApplication` and `org.springframework.boot.autoconfigure.SpringBootApplication`. This leads to a compilation issue.
Solution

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

It is also good practice to include the `args` parameter to respect command line properties.

Q2. Annotation - Stereotype
Issues

1. Although annotated with `@Repository`, `OrderService` is business logic and should have `@Service` instead. `@Repository` is for the persistence layer, and includes extra functionality for translating persistence exceptions.
2. `OrderRepository` lacks a stereotype annotation (`@Repository` or `@Component`). Thus it will never be recognised as a bean via component scanning. Consequently, injection raises `NoSuchBeanDefinitionException` (encapsulated within `UnsatisfiedDependencyException`).
3. Additional issues: lack of imports for `List`, `ArrayList` and `Autowired`. Furthermore, field injection is not recommended – constructor injection is preferable.
Solution

```java
@Service
public class OrderService {

private final OrderRepository orderRepository;

public OrderService(OrderRepository orderRepository) {
this.orderRepository = orderRepository;
}

public List findAll() {
return orderRepository.findAll();
}
}

@Repository
public class OrderRepository {
public List findAll() { return new ArrayList<>(); }
}
```

Q3. Dependency Injection
Issue

A runtime `NullPointerException` is raised (initially shown as `BeanInstantiationException` when the app is initialised).
Cause

An object is instantiated using its constructor. Field injection then occurs. As part of the constructor, `gateway.init()` is executed. However at this point, `gateway` remains `null`.

Solution 1: Constructor injection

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

Solution 2: Post-Construction callback (`@PostConstruct`)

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

Q4. Dependency Injection - Ambiguity
Issue

A `NoUniqueBeanDefinitionException` is raised within `UnsatisfiedDependencyException` when the app is initialised. It states that although one bean was expected, two were found: ‘emailNotifier’ and ‘smsNotifier’.
Cause

There are two beans that conform to the `Notifier` interface. Since the constructor expects a parameter of this interface type, Spring cannot determine which to inject.

Solution 1: Include `@Primary` on the default implementation.

```java
@Component
@Primary
public class EmailNotifier implements Notifier { ... }
```

Solution 2: Add `@Qualifier` to the injection site.

```java
@Service
public class AlertService {
private final Notifier notifier;

public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
this.notifier = notifier;
}
}
```

Other suitable solutions include specifying the parameter name to match the bean (e.g. `Notifier emailNotifier`) or injecting a list or map of `Notifier`s to leverage all beans.

Q5. IoC - Configuration
Issue

`ReportService` instantiates its own dependency using `new AppConfig().dataSource()`. Rather than the container configuring this dependency, the class is doing so itself – hence violating IoC.

Why this circumvents the container and produces non-singleton objects

- `new AppConfig()` is simply an object and not the CGLIB proxied Spring-managed `@Configuration` class. Consequently, singleton behaviour for `@Bean`s is not enforced.
- A new instance of `HikariDataSource` is instantiated every time; thus a new connection pool is generated each time. This causes connection and thread leakage.
- The self-instanced object is not managed by Spring. Therefore it lacks lifecycle callbacks (such as `close()` and destruction processes on shutdown), property injection and post-processing.
- Testing and mocking this object can also be challenging.
Solution

Allow the container to inject the Spring-managed singleton.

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

Note: The original line `new HikariDataSource()` does not contain JDBC URL or credentials information. For Spring Boot, arguably the easiest option is to set `spring.datasource.` properties and allow auto-configuration to establish the connection pool.

Q6. JPA - Entities
Issues

1. Absence of `@Id`. All entities require a primary key. Failure to include this triggers a Hibernate exception: `AnnotationException: No identifier specified for entity`.
2. No semicolon following ‘private String email’.
3. Lack of JPA imports including `jakarta.persistence.Entity`, `Id`, `Column`, etc. (`javax.persistence.` in Boot 2.x).
4. No `@GeneratedValue` on the entity’s key. Manual allocation of IDs would therefore be necessary.
5. No getters and setters. While not strictly necessary for field-based access, these are essential for typical usage, JSON conversion and for Spring Data.
6. Only the ‘email’ property is annotated with `@Column`. Although this functions correctly, it is better to explicitly map attributes and also to add a `@Table` annotation. Further, the entity requires an ‘age’ attribute for Q7’s query.
Solution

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

Q7. JPA - Repository
Issues

1. `StudentRepository` is defined as a class which extends another. Spring Data repositories should be interfaces and so an interface should extend another interface.
2. `@Repository` is redundant. Spring Data automatically generates a proxy for the repository implementation.
3. The second generic argument representing the ID type is absent from `JpaRepository`. It should be `JpaRepository`.
4. The method `findByNameAndAge(String name)` has only one parameter, yet the derived query requires two (one for each property referenced in the method name). Spring Data initiates an error when the app starts concerning the number of parameters, or raises an `IllegalArgumentException`. Moreover, the `Student` class must have an ‘age’ property.
Solution

```java
public interface StudentRepository extends JpaRepository {

List findByNameAndAge(String name, int age);
}
```

Q8. JDBC
Significant issues

1. SQL injection vulnerability. User-supplied values are directly concatenated into the query e.g., `city = '"" + city + ""'`. Malicious input such as `' OR '1'='1'` can cause the query to return all records. Even more nefarious data can alter or delete data.
2. Failure to close resources. `Connection`, `Statement` and `ResultSet` are never closed. During high demand this will deplete the connection pool and/or the database.

Solution 1: JDBC with `PreparedStatement` and try-with-resources

```java
public List getNames(String city) throws SQLException {
String sql = "SELECT name FROM users WHERE city = ?";
List names = new ArrayList<>();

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

Solution 2: Spring’s `JdbcTemplate` (provides parameter binding and resource closing functionality).

```java
@Repository
public class UserDao {

private final JdbcTemplate jdbcTemplate;

public UserDao(JdbcTemplate jdbcTemplate) {
this.jdbcTemplate = jdbcTemplate;
}

public List getNames(String city) {
return jdbcTemplate.queryForList(
"SELECT name FROM users WHERE city = ?", String.class, city);
}
}
```

Q9. REST API - Controller
Issues

1. Annotation confusion between `@Controller` and `@RestController`. If `@Controller` is used, Spring interprets the returned `User` object as a view name and attempts to locate a template for it. This can lead to an error or 404. To achieve JSON output, `@RestController` (or `@ResponseBody` on methods) should be used.
2. The `getUser(Long id)` method lacks `@PathVariable`. Consequently, the `{id}` path variable is not associated with the method parameter. Invoking `GET /api/users/5`, for example, will result in `id = null` since Spring recognises unannotated parameters as optional query string parameters (`?id=`).
3. The `create(User user)` method does not include `@RequestBody`. Therefore Spring attempts to bind parameters using either form or query-string mechanisms (`@ModelAttribute`). The JSON body is consequently disregarded and the `User` object has either empty or default field values.
4. Further enhancements: Return a `ResponseEntity` containing an appropriate HTTP status code (for example, 201 Created for POST, and 404 if an object is not located) and utilise constructor injection.
Solution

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

Q10. REST API - HTTP and Error Management
Issues

1. Improper management of Optional. When a product is not found, `repo.findById(id).get()` raises a `NoSuchElementException` – which gets converted into a `500 Internal Server Error`. Yet a 404 Not Found status should be issued for absent resources.
2. Incorrect HTTP verb and path for deletion. By including a verb in the path and using POST, `@PostMapping("/delete/{id}")` does not adhere to REST principles. The correct approach is to send a DELETE request to `/api/products/{id}`.
3. Inappropriate response and status codes. The delete method currently provides a simple textual response of ‘deleted’, alongside a 200 OK status. Ideally, a 204 No Content (or 200 OK with a substantive response body) should be issued. Additionally, a 404 status must be returned if the product is not found. Likewise, invoking `deleteById` for a non-existent id may raise an exception (historically, `EmptyResultDataAccessException` in older Spring Data versions). Therefore, it is advisable to first verify whether the requested product exists.

Additional issue: Prefer constructor injection over field-level `@Autowired`.
Solution

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

private final ProductRepository repo;

public ProductController(ProductRepository repo) {
this.repo = repo;
}

@GetMapping("/{id}")
public ResponseEntity get(@PathVariable Long id) {
return repo.findById(id)
.map(ResponseEntity::ok)
.orElse(ResponseEntity.notFound().build());
}

@DeleteMapping("/{id}")
public ResponseEntity delete(@PathVariable Long id) {
if (!repo.existsById(id)) {
return ResponseEntity.notFound().build();
}
repo.deleteById(id);
return ResponseEntity.noContent().build();   // 204
}
}
```

As an alternative, a bespoke `ResourceNotFoundException` can be raised (with `@ResponseStatus(HttpStatus.NOT_FOUND)`) from `orElseThrow(...)` and subsequently handled by a `@RestControllerAdvice`.
