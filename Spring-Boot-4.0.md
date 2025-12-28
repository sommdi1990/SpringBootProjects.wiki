# Spring Boot 4.0

## تاریخ انتشار

نوامبر ۲۰۲۴

## بررسی کلی

Spring Boot 4.0 یک نسخه تحول‌آفرین و پیشرفته است که بر بهبود عملکرد، Native Image support و تجربه توسعه‌دهنده تمرکز
دارد. این نسخه شامل به‌روزرسانی‌های اساسی در Spring Framework، Micrometer 2.x و بهبودهای قابل توجه در AOT compilation
است.

## ویژگی‌های کلیدی

### 1. Java 17+ Required

- **حداقل Java 17** مورد نیاز است (همانند 3.x)
- پشتیبانی کامل از Java 21 و 22
- استفاده بهینه از ویژگی‌های مدرن Java

### 2. Spring Framework 6.2

- به‌روزرسانی به Spring Framework 6.2
- بهبود قابل توجه در AOT (Ahead-of-Time) compilation
- بهینه‌سازی بیشتر در dependency injection
- بهبود در برنامه‌نویسی تابعی

### 3. Micrometer 2.x

- به‌روزرسانی به **Micrometer 2.x** (تغییر بزرگ)
- بهبود در Observability
- بهبود در Metrics collection
- بهبود در Tracing و OpenTelemetry integration
- پشتیبانی بهتر از Context Propagation

### 4. Native Image (Production-Ready)

- Native Image کاملاً production-ready
- بهبود قابل توجه در build time
- بهبود در runtime performance
- پشتیبانی بهتر از reflection و resources
- بهبود در AOT compilation

### 5. HTTP Client جدید

- **HTTP Client اعلامی** و مدرن (مشابه OpenFeign)
- پشتیبانی از declarative HTTP interfaces
- بهبود در REST client usage
- ساده‌سازی communication با external services

### 6. بهبود Observability

- ادغام عمیق با Micrometer 2.x
- بهبود در OpenTelemetry
- بهبود در Prometheus و Grafana integration
- Metrics و Tracing بهتر
- Context Propagation بهبود یافته

### 7. Virtual Threads (Java 21+)

- بهبود بیشتر در Virtual Threads support
- بهینه‌سازی کامل
- بهبود در integration با Spring MVC و WebFlux
- پشتیبانی بهتر از I/O-bound workloads

### 8. Security

- Spring Security 6.3+
- بهبود در OAuth2
- بهبود در JWT handling
- امنیت بهتر و performance بهتر
- بهبود در authentication flows

### 9. Data Access

- بهبود در Spring Data
- بهبود در R2DBC
- Hibernate 6.5+
- بهبود در connection pooling
- بهبود در transaction management

### 10. Configuration

- بهبود در Auto-Configuration (ماژولارتر)
- پیکربندی خودکار بهینه‌تر
- بارگذاری lazy برای configuration های سنگین
- بهبود در Configuration Properties

### 11. Developer Experience

- بهبود در DevTools
- بهبود در error messages
- بهبود در IDE support
- مستندات بهتر

## تغییرات Breaking Changes

### 1. Micrometer 2.x Migration

- تغییر API از Micrometer 1.x به 2.x
- نیاز به بروزرسانی کدهای metrics
- تغییرات در MeterRegistry API

### 2. HTTP Client

- API جدید برای HTTP client
- تغییر در declarative HTTP interfaces

### 3. Spring Framework 6.2

- برخی تغییرات در Spring Framework API
- بهبود در dependency injection

### 4. Configuration

- تغییرات در برخی auto-configurations
- بهبود در modularity

## مثال‌های استفاده

### Declarative HTTP Client

```java
@HttpExchange(url = "/api")
public interface UserClient {
    
    @GetExchange("/users/{id}")
    User getUser(@PathVariable String id);
    
    @PostExchange("/users")
    User createUser(@RequestBody User user);
    
    @GetExchange("/users")
    List<User> getAllUsers();
}
```

```java
@Configuration
public class HttpClientConfig {
    
    @Bean
    public UserClient userClient(WebClient.Builder builder) {
        return HttpServiceProxyFactory
            .builderFor(WebClientAdapter.create(builder.build()))
            .build()
            .createClient(UserClient.class);
    }
}
```

### Micrometer 2.x

```java
@Service
public class MetricsService {
    
    private final MeterRegistry registry;
    
    public MetricsService(MeterRegistry registry) {
        this.registry = registry;
    }
    
    public void recordRequest() {
        Counter.builder("requests.total")
            .description("Total requests")
            .register(registry)
            .increment();
    }
    
    public void recordDuration(Duration duration) {
        Timer.builder("request.duration")
            .description("Request duration")
            .register(registry)
            .record(duration);
    }
}
```

### Improved Native Image

