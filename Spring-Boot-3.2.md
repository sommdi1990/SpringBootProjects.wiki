# Spring Boot 3.2

## تاریخ انتشار

نوامبر ۲۰۲۳

## بررسی کلی

Spring Boot 3.2 نسخه‌ای است که بر بهبود عملکرد، Native Image support و توسعه تجربه توسعه‌دهنده تمرکز دارد. این نسخه شامل
بهبودهای قابل توجهی در زمینه Virtual Threads (Project Loom) و Virtual Threads support است.

## ویژگی‌های کلیدی

### 1. Virtual Threads Support (Java 21+)

- پشتیبانی از Virtual Threads (Project Loom)
- بهبود در concurrency
- کاهش overhead در thread management
- پشتیبانی در Tomcat, Jetty, Undertow

### 2. بهبود Native Image

- بهبود قابل توجه در GraalVM Native Image
- کاهش build time
- بهبود در runtime performance
- پشتیبانی بهتر از reflection

### 3. Spring Framework 6.1

- به‌روزرسانی به Spring Framework 6.1
- بهبود در AOT compilation
- بهبود در dependency injection

### 4. Observability

- Micrometer 1.12+
- بهبود در OpenTelemetry
- بهبود در Tracing
- Metrics بهتر

### 5. Security

- Spring Security 6.2
- بهبود در OAuth2
- بهبود در JWT
- امنیت بهتر

### 6. Data Access

- بهبود در Spring Data
- بهبود در R2DBC
- Hibernate 6.4
- بهبود در connection pooling

### 7. Docker Compose

- بهبود در Docker Compose integration
- پشتیبانی بهتر از profiles
- بهبود در lifecycle management

### 8. Build Tools

- بهبود در Maven Plugin
- بهبود در Gradle Plugin
- بهبود در build performance

## ویژگی‌های جدید

### Virtual Threads Configuration

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

```java
@Configuration
public class VirtualThreadConfig {
    
    @Bean
    public TomcatProtocolHandlerCustomizer<?> protocolHandlerVirtualThreadExecutorCustomizer() {
        return protocolHandler -> {
            protocolHandler.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        };
    }
}
```

### Improved Docker Compose Profiles

```yaml
spring:
  docker:
    compose:
      profiles:
        active: dev
      file: compose-${spring.profiles.active}.yaml
```

### Better Native Image Support

```properties
# native-image.properties
spring.native.mode=native
spring.aot.enabled=true
# بهبود در handling
spring.native.build-args=--enable-preview
```

## بهبودهای Performance

### با Virtual Threads (Java 21+)

- بهبود ۲۰-۵۰٪ در throughput برای I/O-bound workloads
- کاهش memory footprint برای threads
- بهبود در scalability

### Startup Time

- بهبود ۱۰-۱۵٪ نسبت به 3.1
- بهبود در Native Image startup (۳۰-۵۰٪ سریع‌تر)

### Memory Usage

- کاهش ۱۰-۱۵٪ در memory footprint
- بهبود در Native Image memory (کاهش ۲۰-۳۰٪)

### Runtime Performance

- بهبود ۱۰-۲۰٪ در throughput
- بهبود در garbage collection

## تغییرات مهم

### Java Version Support

- پشتیبانی کامل از Java 21
- Virtual Threads support (Java 21+)
- همچنان حداقل Java 17

### Breaking Changes

- تغییرات minimal
- اکثراً backward compatible

### Deprecations

- برخی APIs برای نسخه‌های بعدی

## مثال‌های استفاده

### Virtual Threads با Spring MVC

```java
@RestController
public class AsyncController {
    
    @GetMapping("/async")
    public CompletableFuture<String> async() {
        return CompletableFuture.supplyAsync(() -> {
            // استفاده از Virtual Thread
            return "Result";
        });
    }
}
```

### Virtual Threads با @Async

```java
@Configuration
@EnableAsync
public class AsyncConfig {
    
    @Bean
    public AsyncTaskExecutor applicationTaskExecutor() {
        return new TaskExecutorAdapter(Executors.newVirtualThreadPerTaskExecutor());
    }
}
```

### Improved Observability

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
  metrics:
    export:
      prometheus:
        enabled: true
```

## Migration Notes

### از Spring Boot 3.1

1. **بروزرسانی Dependencies**
    - بروزرسانی ساده

2. **Virtual Threads (اختیاری)**
    - استفاده از Virtual Threads در Java 21+

3. **بروزرسانی Tests**
    - تست‌های کامل

## مزایا

- ✅ Virtual Threads support (جدید و قوی)
- ✅ بهبود قابل توجه Native Image
- ✅ بهبود performance
- ✅ بهبود Docker Compose
- ✅ Observability بهتر

## معایب

- ⚠️ Virtual Threads نیاز به Java 21+ دارد
- ⚠️ برخی dependencies ممکن است نیاز به بروزرسانی داشته باشند

## Benchmarks

### Virtual Threads Performance

- **Throughput**: بهبود ۲۰-۵۰٪ برای I/O-bound
- **Memory**: کاهش ۵۰-۷۰٪ در thread memory
- **Scalability**: بهبود قابل توجه

### Native Image

- **Startup**: ۵۰-۸۰٪ سریع‌تر
- **Memory**: ۵۰-۷۰٪ کمتر
- **Build Time**: بهبود ۲۰-۳۰٪

## مقایسه با نسخه‌های قبلی

### نسبت به Spring Boot 3.1

- Virtual Threads support (جدید)
- بهبود Native Image
- بهبود performance

### نسبت به Spring Boot 3.0

- بهبود ۳۰-۴۰٪ در startup
- بهبود ۲۰-۳۰٪ در performance
- Native Image stable تر

## منابع بیشتر

- [Spring Boot 3.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)
- [Spring Boot 3.2 Reference Documentation](https://docs.spring.io/spring-boot/docs/3.2.x/reference/html/)
- [Virtual Threads in Spring Boot](https://spring.io/blog/2023/09/16/virtual-threads-in-spring-boot)

