# Spring Security

## تعریف و کاربرد

Spring Security یک فریمورک قدرتمند برای احراز هویت (Authentication) و مجوزدهی (Authorization) در اپلیکیشن‌های Java است.
این فریمورک با ارائه یک لایه امنیتی جامع، از اپلیکیشن شما در برابر حملات رایج محافظت می‌کند.

### ویژگی‌های اصلی:

- **Authentication**: احراز هویت کاربران
- **Authorization**: کنترل دسترسی به منابع
- **Protection against attacks**: محافظت در برابر CSRF, XSS, Session Fixation و غیره
- **Integration**: یکپارچگی با Spring Framework
- **Extensible**: قابل توسعه و سفارشی‌سازی

### موارد استفاده:

- سیستم‌های مدیریت کاربران
- API های RESTful با امنیت
- اپلیکیشن‌های Enterprise
- سیستم‌های Single Sign-On (SSO)
- اپلیکیشن‌های با نیاز به کنترل دسترسی دقیق

## نحوه کار

Spring Security با استفاده از Filter Chain کار می‌کند. هر درخواست HTTP از طریق یک سری فیلتر عبور می‌کند که هر کدام
مسئولیت خاصی دارند:

1. **Authentication Filter**: بررسی و احراز هویت
2. **Authorization Filter**: بررسی مجوزها
3. **Exception Translation Filter**: مدیریت خطاها

### اجزای اصلی:

1. **SecurityFilterChain**: زنجیره فیلترهای امنیتی
2. **UserDetailsService**: لود کردن اطلاعات کاربر
3. **PasswordEncoder**: رمزنگاری رمز عبور
4. **AuthenticationProvider**: ارائه‌دهنده احراز هویت

## نحوه استفاده

### 1. ساختار پروژه

```
spring-security/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/security/
│   │   │       ├── SpringSecurityApplication.java
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       └── controller/
│   │   │           └── SecurityController.java
│   │   └── resources/
│   │       └── application.yml
├── pom.xml
└── Dockerfile
```

### 2. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

### 3. پیکربندی Security

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic()
            .formLogin()
            .csrf().disable(); // فقط برای API، در production فعال کنید
        
        return http.build();
    }

    @Bean
    public UserDetailsService userDetailsService() {
        UserDetails user = User.builder()
            .username("user")
            .password(passwordEncoder().encode("password"))
            .roles("USER")
            .build();
        
        UserDetails admin = User.builder()
            .username("admin")
            .password(passwordEncoder().encode("admin"))
            .roles("ADMIN", "USER")
            .build();
        
        return new InMemoryUserDetailsManager(user, admin);
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

### 4. ایجاد Controller

```java
@RestController
@RequestMapping("/api")
public class SecurityController {

    @GetMapping("/public/hello")
    public Map<String, String> publicHello() {
        Map<String, String> response = new HashMap<>();
        response.put("message", "این یک endpoint عمومی است");
        return response;
    }

    @GetMapping("/private/info")
    public Map<String, Object> privateInfo(Authentication authentication) {
        Map<String, Object> response = new HashMap<>();
        response.put("message", "این یک endpoint محافظت شده است");
        response.put("username", authentication.getName());
        response.put("authorities", authentication.getAuthorities());
        return response;
    }

    @GetMapping("/admin/dashboard")
    @PreAuthorize("hasRole('ADMIN')")
    public Map<String, String> adminDashboard() {
        Map<String, String> response = new HashMap<>();
        response.put("message", "پنل مدیریت");
        return response;
    }
}
```

### 5. پیکربندی (application.yml)

```yaml
server:
  port: 8083

spring:
  application:
    name: spring-security
  security:
    user:
      name: admin
      password: admin123
```

### 6. اجرای پروژه

```bash
# با Maven
mvn spring-boot:run

# تست endpoint عمومی
curl http://localhost:8083/api/public/hello

# تست endpoint محافظت شده (با Basic Auth)
curl -u user:password http://localhost:8083/api/private/info
```

## مثال‌های پیشرفته

### مثال 1: JWT Authentication

```java
@Configuration
@EnableWebSecurity
public class JwtSecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .csrf().disable()
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .anyRequest().authenticated()
            )
            .sessionManagement(session -> 
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
            )
            .addFilterBefore(jwtAuthenticationFilter(), UsernamePasswordAuthenticationFilter.class);
        
        return http.build();
    }
    
    @Bean
    public JwtAuthenticationFilter jwtAuthenticationFilter() {
        return new JwtAuthenticationFilter();
    }
}
```

### مثال 2: Method Security

```java
@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {
}

// استفاده در Service
@Service
public class UserService {
    
    @PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
    public User getUser(Long userId) {
        // ...
    }
    
    @Secured("ROLE_ADMIN")
    public void deleteUser(Long userId) {
        // ...
    }
}
```

### مثال 3: Custom Authentication Provider

```java
@Component
public class CustomAuthenticationProvider implements AuthenticationProvider {
    
    @Override
    public Authentication authenticate(Authentication authentication) {
        String username = authentication.getName();
        String password = authentication.getCredentials().toString();
        
        // منطق احراز هویت سفارشی
        if (isValidUser(username, password)) {
            List<GrantedAuthority> authorities = getAuthorities(username);
            return new UsernamePasswordAuthenticationToken(
                username, password, authorities
            );
        }
        
        throw new BadCredentialsException("Invalid credentials");
    }
    
    @Override
    public boolean supports(Class<?> authentication) {
        return UsernamePasswordAuthenticationToken.class
            .isAssignableFrom(authentication);
    }
}
```

### مثال 4: OAuth2

```java
@Configuration
@EnableWebSecurity
public class OAuth2SecurityConfig {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .oauth2Login(oauth2 -> oauth2
                .userInfoEndpoint(userInfo -> userInfo
                    .userService(customOAuth2UserService())
                )
            )
            .authorizeHttpRequests(auth -> auth
                .anyRequest().authenticated()
            );
        
        return http.build();
    }
}
```

## نکات مهم

1. **Password Encoding**: همیشه از `PasswordEncoder` استفاده کنید، هرگز رمز عبور را به صورت plain text ذخیره نکنید

2. **CSRF Protection**:
    - برای API های stateless می‌توانید CSRF را غیرفعال کنید
    - برای web application ها همیشه فعال بگذارید

3. **Session Management**:
    - برای REST API از STATELESS استفاده کنید
    - برای web application از COOKIE استفاده کنید

4. **CORS**: برای API های cross-origin، CORS را پیکربندی کنید

```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration configuration = new CorsConfiguration();
    configuration.setAllowedOrigins(Arrays.asList("http://localhost:3000"));
    configuration.setAllowedMethods(Arrays.asList("GET", "POST", "PUT", "DELETE"));
    configuration.setAllowedHeaders(Arrays.asList("*"));
    
    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", configuration);
    return source;
}
```

## عیب‌یابی

### مشکل: 403 Forbidden

- بررسی کنید که کاربر role مناسب دارد
- از `@PreAuthorize` یا `hasRole()` استفاده کنید

### مشکل: Authentication failed

- بررسی کنید که username و password درست است
- مطمئن شوید که `PasswordEncoder` درست پیکربندی شده است

## منابع بیشتر

- [مستندات Spring Security](https://spring.io/projects/spring-security)
- [Spring Security Reference](https://docs.spring.io/spring-security/reference/index.html)

