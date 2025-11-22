# Spring Data JDBC

## تعریف و کاربرد

Spring Data JDBC یک ماژول ساده‌تر از Spring Data JPA است که از JDBC استفاده می‌کند و overhead کمتری دارد. این ماژول برای
اپلیکیشن‌هایی که نیاز به کنترل بیشتر روی SQL دارند مناسب است.

### تفاوت با JPA:

- ساده‌تر و سبک‌تر
- کنترل بیشتر روی SQL
- بدون Lazy Loading
- بدون First-Level Cache

## نحوه استفاده

مشابه Spring Data JPA اما با dependency متفاوت:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jdbc</artifactId>
</dependency>
```

## منابع بیشتر

- [مستندات Spring Data JDBC](https://spring.io/projects/spring-data-jdbc)

