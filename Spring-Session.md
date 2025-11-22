# Spring Session

## تعریف و کاربرد

Spring Session یک راه‌حل برای مدیریت session در اپلیکیشن‌های توزیع‌شده است. این پروژه امکان ذخیره‌سازی session در یک
store مرکزی (مانند Redis) را فراهم می‌کند و از session‌های مبتنی بر cookie مستقل است.

### ویژگی‌های اصلی:

- **Distributed Sessions**: session‌های توزیع‌شده
- **Multiple Storage**: پشتیبانی از Redis, JDBC, MongoDB
- **REST API Support**: پشتیبانی از REST API با header-based sessions
- **Clustering**: پشتیبانی از clustering

### موارد استفاده:

- میکروسرویس‌ها
- Load Balancing
- High Availability
- Session Clustering

## نحوه کار

Spring Session با جایگزین کردن HttpSession با یک implementation سفارشی کار می‌کند که session data را در یک store مرکزی (
مثل Redis) ذخیره می‌کند.

## نحوه استفاده

### 1. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.session</groupId>
        <artifactId>spring-session-data-redis</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-redis</artifactId>
    </dependency>
</dependencies>
```

### 2. پیکربندی

```java
@Configuration
@EnableRedisHttpSession
public class SessionConfig {
    
    @Bean
    public RedisConnectionFactory connectionFactory() {
        return new LettuceConnectionFactory("localhost", 6379);
    }
}
```

### 3. استفاده در Controller

```java
@RestController
@RequestMapping("/api/session")
public class SessionController {
    
    @GetMapping("/set")
    public String setSession(HttpSession session) {
        session.setAttribute("username", "user123");
        return "Session set";
    }
    
    @GetMapping("/get")
    public String getSession(HttpSession session) {
        return (String) session.getAttribute("username");
    }
}
```

### 4. پیکربندی (application.yml)

```yaml
spring:
  session:
    store-type: redis
  redis:
    host: localhost
    port: 6379
```

## منابع بیشتر

- [مستندات Spring Session](https://spring.io/projects/spring-session)

