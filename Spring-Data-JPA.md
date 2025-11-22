# Spring Data JPA

## تعریف و کاربرد

Spring Data JPA بخشی از پروژه Spring Data است که دسترسی به داده‌ها را با استفاده از Java Persistence API (JPA) ساده‌سازی
می‌کند. این ماژول با کاهش کد boilerplate، امکان کار با دیتابیس‌های رابطه‌ای را به صورت بسیار ساده‌تر فراهم می‌کند.

### ویژگی‌های اصلی:

- **Repository Abstraction**: کاهش کدهای تکراری با استفاده از Repository Pattern
- **Query Methods**: ایجاد query با نام متد
- **Custom Queries**: پشتیبانی از JPQL و Native Queries
- **Pagination & Sorting**: پشتیبانی داخلی از صفحه‌بندی و مرتب‌سازی
- **Auditing**: ردیابی تغییرات خودکار

### موارد استفاده:

- اپلیکیشن‌های CRUD
- سیستم‌های مدیریت محتوا
- اپلیکیشن‌های E-Commerce
- سیستم‌های مدیریت کاربران
- هر اپلیکیشنی که نیاز به ذخیره‌سازی داده در دیتابیس رابطه‌ای دارد

## نحوه کار

Spring Data JPA با استفاده از Proxy Pattern و Reflection کار می‌کند. وقتی شما یک interface از `JpaRepository` را extend
می‌کنید، Spring به صورت خودکار implementation آن را ایجاد می‌کند.

### اجزای اصلی:

1. **Entity**: کلاس‌های Java که با جدول دیتابیس map می‌شوند
2. **Repository**: interface‌هایی که عملیات دیتابیس را تعریف می‌کنند
3. **EntityManager**: رابط اصلی JPA برای مدیریت entity‌ها
4. **Transaction Management**: مدیریت تراکنش‌ها

## نحوه استفاده

### 1. ساختار پروژه

```
spring-data-jpa/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/jpa/
│   │   │       ├── SpringDataJpaApplication.java
│   │   │       ├── entity/
│   │   │       │   └── User.java
│   │   │       ├── repository/
│   │   │       │   └── UserRepository.java
│   │   │       └── controller/
│   │   │           └── UserController.java
│   │   └── resources/
│   │       └── application.yml
├── pom.xml
└── Dockerfile
```

### 2. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
    </dependency>
</dependencies>
```

### 3. ایجاد Entity

```java
@Entity
@Table(name = "users")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false)
    private String name;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    private Integer age;
}
```

### 4. ایجاد Repository

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    // Query Methods
    Optional<User> findByEmail(String email);
    List<User> findByAgeGreaterThan(Integer age);
    List<User> findByNameContaining(String name);
    
    // Custom Query
    @Query("SELECT u FROM User u WHERE u.age BETWEEN :min AND :max")
    List<User> findUsersByAgeRange(@Param("min") Integer min, @Param("max") Integer max);
}
```

### 5. استفاده در Controller

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @Autowired
    private UserRepository userRepository;
    
    @GetMapping
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }
    
    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        return userRepository.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    @PostMapping
    public User createUser(@RequestBody User user) {
        return userRepository.save(user);
    }
    
    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User user) {
        return userRepository.findById(id)
                .map(existingUser -> {
                    existingUser.setName(user.getName());
                    existingUser.setEmail(user.getEmail());
                    existingUser.setAge(user.getAge());
                    return ResponseEntity.ok(userRepository.save(existingUser));
                })
                .orElse(ResponseEntity.notFound().build());
    }
    
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        userRepository.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

### 6. پیکربندی (application.yml)

```yaml
spring:
  datasource:
    url: jdbc:h2:tcp://h2-database:9092/~/testdb
    driver-class-name: org.h2.Driver
    username: sa
    password: 
  h2:
    console:
      enabled: true
      path: /h2-console
  jpa:
    hibernate:
      ddl-auto: update  # create, update, validate, none
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.H2Dialect
```

### 7. اجرای پروژه

```bash
# با Maven
mvn spring-boot:run

# با Docker
docker-compose up -d h2-database
mvn clean package
docker build -t spring-data-jpa .
docker run -p 8081:8081 --network spring-network spring-data-jpa
```

## مثال‌های پیشرفته

### مثال 1: Pagination و Sorting

```java
@GetMapping("/page")
public Page<User> getUsersWithPagination(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "id") String sortBy) {
    return userRepository.findAll(
        PageRequest.of(page, size, Sort.by(sortBy))
    );
}
```

### مثال 2: Specification برای Dynamic Queries

```java
public interface UserRepository extends JpaRepository<User, Long>, JpaSpecificationExecutor<User> {
}

// استفاده
Specification<User> spec = (root, query, cb) -> {
    List<Predicate> predicates = new ArrayList<>();
    if (name != null) {
        predicates.add(cb.like(root.get("name"), "%" + name + "%"));
    }
    if (minAge != null) {
        predicates.add(cb.greaterThanOrEqualTo(root.get("age"), minAge));
    }
    return cb.and(predicates.toArray(new Predicate[0]));
};

List<User> users = userRepository.findAll(spec);
```

### مثال 3: Auditing (ردیابی تغییرات)

```java
@Entity
@EntityListeners(AuditingEntityListener.class)
public class User {
    // ...
    
    @CreatedDate
    private LocalDateTime createdAt;
    
    @LastModifiedDate
    private LocalDateTime updatedAt;
    
    @CreatedBy
    private String createdBy;
    
    @LastModifiedBy
    private String updatedBy;
}

// فعال‌سازی در Configuration
@Configuration
@EnableJpaAuditing
public class JpaConfig {
    @Bean
    public AuditorAware<String> auditorProvider() {
        return () -> Optional.of("system"); // یا از SecurityContext
    }
}
```

### مثال 4: Relationship (ارتباطات)

```java
@Entity
public class User {
    @Id
    @GeneratedValue
    private Long id;
    
    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
    private List<Order> orders;
}

@Entity
public class Order {
    @Id
    @GeneratedValue
    private Long id;
    
    @ManyToOne
    @JoinColumn(name = "user_id")
    private User user;
}
```

## نکات مهم

1. **Lazy vs Eager Loading**:
    - `@OneToMany` به صورت پیش‌فرض Lazy است
    - `@ManyToOne` به صورت پیش‌فرض Eager است

2. **N+1 Problem**:
    - از `@EntityGraph` یا `JOIN FETCH` استفاده کنید

3. **Transaction Management**:
    - متدهای Repository به صورت خودکار در transaction اجرا می‌شوند
    - برای متدهای custom از `@Transactional` استفاده کنید

4. **Performance**:
    - از `@BatchSize` برای بهینه‌سازی استفاده کنید
    - از `@QueryHints` برای تنظیمات Hibernate استفاده کنید

## عیب‌یابی

### مشکل: Entity پیدا نمی‌شود

```java
@SpringBootApplication
@EntityScan("com.springboot.jpa.entity")  // اضافه کنید
public class SpringDataJpaApplication {
    // ...
}
```

### مشکل: LazyInitializationException

```java
// از @Transactional استفاده کنید
@Transactional(readOnly = true)
public User getUserWithOrders(Long id) {
    return userRepository.findById(id).orElse(null);
}
```

## منابع بیشتر

- [مستندات Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [JPA Specification](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html)

