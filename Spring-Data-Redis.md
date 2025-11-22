# Spring Data Redis

## تعریف و کاربرد

Spring Data Redis یکپارچگی با Redis را فراهم می‌کند و امکان استفاده از Redis به عنوان cache یا message broker را می‌دهد.

## نحوه استفاده

### 1. وابستگی‌ها

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

### 2. پیکربندی

```yaml
spring:
  redis:
    host: localhost
    port: 6379
```

### 3. استفاده

```java
@Autowired
private RedisTemplate<String, Object> redisTemplate;

public void setValue(String key, Object value) {
    redisTemplate.opsForValue().set(key, value);
}

public Object getValue(String key) {
    return redisTemplate.opsForValue().get(key);
}
```

## منابع بیشتر

- [مستندات Spring Data Redis](https://spring.io/projects/spring-data-redis)

