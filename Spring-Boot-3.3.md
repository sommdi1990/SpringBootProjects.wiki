# Spring Boot 3.3

## تاریخ انتشار

می ۲۰۲۴

## بررسی کلی

Spring Boot 3.3 آخرین نسخه اصلی Spring Boot است که شامل بهبودهای عملکرد، پایداری و ویژگی‌های جدید می‌شود. این نسخه بر
روی تجربه توسعه‌دهنده، Native Image support و بهبودهای incremental تمرکز دارد.

## ویژگی‌های کلیدی

### 1. بهبود Native Image

- بهبود بیشتر در GraalVM Native Image
- کاهش build time
- بهبود در runtime performance
- پشتیبانی بهتر از reflection و resources
- بهبود در AOT compilation

### 2. Spring Framework 6.1.x

- به‌روزرسانی به آخرین نسخه Spring Framework 6.1
- بهبود در AOT
- رفع باگ‌ها
- بهبود در dependency injection

### 3. Virtual Threads (Java 21+)

- بهبود در Virtual Threads support
- بهینه‌سازی بیشتر
- بهبود در integration با Spring MVC و WebFlux

### 4. Observability

- Micrometer 1.13+
- بهبود در OpenTelemetry
- بهبود در Tracing و Metrics
- پشتیبانی بهتر از Context Propagation

### 5. Security

- Spring Security 6.3
- بهبود در OAuth2
- بهبود در JWT handling
- امنیت بهتر و performance بهتر

### 6. Data Access

- بهبود در Spring Data
- بهبود در R2DBC
- Hibernate 6.5
- بهبود در connection pooling
- بهبود در transaction management

### 7. Docker Compose

- بهبود بیشتر در Docker Compose integration
- پشتیبانی بهتر از multiple compose files
- بهبود در service discovery

### 8. Build Tools

- بهبود در Maven Plugin
- بهبود در Gradle Plugin
- بهبود در build performance
- بهبود در dependency management

### 9. Developer Experience

- بهبود در DevTools
- بهبود در error messages
- بهبود در documentation
- بهبود در IDE support

### 10. Performance

- بهبود در startup time
- بهبود در memory usage
- بهبود در runtime performance
- بهبود در garbage collection

## ویژگی‌های جدید

### Improved Native Image Configuration

```properties
# native-image.properties
spring.native.mode=native
spring.aot.enabled=true
# بهبود در resource handling
spring.native.build-args=--enable-preview,--initialize-at-build-time
```

### Enhanced Docker Compose

```yaml
spring:
  docker:
    compose:
      enabled: true
      files:
        - compose-dev.yaml
        - compose-services.yaml
      profiles:
        active: dev
```

### Better Error Messages

```java
// بهبود در error messages برای debugging بهتر
@RestController
public class ImprovedController {
    // خطاهای واضح‌تر
}
```

### Enhanced Observability

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
      headers:
        authorization: Bearer token
  metrics:
    export:
      prometheus:
        enabled: true
      cloudwatch:
        enabled: false
```

## بهبودهای Performance

### Startup Time

- بهبود ۱۰-۲۰٪ نسبت به 3.2
- Native Image: بهبود ۳۰-۶۰٪ نسبت به 3.0
- بهبود در class loading

### Memory Usage

- کاهش ۱۰-۲۰٪ در memory footprint
- Native Image: کاهش ۵۰-۷۰٪ نسبت به JVM
- بهبود در garbage collection

### Runtime Performance

- بهبود ۱۰-۲۰٪ در throughput
- بهبود در Virtual Threads performance
- بهبود در I/O operations

### Build Time

- بهبود ۱۰-۲۰٪ در build time
- بهبود در dependency resolution
- بهبود در Native Image build time

## تغییرات مهم

### Breaking Changes

- تغییرات minimal
- اکثراً backward compatible

### Deprecations

- برخی APIs برای نسخه‌های بعدی منسوخ شده
- توصیه به migration

### New Features

- بهبود Native Image (جدید)
- بهبود Docker Compose (جدید)
- بهبود Observability (جدید)

## مثال‌های استفاده

### Enhanced Virtual Threads

```java
@Configuration
public class VirtualThreadConfig {
    
