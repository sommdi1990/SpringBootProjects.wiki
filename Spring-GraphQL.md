# Spring GraphQL

## تعریف و کاربرد

Spring for GraphQL یک پروژه Spring است که یکپارچگی با GraphQL Java را فراهم می‌کند. GraphQL یک query language برای API
است که به client‌ها امکان می‌دهد دقیقاً داده‌های مورد نیاز خود را درخواست کنند.

### ویژگی‌های اصلی:

- **Query Language**: زبان query قدرتمند
- **Type System**: سیستم type قوی
- **Single Endpoint**: یک endpoint برای تمام query‌ها
- **Real-time**: پشتیبانی از Subscription

### موارد استفاده:

- APIs با نیاز به flexibility
- Mobile Applications
- Real-time Applications
- APIs با نیاز به nested data

## نحوه استفاده

### 1. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-graphql</artifactId>
    </dependency>
</dependencies>
```

### 2. ایجاد Schema

```graphql
type Query {
    user(id: ID!): User
    users: [User]
}

type User {
    id: ID!
    name: String!
    email: String!
}
```

### 3. ایجاد Resolver

```java
@Component
public class UserResolver implements GraphQLQueryResolver {
    
    public User user(Long id) {
        return userService.findById(id);
    }
    
    public List<User> users() {
        return userService.findAll();
    }
}
```

## منابع بیشتر

- [مستندات Spring GraphQL](https://spring.io/projects/spring-graphql)

