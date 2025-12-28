# Spring Boot 3.1

## تاریخ انتشار

می ۲۰۲۳

## بررسی کلی

Spring Boot 3.1 اولین نسخه بعد از Spring Boot 3.0 است که بهبودهای تدریجی، رفع باگ‌ها و ویژگی‌های جدیدی را ارائه می‌دهد.
این نسخه بر روی پایداری و بهبود تجربه توسعه‌دهنده تمرکز دارد.

## ویژگی‌های کلیدی

### 1. بهبود Native Image

- پشتیبانی بهتر از GraalVM Native Image
- بهبود در build time
- رفع باگ‌های Native Image
- پشتیبانی بهتر از reflection

### 2. Docker Compose Integration

- پشتیبانی native از Docker Compose
- راه‌اندازی خودکار services
- بهبود در development workflow

### 3. Testcontainers Integration

- بهبود در integration با Testcontainers
- پشتیبانی بهتر برای testing
- کاهش complexity در test setup

### 4. Spring Framework 6.0.x

- به‌روزرسانی به آخرین نسخه Spring Framework 6.0
- بهبود در AOT compilation
- رفع باگ‌ها

### 5. Observability

- بهبود در Micrometer
- پشتیبانی بهتر از OpenTelemetry
- بهبود در Tracing و Metrics

### 6. Security

- Spring Security 6.1
- بهبود در OAuth2
- بهبود در JWT handling
- امنیت بهتر

### 7. Data Access

- بهبود در Spring Data
- بهبود در R2DBC
- بهبود در connection pooling
- Hibernate 6.2

### 8. Web

- بهبود در Spring MVC
- بهبود در WebFlux
- بهبود در Error Handling

## ویژگی‌های جدید

### Docker Compose Support

```yaml
# compose.yaml در root project
services:
  postgres:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: password
```

```yaml
# application.yml
spring:
  docker:
    compose:
      enabled: true
      file: compose.yaml
```

### Testcontainers at Development Time

```java
@Testcontainers
@SpringBootTest
class IntegrationTest {
    
    @Container
    static PostgreSQLContainer<?> postgres = 
        new PostgreSQLContainer<>("postgres:15");
}
```

### Improved Native Image Configuration

```properties
# native-image.properties
# بهبود در handling reflection
spring.native.mode=native
spring.aot.enabled=true
```

## بهبودهای Performance

### Startup Time

- بهبود ۵-۱۰٪ نسبت به 3.0
- بهبود در class loading

### Memory Usage

- کاهش ۵-۱۰٪ در memory footprint

### Build Time

- بهبود در build time
- بهینه‌سازی در dependency resolution

## تغییرات مهم

### Deprecations

- برخی APIs برای نسخه‌های بعدی منسوخ شده‌اند

### New Features

- Docker Compose integration (جدید)
- بهبود Testcontainers support (جدید)
- بهبود Native Image support

## مثال‌های استفاده

### Docker Compose Configuration

```yaml
spring:
  docker:
    compose:
      enabled: true
      lifecycle-management: start_and_stop
      start:
        command: up
        timeout: 60s
      stop:
        command: down
        timeout: 10s
```

### Improved Error Handling

```java
@RestController
@ControllerAdvice
public class ErrorHandler {
    
    @ExceptionHandler
    ResponseEntity<ProblemDetail> handleException(Exception ex) {
        ProblemDetail problemDetail = ProblemDetail.forStatus(
            HttpStatus.INTERNAL_SERVER_ERROR);
        problemDetail.setDetail(ex.getMessage());
        return ResponseEntity.of(problemDetail).build();
    }
}
```

## Migration Notes

### از Spring Boot 3.0

1. **بروزرسانی Dependencies**
    - بروزرسانی ساده dependencies

2. **بررسی Docker Compose**
    - استفاده از feature جدید Docker Compose

3. **بروزرسانی Tests**
    - استفاده از Testcontainers improvements

## مزایا

- ✅ بهبود Native Image support
- ✅ Docker Compose integration (جدید و مفید)
- ✅ بهبود Testcontainers
- ✅ بهبود performance
- ✅ پایداری بیشتر

## معایب

- ⚠️ برخی breaking changes جزئی
- ⚠️ نیاز به Java 17+ همچنان

## مقایسه با Spring Boot 3.0

### بهبودها

- Docker Compose support (جدید)
- بهبود Native Image
- بهبود Testcontainers
- رفع باگ‌ها

### تغییرات

- تغییرات minimal و backward compatible
- بهبودهای incremental

## منابع بیشتر

- [Spring Boot 3.1 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.1-Release-Notes)
- [Spring Boot 3.1 Reference Documentation](https://docs.spring.io/spring-boot/docs/3.1.x/reference/html/)

