# Q1. Framework



As opposed to using the @SpringBootApplication annotation which encompasses @Configuration, @EnableAutoConfiguration and @ComponentScan together, neither auto-configuration (including embedded Tomcat, DispatcherServlet and DataSource) nor component scanning is taking place. Subsequently, an empty context is instantiated and destroyed, or the web Spring Boot app does not even start.



The classes org.springframework.boot.SpringApplication and org.springframework.boot.autoconfigure.SpringBootApplication are also not imported. So, a compilation error occurs.



## Solution

```

package com.example.demo;



import org.springframework.boot.SpringApplication;



import org.springframework.boot.autoconfigure.SpringBootApplication;



@SpringBootApplication



public class DemoApplication {



public static void main(String[] args) {



SpringApplication.run(DemoApplication.class, args);



}



}



It is also good practice to include the args argument in order to recognise command line properties.

```

# Q2. Annotation – Stereotype



Despite being annotated with @Repository, OrderService is actually a service and ought to be annotated with @Service. In contrast, @Repository is concerned with data access and has enhanced exception handling functionality.



OrderRepository is not stereotyped. It will therefore never be recognised as a bean during component scanning. Consequently, a NoSuchBeanDefinitionException (nested within UnsatisfiedDependencyException) is thrown as it cannot be injected.



Also, the classes List, ArrayList and Autowired are not imported. It is not advisable to inject properties; constructor injection is to be favoured.



## Solution

```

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

# Q3. Dependency Injection



At startup, a NullPointerException (initially presented as a BeanInstantiationException) is encountered.



Explanation



An object is initially instantiated using a constructor. Field injection is then carried out. Within the constructor, gateway.init() is executed. But the gateway variable remains null at this point.



## Solution 1: Constructor injection

```

@Service



public class PaymentService {



private final PaymentGateway gateway;



public PaymentService(PaymentGateway gateway) {



this.gateway = gateway;



this.gateway.init();   // dependency is already available



}



}



## Solution 2: Post-construction (@PostConstruct)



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

# Q4. Dependency Injection – Ambiguity



When a Spring Boot app is started, a NoUniqueBeanDefinitionException (nested within an UnsatisfiedDependencyException) is generated. This is because Spring has detected and is attempting to inject two beans, namely, ‘emailNotifier’ and ‘smsNotifier’, even though only one was expected.



Explanation



Two beans exist which realise the Notifier interface. Since the constructor is expecting a parameter of this interface type, Spring is unable to determine which bean to inject.



## Solution 1: Apply the @Primary annotation to the default bean.

```

@Component



@Primary



public class EmailNotifier implements Notifier { ... }



## Solution 2: Include the @Qualifier annotation at the point of injection.



@Service



public class AlertService {



private final Notifier notifier;



public AlertService(@Qualifier("smsNotifier") Notifier notifier) {



this.notifier = notifier;



}



}
```
Alternatively, the parameter name can be defined to match the bean name (for example, Notifier emailNotifier). Also, a list or map of Notifiers could be injected so that all beans can be accessed.



# Q5. IoC – Configuration



Unlike in other instances where the IoC container is responsible for dependency injection, ReportService instantiates its dependency explicitly by calling new AppConfig().dataSource(). Therefore, IoC is not being respected here.



Why this avoids IoC and leads to non-singleton objects



The new AppConfig() instance is a plain object and not the CGLIB proxied Spring-Managed @Configuration class. Consequently, there is no assurance that @Beans will be singletons.



Every time, a new HikariDataSource is instantiated. Therefore, a new connection pool is established. There is a risk of connections and threads becoming leaked.



As the object has been instantiated independently, it is not managed by Spring. Lifecycle related functions (such as close()) and destruction actions on application shutdown are thus not accessible. Neither is property injection and post-processing available.



In addition, such objects can be challenging to test and mock.



## Solution

```


Allow the IoC container to inject the singleton Spring-managed object.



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



Note: The JDBC URL and login information are absent from the new HikariDataSource() line. For Spring Boot, arguably the easiest option is to define spring.datasource. properties so that auto-configuration can establish the connection pool.

```

# Q6. JPA – Entities



