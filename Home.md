# پروژه‌های Spring Boot

خوش آمدید به مجموعه کامل پروژه‌های Spring Boot!

این مخزن شامل پیاده‌سازی کامل تمام زیرپروژه‌های Spring Boot با Java و Maven است. هر پروژه در یک ماژول جداگانه قرار دارد
و تمام پروژه‌ها با Docker قابل اجرا هستند.

## 📚 فهرست پروژه‌ها

### پروژه‌های اصلی

- [Spring Boot Core](./Spring-Boot-Core.md) - ماژول اصلی Spring Boot
- [Spring Data JPA](./Spring-Data-JPA.md) - دسترسی به داده‌ها با JPA
- [Spring Data JDBC](./Spring-Data-JDBC.md) - دسترسی به داده‌ها با JDBC
- [Spring Data MongoDB](./Spring-Data-MongoDB.md) - دسترسی به MongoDB
- [Spring Data Redis](./Spring-Data-Redis.md) - دسترسی به Redis

### امنیت و احراز هویت

- [Spring Security](./Spring-Security.md) - امنیت و احراز هویت

### میکروسرویس‌ها

- [Spring Cloud Config](./Spring-Cloud-Config.md) - مدیریت پیکربندی مرکزی
- [Spring Cloud Gateway](./Spring-Cloud-Gateway.md) - API Gateway
- [Spring Cloud Eureka](./Spring-Cloud-Eureka.md) - Service Discovery

### پردازش داده و پیام

- [Spring Batch](./Spring-Batch.md) - پردازش دسته‌ای
- [Spring Integration](./Spring-Integration.md) - یکپارچه‌سازی سیستم‌ها
- [Spring Kafka](./Spring-Kafka.md) - پیام‌رسانی با Apache Kafka
- [Spring AMQP](./Spring-AMQP.md) - پیام‌رسانی با RabbitMQ

### وب و API

- [Spring HATEOAS](./Spring-HATEOAS.md) - REST API با HATEOAS
- [Spring GraphQL](./Spring-GraphQL.md) - API با GraphQL
- [Spring REST Docs](./Spring-REST-Docs.md) - مستندسازی REST API
- [Spring Session](./Spring-Session.md) - مدیریت Session

## 🚀 شروع سریع

### پیش‌نیازها

- Java 17 یا بالاتر
- Maven 3.6+
- Docker و Docker Compose

### اجرای پروژه

1. کلون کردن پروژه:

```bash
git clone <repository-url>
cd SpringBootProjects
```

2. ساخت پروژه:

```bash
mvn clean install
```

3. اجرای سرویس‌ها با Docker:

```bash
docker-compose up -d
```

4. اجرای هر ماژول:

```bash
cd spring-boot-core
mvn spring-boot:run
```

## 📖 ساختار پروژه

```
SpringBootProjects/
├── pom.xml                    # Parent POM
├── docker-compose.yml         # تنظیمات Docker
├── spring-boot-core/          # ماژول اصلی
├── spring-data-jpa/           # ماژول JPA
├── spring-security/           # ماژول Security
├── spring-kafka/              # ماژول Kafka
└── ...
```

## 🐳 Docker Services

پروژه شامل سرویس‌های زیر است:

- H2 Database (پورت 8082, 9092)
- Redis (پورت 6379)
- MongoDB (پورت 27017)
- RabbitMQ (پورت 5672, 15672)
- Kafka (پورت 9092)
- Zookeeper (پورت 2181)

## 📝 مستندات

هر ماژول دارای مستندات کامل فارسی است که شامل:

- تعریف و کاربرد
- نحوه کار
- نحوه استفاده
- مثال‌های عملی

## 🤝 مشارکت

برای مشارکت در پروژه، لطفاً Issues و Pull Requests را بررسی کنید.

## 📄 مجوز

این پروژه تحت مجوز MIT منتشر شده است.
