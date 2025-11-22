# Spring Integration

## تعریف و کاربرد

Spring Integration یک extension از Spring Framework است که الگوهای Enterprise Integration Patterns (EIP) را پیاده‌سازی
می‌کند.

### ویژگی‌های اصلی:

- Message Channels
- Message Endpoints
- Message Transformers
- Message Routers

## نحوه استفاده

### 1. وابستگی‌ها

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-integration</artifactId>
</dependency>
```

### 2. پیکربندی

```java
@Configuration
@EnableIntegration
public class IntegrationConfig {
    
    @Bean
    public MessageChannel inputChannel() {
        return new DirectChannel();
    }
    
    @Bean
    public MessageChannel outputChannel() {
        return new DirectChannel();
    }
}
```

## منابع بیشتر

- [مستندات Spring Integration](https://spring.io/projects/spring-integration)

