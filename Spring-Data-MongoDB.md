# Spring Data MongoDB

## تعریف و کاربرد

Spring Data MongoDB یکپارچگی با MongoDB را فراهم می‌کند و امکان کار با دیتابیس NoSQL را به صورت ساده فراهم می‌کند.

### ویژگی‌های اصلی:

- Repository Support
- Query Methods
- GridFS Support

## نحوه استفاده

### 1. وابستگی‌ها

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

### 2. پیکربندی

```yaml
spring:
  data:
    mongodb:
      uri: mongodb://admin:admin123@localhost:27017/testdb
```

### 3. استفاده

```java
@Document(collection = "users")
public class User {
    @Id
    private String id;
    private String name;
    private String email;
}

public interface UserRepository extends MongoRepository<User, String> {
    List<User> findByName(String name);
}
```

## منابع بیشتر

- [مستندات Spring Data MongoDB](https://spring.io/projects/spring-data-mongodb)

