# Spring HATEOAS

## تعریف و کاربرد

Spring HATEOAS یک کتابخانه برای ساخت REST API هایی است که از اصل HATEOAS (Hypermedia as the Engine of Application State)
پیروی می‌کنند. این به client‌ها امکان می‌دهد تا با دنبال کردن لینک‌ها در response، با API تعامل کنند.

### ویژگی‌های اصلی:

- **Link Building**: ساخت لینک‌های REST
- **Resource Assemblers**: تبدیل entity به resource با لینک‌ها
- **URI Building**: ساخت URI به صورت type-safe

### موارد استفاده:

- RESTful APIs
- Hypermedia-driven APIs
- API Discovery

## نحوه استفاده

### 1. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-hateoas</artifactId>
    </dependency>
</dependencies>
```

### 2. ایجاد Resource

```java
public class UserResource extends RepresentationModel<UserResource> {
    private Long id;
    private String name;
    private String email;
    
    // getters and setters
}
```

### 3. استفاده در Controller

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    @GetMapping("/{id}")
    public EntityModel<User> getUser(@PathVariable Long id) {
        User user = userService.findById(id);
        return EntityModel.of(user,
            linkTo(methodOn(UserController.class).getUser(id)).withSelfRel(),
            linkTo(methodOn(UserController.class).getAllUsers()).withRel("users"));
    }
}
```

## منابع بیشتر

- [مستندات Spring HATEOAS](https://spring.io/projects/spring-hateoas)

