# Spring Cloud Config

## تعریف و کاربرد

Spring Cloud Config یک سرویس مرکزی برای مدیریت پیکربندی (Configuration Management) در اپلیکیشن‌های توزیع‌شده است. این
سرویس امکان ذخیره و مدیریت تنظیمات را در یک مکان مرکزی فراهم می‌کند و از Git، SVN یا سیستم فایل برای ذخیره‌سازی استفاده
می‌کند.

### ویژگی‌های اصلی:

- **Centralized Configuration**: مدیریت مرکزی تنظیمات
- **Version Control**: استفاده از Git برای version control
- **Environment Specific**: پشتیبانی از محیط‌های مختلف (dev, test, prod)
- **Dynamic Refresh**: به‌روزرسانی پویای تنظیمات
- **Encryption**: رمزنگاری اطلاعات حساس

### موارد استفاده:

- میکروسرویس‌ها
- اپلیکیشن‌های توزیع‌شده
- محیط‌های چندگانه (dev, staging, production)
- مدیریت secrets و credentials
- کاهش نیاز به restart برای تغییر تنظیمات

## نحوه کار

Spring Cloud Config Server به عنوان یک سرویس مرکزی عمل می‌کند که:

1. تنظیمات را از یک repository (Git, SVN, File System) می‌خواند
2. تنظیمات را به صورت REST API در اختیار client‌ها قرار می‌دهد
3. از profile‌های مختلف پشتیبانی می‌کند
4. امکان encryption/decryption را فراهم می‌کند

### اجزای اصلی:

1. **Config Server**: سرور مرکزی که تنظیمات را ارائه می‌دهد
2. **Config Client**: اپلیکیشن‌هایی که از Config Server استفاده می‌کنند
3. **Repository**: محل ذخیره‌سازی تنظیمات (Git, SVN, File System)

## نحوه استفاده

### 1. ساختار پروژه

```
spring-cloud-config/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/config/
│   │   │       └── SpringCloudConfigApplication.java
│   │   └── resources/
│   │       └── application.yml
├── pom.xml
└── Dockerfile
```

### 2. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-config-server</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

### 3. فعال‌سازی Config Server

```java
@SpringBootApplication
@EnableConfigServer
public class SpringCloudConfigApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringCloudConfigApplication.class, args);
    }
}
```

### 4. پیکربندی Config Server

```yaml
server:
  port: 8888

spring:
  application:
    name: config-server
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-username/config-repo
          clone-on-start: true
          default-label: main
        native:
          search-locations: classpath:/config
```

### 5. ساختار Repository تنظیمات

```
config-repo/
├── application.yml          # تنظیمات عمومی
├── application-dev.yml      # تنظیمات محیط development
├── application-prod.yml     # تنظیمات محیط production
├── myapp.yml               # تنظیمات اپلیکیشن خاص
└── myapp-dev.yml
```

### 6. استفاده در Client

```yaml
# application.yml در client
spring:
  application:
    name: myapp
  cloud:
    config:
      uri: http://localhost:8888
      fail-fast: true
      retry:
        initial-interval: 1000
        max-attempts: 6
```

### 7. اجرای پروژه

```bash
# ساخت و اجرای Config Server
mvn clean package
docker build -t spring-cloud-config .
docker run -p 8888:8888 spring-cloud-config

# تست Config Server
curl http://localhost:8888/myapp/default
curl http://localhost:8888/myapp/dev
```

## مثال‌های پیشرفته

### مثال 1: استفاده از File System

```yaml
spring:
  cloud:
    config:
      server:
        native:
          search-locations: file:///config
```

### مثال 2: Encryption/Decryption

```java
@RestController
@RequestMapping("/encrypt")
public class EncryptionController {
    
    @PostMapping
    public String encrypt(@RequestBody String value) {
        // نیاز به JCE unlimited strength
        return encryptor.encrypt(value);
    }
    
    @PostMapping("/decrypt")
    public String decrypt(@RequestBody String encrypted) {
        return encryptor.decrypt(encrypted);
    }
}
```

### مثال 3: Dynamic Refresh

```java
@RefreshScope
@RestController
public class ConfigClientController {
    
    @Value("${app.message}")
    private String message;
    
    @GetMapping("/message")
    public String getMessage() {
        return message;
    }
}

// برای refresh
curl -X POST http://localhost:8080/actuator/refresh
```

### مثال 4: Multiple Repositories

```yaml
spring:
  cloud:
    config:
      server:
        git:
          repos:
            development:
              uri: https://github.com/company/config-dev
              pattern: */dev
            production:
              uri: https://github.com/company/config-prod
              pattern: */prod
```

### مثال 5: Health Check

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,refresh
  endpoint:
    health:
      show-details: always
```

## نکات مهم

1. **Security**:
    - از HTTPS برای ارتباط استفاده کنید
    - از authentication برای دسترسی به Config Server استفاده کنید

2. **Version Control**:
    - همیشه از Git برای ذخیره تنظیمات استفاده کنید
    - از branch‌های مختلف برای محیط‌های مختلف استفاده کنید

3. **Performance**:
    - از cache برای بهبود performance استفاده کنید
    - `clone-on-start: true` برای clone کردن repository در startup

4. **Fail Fast**:
    - `fail-fast: true` برای fail کردن در صورت عدم دسترسی به Config Server

## عیب‌یابی

### مشکل: Config Server پیدا نمی‌شود

- بررسی کنید که URI درست است
- مطمئن شوید که Config Server در حال اجرا است

### مشکل: تنظیمات به‌روز نمی‌شوند

- از `@RefreshScope` استفاده کنید
- endpoint `/actuator/refresh` را فراخوانی کنید

## منابع بیشتر

- [مستندات Spring Cloud Config](https://spring.io/projects/spring-cloud-config)
- [Spring Cloud Config Reference](https://docs.spring.io/spring-cloud-config/docs/current/reference/html/)

