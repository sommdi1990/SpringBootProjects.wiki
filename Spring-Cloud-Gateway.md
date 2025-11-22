# Spring Cloud Gateway

## تعریف و کاربرد

Spring Cloud Gateway یک API Gateway است که بر اساس Spring WebFlux و Project Reactor ساخته شده است. این Gateway به عنوان
یک نقطه ورود واحد برای تمام درخواست‌های client به میکروسرویس‌ها عمل می‌کند.

### ویژگی‌های اصلی:

- **Routing**: مسیریابی درخواست‌ها به سرویس‌های مختلف
- **Filtering**: فیلتر کردن و تغییر درخواست‌ها و پاسخ‌ها
- **Load Balancing**: توزیع بار
- **Circuit Breaker**: محافظت در برابر خطا
- **Rate Limiting**: محدود کردن نرخ درخواست‌ها
- **Security**: احراز هویت و مجوزدهی

### موارد استفاده:

- میکروسرویس‌ها
- API Management
- Single Entry Point
- Cross-cutting Concerns (logging, security, monitoring)
- Protocol Translation

## نحوه کار

Spring Cloud Gateway با استفاده از Route و Filter کار می‌کند:

1. **Route**: تعریف مسیر از یک URI به URI دیگر
2. **Predicate**: شرط برای match کردن route
3. **Filter**: تغییر درخواست یا پاسخ

### اجزای اصلی:

1. **RouteLocator**: تعریف route‌ها
2. **GatewayFilter**: فیلترهای سفارشی
3. **GlobalFilter**: فیلترهای سراسری

## نحوه استفاده

### 1. ساختار پروژه

```
spring-cloud-gateway/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/gateway/
│   │   │       ├── SpringCloudGatewayApplication.java
│   │   │       └── config/
│   │   │           └── GatewayConfig.java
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
        <artifactId>spring-cloud-starter-gateway</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-loadbalancer</artifactId>
    </dependency>
</dependencies>
```

### 3. پیکربندی Route (application.yml)

```yaml
server:
  port: 8080

spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/users/**
          filters:
            - StripPrefix=2
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/orders/**
          filters:
            - StripPrefix=2
```

### 4. پیکربندی Route (Java Config)

```java
@Configuration
public class GatewayConfig {
    
    @Bean
    public RouteLocator customRouteLocator(RouteLocatorBuilder builder) {
        return builder.routes()
            .route("user-service", r -> r
                .path("/api/users/**")
                .uri("lb://user-service"))
            .route("order-service", r -> r
                .path("/api/orders/**")
                .filters(f -> f
                    .stripPrefix(2)
                    .addRequestHeader("X-Request-Id", UUID.randomUUID().toString()))
                .uri("lb://order-service"))
            .build();
    }
}
```

### 5. ایجاد Custom Filter

```java
@Component
public class CustomGlobalFilter implements GlobalFilter, Ordered {
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest();
        
        // اضافه کردن header
        ServerHttpRequest modifiedRequest = request.mutate()
            .header("X-Gateway-Request", "true")
            .build();
        
        return chain.filter(exchange.mutate().request(modifiedRequest).build());
    }
    
    @Override
    public int getOrder() {
        return -1;
    }
}
```

### 6. اجرای پروژه

```bash
mvn clean package
docker build -t spring-cloud-gateway .
docker run -p 8080:8080 spring-cloud-gateway
```

## مثال‌های پیشرفته

### مثال 1: Circuit Breaker

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/users/**
          filters:
            - name: CircuitBreaker
              args:
                name: userService
                fallbackUri: forward:/fallback
```

### مثال 2: Rate Limiting

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service
          predicates:
            - Path=/api/users/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 10
                redis-rate-limiter.burstCapacity: 20
```

### مثال 3: Authentication Filter

```java
@Component
public class AuthFilter implements GlobalFilter {
    
    @Override
    public Mono<Void> filter(ServerWebExchange exchange, GatewayFilterChain chain) {
        String token = exchange.getRequest().getHeaders().getFirst("Authorization");
        
        if (token == null || !isValidToken(token)) {
            ServerHttpResponse response = exchange.getResponse();
            response.setStatusCode(HttpStatus.UNAUTHORIZED);
            return response.setComplete();
        }
        
        return chain.filter(exchange);
    }
}
```

### مثال 4: CORS Configuration

```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsWebFilter corsWebFilter() {
        CorsConfiguration corsConfig = new CorsConfiguration();
        corsConfig.setAllowedOrigins(Arrays.asList("http://localhost:3000"));
        corsConfig.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE"));
        corsConfig.setAllowedHeaders(Arrays.asList("*"));
        
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", corsConfig);
        
        return new CorsWebFilter(source);
    }
}
```

## نکات مهم

1. **Performance**: Gateway بر اساس reactive programming است و performance بالایی دارد

2. **Load Balancing**: از `lb://` برای load balancing استفاده کنید

3. **Filters Order**: ترتیب فیلترها مهم است، از `Ordered` interface استفاده کنید

4. **Error Handling**: از `@ControllerAdvice` برای مدیریت خطاها استفاده کنید

## منابع بیشتر

- [مستندات Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)

