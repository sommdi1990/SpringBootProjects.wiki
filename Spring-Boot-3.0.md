# Spring Boot 3.0

## تاریخ انتشار

نوامبر ۲۰۲۲

## بررسی کلی

Spring Boot 3.0 یک نسخه تحول‌آفرین و مهم است که تغییرات بنیادینی در معماری و الزامات به همراه دارد. این نسخه بر اساس
Spring Framework 6.0 ساخته شده و نیاز به Java 17+ دارد. این نسخه با تمرکز بر روی Native Image و بهبود عملکرد، یک جهش
بزرگ محسوب می‌شود.

## ویژگی‌های کلیدی

### 1. Java 17+ Required

- **حداقل Java 17** مورد نیاز است
- استفاده کامل از ویژگی‌های Java 17 مانند Records, Pattern Matching, Sealed Classes
- پشتیبانی از Java 19 و 20

### 2. Spring Framework 6.0

- پشتیبانی کامل از Native Image
- بهبود در AOT (Ahead-of-Time) compilation
- برنامه‌نویسی تابعی بهبود یافته

### 3. Jakarta EE 9+

- تغییر از `javax.*` به `jakarta.*`
- پشتیبانی کامل از Jakarta EE 9 و 10
- Migration path واضح از Java EE

### 4. Native Image Support (Experimental)

- پشتیبانی از GraalVM Native Image
- کاهش قابل توجه startup time
- کاهش memory footprint
- استفاده از Spring AOT

### 5. Observability

- Micrometer 1.10+
- بهبود در Tracing
- پشتیبانی بهتر از OpenTelemetry
- Metrics و Observability یکپارچه

### 6. Security

- Spring Security 6.0
- بهبود در OAuth2 Resource Server
- پشتیبانی بهتر از OAuth2 Client
- بهبود در JWT handling

### 7. Data Access

- بهبود در Spring Data
- پشتیبانی بهتر از R2DBC
- بهبود در Connection Pooling
- Hibernate 6.x

### 8. Web

- Spring MVC 6.0
- بهبود در WebFlux
- پشتیبانی بهتر از HTTP/3 (آماده‌سازی)
- بهبود در Error Handling

## تغییرات Breaking Changes

### 1. Java Version

- حداقل Java 17 (Java 8 و 11 دیگر پشتیبانی نمی‌شوند)

### 2. Jakarta EE Migration

- تمام `javax.*` به `jakarta.*` تغییر کرده
- تغییرات در imports و dependencies

### 3. Spring Framework 6

- تغییرات در API
- بهبود در dependency injection
- تغییرات در AOP

### 4. Properties

- تغییر برخی property names
- ساختار جدید configuration

### 5. Actuator

- تغییرات در endpoints
- بهبود در security

## مثال‌های استفاده

### Jakarta EE Migration

```java
// قبلاً (Spring Boot 2.x)
import javax.persistence.Entity;
import javax.validation.Valid;

// حالا (Spring Boot 3.0)
import jakarta.persistence.Entity;
import jakarta.validation.Valid;
```

### Native Image Configuration

```xml
<plugin>
    <groupId>org.graalvm.buildtools</groupId>
    <artifactId>native-maven-plugin</artifactId>
    <executions>
        <execution>
            <id>build-native</id>
            <phase>package</phase>
            <goals>
                <goal>compile-no-fork</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

### Records in Configuration

```java
@ConfigurationProperties(prefix = "app")
public record AppConfig(
    String name,
    int version,
    List<String> features
) {}
```

### Problem Details (RFC 7807)

```java
@RestController
@ControllerAdvice
public class GlobalExceptionHandler {
    
    @ExceptionHandler(EntityNotFoundException.class)
    ProblemDetail handleNotFound(EntityNotFoundException ex) {
        ProblemDetail problemDetail = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, ex.getMessage());
        problemDetail.setTitle("Entity Not Found");
        return problemDetail;
    }
}
```

## Migration Guide

### مراحل اصلی مهاجرت

1. **بروزرسانی Java**
   ```bash
   # حداقل Java 17 نیاز است
   java -version
   ```

2. **تغییر Imports**
   ```bash
   # استفاده از script برای تغییر javax.* به jakarta.*
   find . -type f -name "*.java" -exec sed -i 's/javax\./jakarta./g' {} +
   ```

3. **بروزرسانی Dependencies**
   ```xml
   <parent>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-parent</artifactId>
       <version>3.0.0</version>
   </parent>
   ```

4. **بررسی Properties**
    - بررسی و بروزرسانی application.properties
    - استفاده از Migration Guide

5. **تست‌های کامل**
    - اجرای تمام تست‌ها
    - بررسی compatibility

## مزایا

- ✅ بهبود قابل توجه عملکرد
- ✅ Native Image support (startup سریع‌تر)
- ✅ Java 17+ features
- ✅ Jakarta EE 9+ compliance
- ✅ Observability بهتر
- ✅ امنیت بهتر

## معایب

- ⚠️ Breaking changes زیاد
- ⚠️ نیاز به Java 17+ (ممکن است مشکل ساز باشد)
- ⚠️ نیاز به تغییر کدهای موجود (javax به jakarta)
- ⚠️ برخی dependencies قدیمی ممکن است compatible نباشند

## Performance Improvements

### Startup Time

- بهبود ۲۰-۳۰٪ در startup time
- با Native Image: بهبود ۵۰-۸۰٪

### Memory Usage

- کاهش ۱۰-۲۰٪ در memory footprint
- با Native Image: کاهش ۵۰-۷۰٪

### Runtime Performance

- بهبود ۵-۱۰٪ در throughput
- بهبود در garbage collection

## منابع بیشتر

- [Spring Boot 3.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Release-Notes)
- [Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)
- [Spring Boot 3.0 Reference Documentation](https://docs.spring.io/spring-boot/docs/3.0.x/reference/html/)

