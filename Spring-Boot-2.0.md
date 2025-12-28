# Spring Boot 2.0

## تاریخ انتشار

مارس ۲۰۱۸

## بررسی کلی

Spring Boot 2.0 یک نسخه مهم و تحول‌آفرین بود که تغییرات اساسی در معماری و عملکرد به همراه داشت. این نسخه بر اساس Spring
Framework 5.0 ساخته شد و بهبودهای قابل توجهی در زمینه عملکرد، امنیت و قابلیت‌های جدید ارائه داد.

## ویژگی‌های کلیدی

### 1. پشتیبانی از Java 8 و 9

- حداقل Java 8 مورد نیاز است
- پشتیبانی کامل از Java 9
- استفاده از ویژگی‌های مدرن Java

### 2. Spring Framework 5.0

- پشتیبانی از Reactive Programming با WebFlux
- برنامه‌نویسی تابعی با Kotlin
- بهبود در Annotation Processing

### 3. Actuator 2.0

- بازطراحی کامل Actuator
- استفاده از Micrometer برای metrics
- پشتیبانی از HTTP endpoints به جای JMX
- Health Indicators جدید

### 4. Security

- Spring Security 5.0
- بهبود در OAuth2
- پشتیبانی از OAuth2 Resource Server
- بهینه‌سازی در CSRF protection

### 5. Data Access

- بهبود در Spring Data
- پشتیبانی بهتر از NoSQL databases
- Reactive Repositories
- بهبود در JPA/Hibernate

### 6. Configuration

- پشتیبانی از Kotlin DSL
- بهبود در Property Binding
- Configuration Processor بهبود یافته

### 7. Testing

- JUnit 5 پشتیبانی شده
- بهبود در TestContainers
- MockMvc بهبود یافته

## تغییرات مهم

### تغییرات Breaking Changes

1. **پیکربندی Actuator**
    - تغییر endpoint paths
    - نیاز به explicit exposure

2. **Properties**
    - تغییر نام برخی properties
    - ساختار جدید برای configuration

3. **Minimum Java Version**
    - حداقل Java 8

4. **Embedded Container**
    - بهبود در Tomcat 8.5
    - Jetty 9.4
    - Undertow 1.4

## مثال‌های استفاده

### Actuator 2.0 Configuration

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
  endpoint:
    health:
      show-details: always
```

### Reactive WebFlux

```java
@RestController
public class ReactiveController {
    
    @GetMapping("/flux")
    public Flux<String> getFlux() {
        return Flux.just("Hello", "World")
                   .delayElements(Duration.ofSeconds(1));
    }
}
```

### Micrometer Metrics

```java
@Service
public class MetricsService {
    
    private final Counter requestCounter;
    
    public MetricsService(MeterRegistry registry) {
        this.requestCounter = Counter.builder("requests.total")
            .description("Total requests")
            .register(registry);
    }
    
    public void incrementRequest() {
        requestCounter.increment();
    }
}
```

## Migration Guide

برای مهاجرت از Spring Boot 1.x به 2.0:

1. **بروزرسانی Java**
    - حداقل Java 8

2. **بروزرسانی Dependencies**
    - بروزرسانی تمام dependencies

3. **تغییر Actuator Configuration**
    - تغییر configuration به فرمت جدید

4. **بررسی Properties**
    - بررسی و بروزرسانی properties

## مزایا

- ✅ بهبود عملکرد قابل توجه
- ✅ پشتیبانی از Reactive Programming
- ✅ Actuator قوی‌تر و انعطاف‌پذیرتر
- ✅ امنیت بهتر
- ✅ پشتیبانی از Java 9+

## معایب

- ⚠️ Breaking changes زیاد
- ⚠️ نیاز به Java 8+
- ⚠️ نیاز به بروزرسانی کدهای قدیمی

## منابع بیشتر

- [Spring Boot 2.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.0-Release-Notes)
- [Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.0-Migration-Guide)
- [What's New in Spring Boot 2.0](https://spring.io/blog/2018/03/01/spring-boot-2-0-goes-ga)