No @Id



Entities must possess a primary key. Otherwise, Hibernate will raise an exception stating: AnnotationException: No identifier found for entity.



No semicolon following the private String email line.



There are no imports for JPA annotations such as Entity, Id and Column (or for javax.persistence. in Boot 2.x).



Furthermore, there is no @GeneratedValue annotation for the entity’s key. Manual entry of IDs would then be necessary.



No getters or setters



Whilst not strictly essential for property access, they are fundamental for general use, JSON conversion and for Spring Data. Only the email property is annotated with @Column. Although this is functional, it is preferable to explicitly state how properties should be mapped. A @Table annotation should also be included. Plus, so that Q7’s query can be executed, the entity should also have an age property.



## Solution

```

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

# Q7. JPA – Repository



StudentRepository is a class, yet Spring Data repositories should be interfaces. Therefore, an interface should extend another interface.



The @Repository annotation is unnecessary. Spring Data automatically generates a proxy for the repository implementation.
The second generic type denoting the ID is absent from the JpaRepository. The correct generic type is JpaRepository.



In the findByNameAndAge(String name) method, there is just one parameter. However, the query inferred from the method name has two properties (one for each property name mentioned in the method). Spring recognises this and on app start-up throws an error concerning the mismatch in the number of parameters. Or, it will generate an IllegalArgumentException. Also, the Student class must include an age property.



## Solution

```

public interface StudentRepository extends JpaRepository {



List findByNameAndAge(String name, int age);



}

```

# Q8. JDBC



Main concerns



SQL injection is a concern. User inputs are directly concatenated into SQL statements e.g., city = '"" + city + "". Individuals can input text such as ' OR '1'='1’ which causes all records to be returned. Indeed, even more nefarious data can be used to alter or delete data.



Database resources (connections, Statements and ResultSet) are not closed. During high usage, this will deplete the connection and/or database pool.



## Solution 1: JDBC and PreparedStatement with try-with-resources

```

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



Solution 2: Spring’s JdbcTemplate which encompasses parameter binding and resource closing.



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

# Q9. REST API – Controller



Uncertainty regarding @Controller and @RestController



Should @Controller be used, Spring will interpret the returned User object as a view and endeavour to locate a template for it. An error or 404 may be raised. To return JSON, @RestController (or alternatively @ResponseBody for specific methods) should be used.



There is no @PathVariable annotation for the getUser(Long id) method. Thus, the method parameter is not associated with the {id} path variable. For instance, if a GET request is issued to /api/users/5, then the id will be null. Spring views un-annotated method arguments as optional query string parameters (?id=).



As there is no @RequestBody annotation for the create(User user) method, Spring endeavours to bind parameters via form or query string mechanisms (@ModelAttribute). Consequently, the JSON body is disregarded and the User object will have empty or default property values.



Additional enhancements consist of returning a ResponseEntity containing suitable HTTP status codes. For example, 201 Created should be returned for a POST request. Furthermore, if an object cannot be located, then 404 Not Found should be issued. Constructor injection should also be favoured.



## Solution

```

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

# Q10. REST API – Http and Error Handling



Improper management of Optional.



repo.findById(id).get() generates a NoSuchElementException if the product is not found. This is converted into a 500 Internal Server Error. Yet, a 404 Not Found status should be issued when resources are not available.
Incorrect HTTP verb and endpoint for deletion. By appending a verb to an endpoint and employing a POST method, the @PostMapping("/delete/{id}") does not adhere to RESTful principles. Rather, a DELETE request should be issued to /api/products/{id}.



Inappropriate responses and status codes.



Currently, the delete method returns the simple text ‘deleted’ along with a 200 OK status. Ideally, either 204 No Content (or 200 OK with pertinent response content) should be sent. Again, if the requested product is unavailable then 404 status should be issued. Also, deleteById may raise an exception for an absent id (traditionally, previously Spring Data versions would raise an EmptyResultDataAccessException). Thus, it is prudent to verify that the relevant product exists before deleting it.



Moreover, constructor injection should be preferred to field injection using @Autowired.



## Solution

```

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



return ResponseEntity.noContent().build();   // 402



}



}
```
