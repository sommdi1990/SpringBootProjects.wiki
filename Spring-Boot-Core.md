# Spring Boot Core

## تعریف و کاربرد

Spring Boot یک فریمورک قدرتمند برای ساخت اپلیکیشن‌های Java است که بر اساس Spring Framework ساخته شده است. Spring Boot با
ارائه یک رویکرد "opinionated" (نظری) به توسعه، پیچیدگی‌های پیکربندی را کاهش می‌دهد و به شما امکان می‌دهد تا سریع‌تر و
راحت‌تر اپلیکیشن‌های Spring بسازید.

### ویژگی‌های اصلی:

- **Auto-Configuration**: پیکربندی خودکار بر اساس وابستگی‌های موجود
- **Standalone**: امکان اجرای اپلیکیشن به صورت standalone
- **Production-Ready**: شامل ویژگی‌های آماده برای production مانند monitoring و metrics
- **No XML Configuration**: بدون نیاز به فایل‌های XML پیچیده

### موارد استفاده:

- ساخت RESTful Web Services
- ساخت اپلیکیشن‌های Enterprise
- میکروسرویس‌ها
- اپلیکیشن‌های Batch
- اپلیکیشن‌های Real-time

## نحوه کار

Spring Boot با استفاده از مفهوم "Convention over Configuration" کار می‌کند. این به معنای آن است که Spring Boot تنظیمات
پیش‌فرض مناسبی را برای شما فراهم می‌کند و شما فقط در صورت نیاز باید آن‌ها را تغییر دهید.

### اجزای اصلی:

1. **SpringApplication**: کلاس اصلی که اپلیکیشن را راه‌اندازی می‌کند
2. **Auto-Configuration**: پیکربندی خودکار بر اساس classpath
3. **Starter Dependencies**: وابستگی‌های از پیش تعریف شده
4. **Actuator**: ابزارهای monitoring و management

## نحوه استفاده

### 1. ساختار پروژه

```
spring-boot-core/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/core/
│   │   │       ├── SpringBootCoreApplication.java
│   │   │       └── controller/
│   │   │           └── HelloController.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
├── pom.xml
└── Dockerfile
```

### 2. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
</dependencies>
```

### 3. کلاس اصلی

```java
@SpringBootApplication
public class SpringBootCoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootCoreApplication.class, args);
    }
}
```

### 4. ایجاد REST Controller

```java
@RestController
@RequestMapping("/api")
public class HelloController {
    
    @GetMapping("/hello")
    public Map<String, Object> hello() {
        Map<String, Object> response = new HashMap<>();
        response.put("message", "سلام، به پروژه Spring Boot خوش آمدید!");
        response.put("status", "success");
        return response;
    }
}
```

### 5. پیکربندی (application.yml)

```yaml
server:
  port: 8080

spring:
  application:
    name: spring-boot-core

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics
```

### 6. اجرای پروژه

#### با Maven:

```bash
cd spring-boot-core
mvn spring-boot:run
```

#### با Docker:

```bash
# ساخت JAR
mvn clean package

# ساخت Docker Image
docker build -t spring-boot-core .

# اجرای Container
docker run -p 8080:8080 spring-boot-core
```

### 7. تست API

```bash
# تست Health Check
curl http://localhost:8080/api/hello

# تست Actuator
curl http://localhost:8080/actuator/health
```

## مثال‌های عملی

### مثال 1: ایجاد یک REST API ساده

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {
    
    private List<Product> products = new ArrayList<>();
    
    @GetMapping
    public List<Product> getAllProducts() {
        return products;
    }
    
    @PostMapping
    public Product createProduct(@RequestBody Product product) {
        products.add(product);
        return product;
    }
}
```

### مثال 2: استفاده از Actuator

Actuator اطلاعات مفیدی درباره اپلیکیشن شما ارائه می‌دهد:

- `/actuator/health`: وضعیت سلامت اپلیکیشن
- `/actuator/info`: اطلاعات عمومی
- `/actuator/metrics`: متریک‌های مختلف

### مثال 3: پیکربندی Profile

```yaml
# application-dev.yml
server:
  port: 8080
logging:
  level:
    root: DEBUG

# application-prod.yml
server:
  port: 8080
logging:
  level:
    root: INFO
```

اجرا با profile:

```bash
java -jar app.jar --spring.profiles.active=prod
```

## نکات مهم

1. **Auto-Configuration**: Spring Boot به صورت خودکار bean‌های لازم را ایجاد می‌کند
2. **Conditional Beans**: می‌توانید bean‌ها را با استفاده از `@ConditionalOn*` به صورت شرطی ایجاد کنید
3. **Externalized Configuration**: می‌توانید تنظیمات را از فایل‌های خارجی، environment variables یا command line
   arguments بخوانید
4. **DevTools**: برای توسعه سریع‌تر، از `spring-boot-devtools` استفاده کنید

## عیب‌یابی

### مشکل: پورت در حال استفاده است

```yaml
server:
  port: 8081  # تغییر پورت
```

### مشکل: Bean پیدا نمی‌شود

- مطمئن شوید که package کلاس اصلی شامل تمام package‌های دیگر است
- از `@ComponentScan` استفاده کنید

## منابع بیشتر

- [مستندات رسمی Spring Boot](https://spring.io/projects/spring-boot)
- [Spring Boot Guides](https://spring.io/guides)
- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/docs/current/reference/html/)

