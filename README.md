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
