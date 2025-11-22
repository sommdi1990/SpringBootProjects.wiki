# Spring Cloud Eureka

## تعریف و کاربرد

Spring Cloud Eureka یک Service Discovery Server است که به میکروسرویس‌ها امکان پیدا کردن و ارتباط با یکدیگر را می‌دهد.
Eureka Server یک registry مرکزی است که تمام سرویس‌ها در آن ثبت می‌شوند.

### ویژگی‌های اصلی:

- **Service Registration**: ثبت خودکار سرویس‌ها
- **Service Discovery**: پیدا کردن سرویس‌ها
- **Health Monitoring**: نظارت بر سلامت سرویس‌ها
- **Load Balancing**: توزیع بار بین instance‌های یک سرویس
- **High Availability**: پشتیبانی از چندین Eureka Server

### موارد استفاده:

- میکروسرویس‌ها
- Dynamic Service Discovery
- Load Balancing
- Failover و Resilience

## نحوه کار

Eureka با استفاده از Client-Server Architecture کار می‌کند:

1. **Eureka Server**: سرور مرکزی که registry را نگه می‌دارد
2. **Eureka Client**: سرویس‌هایی که خود را ثبت می‌کنند و سرویس‌های دیگر را پیدا می‌کنند

### فرآیند:

1. سرویس‌ها هنگام startup خود را در Eureka Server ثبت می‌کنند
2. سرویس‌ها به صورت دوره‌ای heartbeat ارسال می‌کنند
3. سرویس‌ها می‌توانند لیست سرویس‌های دیگر را از Eureka دریافت کنند

## نحوه استفاده

### 1. ساختار پروژه

```
spring-cloud-eureka/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/eureka/
│   │   │       └── SpringCloudEurekaApplication.java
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
        <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
    </dependency>
</dependencies>
```

### 3. فعال‌سازی Eureka Server

```java
@SpringBootApplication
@EnableEurekaServer
public class SpringCloudEurekaApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringCloudEurekaApplication.class, args);
    }
}
```

### 4. پیکربندی Eureka Server

```yaml
server:
  port: 8761

spring:
  application:
    name: eureka-server

eureka:
  instance:
    hostname: localhost
  client:
    register-with-eureka: false  # خودش را ثبت نکند
    fetch-registry: false        # registry را fetch نکند
    service-url:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
```

### 5. پیکربندی Eureka Client

```yaml
spring:
  application:
    name: user-service

eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    prefer-ip-address: true
```

### 6. استفاده از Discovery Client

```java
@RestController
public class UserController {
    
    @Autowired
    private DiscoveryClient discoveryClient;
    
    @Autowired
    private RestTemplate restTemplate;
    
    @GetMapping("/users")
    public List<User> getUsers() {
        List<ServiceInstance> instances = discoveryClient.getInstances("order-service");
        ServiceInstance instance = instances.get(0);
        String url = "http://" + instance.getHost() + ":" + instance.getPort() + "/orders";
        return restTemplate.getForObject(url, List.class);
    }
}
```

### 7. استفاده از LoadBalancer

```java
@Bean
@LoadBalanced
public RestTemplate restTemplate() {
    return new RestTemplate();
}

// استفاده
@Autowired
private RestTemplate restTemplate;

public List<Order> getOrders() {
    // Eureka به صورت خودکار load balancing انجام می‌دهد
    return restTemplate.getForObject("http://order-service/orders", List.class);
}
```

### 8. اجرای پروژه

```bash
# اجرای Eureka Server
mvn clean package
docker build -t spring-cloud-eureka .
docker run -p 8761:8761 spring-cloud-eureka

# دسترسی به Dashboard
# http://localhost:8761
```

## مثال‌های پیشرفته

### مثال 1: High Availability

```yaml
# Eureka Server 1
eureka:
  client:
    service-url:
      defaultZone: http://eureka-server-2:8762/eureka/

# Eureka Server 2
eureka:
  client:
    service-url:
      defaultZone: http://eureka-server-1:8761/eureka/
```

### مثال 2: Custom Health Check

```java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        // منطق health check
        if (isHealthy()) {
            return Health.up().build();
        }
        return Health.down().build();
    }
}
```

### مثال 3: Metadata

```yaml
eureka:
  instance:
    metadata-map:
      zone: zone1
      version: 1.0.0
```

## نکات مهم

1. **Self-Preservation Mode**: Eureka به صورت پیش‌فرض در حالت self-preservation است

2. **Renewal**: سرویس‌ها باید هر 30 ثانیه یکبار renew کنند

3. **Eviction**: سرویس‌هایی که 90 ثانیه renew نکنند، evict می‌شوند

## منابع بیشتر

- [مستندات Spring Cloud Netflix](https://spring.io/projects/spring-cloud-netflix)

