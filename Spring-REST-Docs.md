# Spring REST Docs

## تعریف و کاربرد

Spring REST Docs یک ابزار برای مستندسازی REST API است که با استفاده از تست‌ها، مستندات دقیق و به‌روز تولید می‌کند.

### ویژگی‌های اصلی:

- **Test-driven**: مستندات از تست‌ها تولید می‌شوند
- **Accurate**: همیشه به‌روز و دقیق
- **Multiple Formats**: پشتیبانی از AsciiDoc, Markdown, HTML

## نحوه استفاده

### 1. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.restdocs</groupId>
        <artifactId>spring-restdocs-mockmvc</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 2. ایجاد Test

```java
@SpringBootTest
@AutoConfigureRestDocs
class UserControllerTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void getUser() throws Exception {
        mockMvc.perform(get("/api/users/{id}", 1))
            .andExpect(status().isOk())
            .andDo(document("get-user",
                pathParameters(
                    parameterWithName("id").description("User ID")
                ),
                responseFields(
                    fieldWithPath("id").description("User ID"),
                    fieldWithPath("name").description("User name")
                )
            ));
    }
}
```

## منابع بیشتر

- [مستندات Spring REST Docs](https://spring.io/projects/spring-restdocs)