    @Bean
    @ConditionalOnProperty(
        name = "spring.threads.virtual.enabled",
        havingValue = "true"
    )
    public TomcatProtocolHandlerCustomizer<?> virtualThreadExecutorCustomizer() {
        return protocolHandler -> {
            protocolHandler.setExecutor(
                Executors.newVirtualThreadPerTaskExecutor()
            );
        };
    }
}
```

### Improved Docker Compose with Profiles

```yaml
# compose-dev.yaml
services:
  postgres:
    image: postgres:16
    profiles:
      - dev
    environment:
      POSTGRES_PASSWORD: dev-password

# compose-prod.yaml
services:
  postgres:
    image: postgres:16
    profiles:
      - prod
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
```

### Better Observability

```java
@RestController
public class ObservableController {
    
    private final MeterRegistry registry;
    private final Tracer tracer;
    
    @GetMapping("/observable")
    public String observable() {
        Span span = tracer.nextSpan().name("observable-operation").start();
        try (Tracer.SpanInScope ws = tracer.withSpanInScope(span)) {
            // عملیات
            return "Result";
        } finally {
            span.end();
        }
    }
}
```

## Migration Notes

### از Spring Boot 3.2

1. **بروزرسانی Dependencies**
    - بروزرسانی ساده dependencies

2. **بررسی Native Image**
    - استفاده از بهبودهای Native Image

3. **بروزرسانی Tests**
    - تست‌های کامل

## مزایا

- ✅ آخرین نسخه Spring Boot
- ✅ بهبود Native Image (stable و production-ready)
- ✅ بهبود performance
- ✅ بهبود Developer Experience
- ✅ Observability بهتر
- ✅ پایداری بیشتر

## معایب

- ⚠️ نیاز به Java 17+ (حداقل)
- ⚠️ Virtual Threads نیاز به Java 21+ دارد
- ⚠️ برخی dependencies قدیمی ممکن است compatible نباشند

## Benchmarks

### Startup Time

- **JVM**: بهبود ۱۰-۲۰٪ نسبت به 3.2
- **Native Image**: ۵۰-۸۰٪ سریع‌تر از JVM
- **Virtual Threads**: بهبود در scalability

### Memory Usage

- **JVM**: کاهش ۱۰-۲۰٪
- **Native Image**: ۵۰-۷۰٪ کمتر از JVM
- **Virtual Threads**: کاهش ۵۰-۷۰٪ در thread memory

### Runtime Performance

- **Throughput**: بهبود ۱۰-۲۰٪
- **I/O-bound**: بهبود ۲۰-۵۰٪ با Virtual Threads
- **CPU-bound**: بهبود ۵-۱۰٪

## مقایسه با نسخه‌های قبلی

### نسبت به Spring Boot 3.2

- بهبود Native Image
- بهبود performance
- بهبود Developer Experience

### نسبت به Spring Boot 3.0

- بهبود ۴۰-۵۰٪ در startup
- بهبود ۳۰-۴۰٪ در performance
- Native Image production-ready

### نسبت به Spring Boot 2.7

- بهبود ۵۰-۷۰٪ در startup
- بهبود ۴۰-۵۰٪ در performance
- Native Image support (جدید)
- Virtual Threads support (جدید)

## توصیه‌های Migration

### از Spring Boot 2.x

1. بروزرسانی به Java 17+
2. تغییر javax.* به jakarta.*
3. بروزرسانی dependencies
4. تست‌های کامل

### از Spring Boot 3.0/3.1

1. بروزرسانی ساده dependencies
2. استفاده از بهبودهای جدید
3. تست‌های کامل

## منابع بیشتر

- [Spring Boot 3.3 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.3-Release-Notes)
- [Spring Boot 3.3 Reference Documentation](https://docs.spring.io/spring-boot/docs/3.3.x/reference/html/)
- [Spring Boot Blog](https://spring.io/blog)