```properties
# native-image.properties
spring.native.mode=native
spring.aot.enabled=true
spring.native.build-args=--enable-preview
```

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
        authorization: Bearer ${TRACING_TOKEN}
  metrics:
    export:
      prometheus:
        enabled: true
      cloudwatch:
        enabled: false
```

## بهبودهای Performance

### Startup Time

- بهبود ۱۰-۲۰٪ نسبت به 3.3
- Native Image: بهبود ۳۰-۶۰٪ نسبت به 3.0
- بهبود قابل توجه در class loading

### Memory Usage

- کاهش ۱۰-۲۰٪ در memory footprint
- Native Image: کاهش ۵۰-۷۰٪ نسبت به JVM
- بهبود در garbage collection

### Runtime Performance

- بهبود ۱۰-۲۰٪ در throughput
- بهبود در Virtual Threads performance
- بهبود در I/O operations
- بهبود در metrics collection (Micrometer 2.x)

### Build Time

- بهبود ۱۰-۲۰٪ در build time
- بهبود در Native Image build time
- بهبود در dependency resolution

## Migration Notes

### از Spring Boot 3.x

1. **بروزرسانی Micrometer**
    - بروزرسانی کدهای metrics به Micrometer 2.x
    - بررسی API changes

2. **بررسی Dependencies**
    - بروزرسانی dependencies
    - بررسی compatibility

3. **بررسی HTTP Client**
    - استفاده از HTTP Client جدید (اختیاری)

4. **تست‌های کامل**
    - اجرای تمام تست‌ها
    - بررسی performance

### مراحل Migration

1. **بررسی Deprecations**
    - بررسی تمام deprecation warnings
    - آماده‌سازی برای تغییرات

2. **بروزرسانی Dependencies**
   ```xml
   <parent>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-parent</artifactId>
       <version>4.0.1</version>
   </parent>
   ```

3. **بروزرسانی Micrometer**
    - بروزرسانی کدهای metrics
    - بررسی API changes

4. **تست و اصلاح**
    - اجرای تمام تست‌ها
    - اصلاح breaking changes
    - بررسی performance

## مزایا

- ✅ آخرین نسخه Spring Boot
- ✅ Micrometer 2.x (بهبود observability)
- ✅ HTTP Client جدید (declarative)
- ✅ بهبود Native Image (production-ready)
- ✅ بهبود performance
- ✅ بهبود Developer Experience
- ✅ Observability بهتر

## معایب

- ⚠️ نیاز به Java 17+ (حداقل)
- ⚠️ Micrometer 2.x migration (breaking change)
- ⚠️ برخی dependencies قدیمی ممکن است compatible نباشند
- ⚠️ نیاز به بروزرسانی کدهای metrics

## Benchmarks

### Startup Time

- **JVM**: بهبود ۱۰-۲۰٪ نسبت به 3.3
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
- **Metrics Collection**: بهبود با Micrometer 2.x

## مقایسه با نسخه‌های قبلی

### نسبت به Spring Boot 3.3

- Micrometer 2.x (جدید)
- HTTP Client جدید (جدید)
- بهبود Native Image
- بهبود performance
- بهبود Developer Experience

### نسبت به Spring Boot 3.0

- بهبود ۵۰-۶۰٪ در startup
- بهبود ۴۰-۵۰٪ در performance
- Native Image کاملاً production-ready
- Micrometer 2.x
- HTTP Client جدید

### نسبت به Spring Boot 2.7

- بهبود ۷۰-۸۰٪ در startup
- بهبود ۶۰-۷۰٪ در performance
- Native Image support (جدید)
- Virtual Threads support (جدید)
- Micrometer 2.x (جدید)
- HTTP Client جدید (جدید)

## توصیه‌های Migration

### از Spring Boot 3.x

1. بروزرسانی Micrometer به 2.x
2. بررسی HTTP Client (اختیاری)
3. بروزرسانی dependencies
4. تست‌های کامل

### از Spring Boot 2.x

1. بروزرسانی به Java 17+
2. تغییر javax.* به jakarta.*
3. بروزرسانی Micrometer به 2.x
4. بروزرسانی dependencies
5. تست‌های کامل

## نکات مهم

- ⚠️ Micrometer 2.x شامل breaking changes است
- ✅ HTTP Client جدید بسیار قدرتمند است
- ✅ Native Image کاملاً production-ready
- ✅ Virtual Threads با Java 21+ عالی است
- ✅ Observability با Micrometer 2.x بهبود یافته

## منابع بیشتر

- [Spring Boot 4.0 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)
- [Spring Boot 4.0 Reference Documentation](https://docs.spring.io/spring-boot/docs/4.0.x/reference/html/)
- [Micrometer 2.0 Migration Guide](https://micrometer.io/docs/micrometer/2.0/migration-guide)
- [Spring Boot Blog](https://spring.io/blog)

