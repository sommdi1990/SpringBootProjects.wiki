# Spring Batch

## تعریف و کاربرد

Spring Batch یک فریمورک قدرتمند برای پردازش دسته‌ای (Batch Processing) داده‌های حجیم است. این فریمورک برای پردازش حجم
زیادی از داده‌ها در یک زمان مناسب است و قابلیت‌های restart، retry و transaction management را فراهم می‌کند.

### ویژگی‌های اصلی:

- **Chunk Processing**: پردازش داده‌ها به صورت chunk
- **Transaction Management**: مدیریت تراکنش‌ها
- **Job Restart**: امکان restart کردن job‌های ناقص
- **Error Handling**: مدیریت خطاها و retry
- **Parallel Processing**: پردازش موازی
- **Job Scheduling**: زمان‌بندی job‌ها

### موارد استفاده:

- پردازش فایل‌های بزرگ
- ETL (Extract, Transform, Load) operations
- گزارش‌گیری دوره‌ای
- پردازش داده‌های مالی
- Import/Export داده‌ها
- پردازش داده‌های log

## نحوه کار

Spring Batch با استفاده از مفهوم Job و Step کار می‌کند:

1. **Job**: یک کار کامل که شامل یک یا چند Step است
2. **Step**: یک مرحله از پردازش که شامل Reader، Processor و Writer است
3. **Chunk**: واحد پردازش که شامل چندین item است
4. **ItemReader**: خواندن داده‌ها
5. **ItemProcessor**: پردازش داده‌ها
6. **ItemWriter**: نوشتن داده‌ها

### اجزای اصلی:

1. **JobRepository**: ذخیره‌سازی metadata مربوط به job‌ها
2. **JobLauncher**: اجرای job‌ها
3. **Job**: تعریف کار اصلی
4. **Step**: مراحل پردازش

## نحوه استفاده

### 1. ساختار پروژه

```
spring-batch/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/batch/
│   │   │       ├── SpringBatchApplication.java
│   │   │       ├── config/
│   │   │       │   └── BatchConfig.java
│   │   │       ├── reader/
│   │   │       ├── processor/
│   │   │       └── writer/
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
        <artifactId>spring-boot-starter-batch</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.h2database</groupId>
        <artifactId>h2</artifactId>
    </dependency>
</dependencies>
```

### 3. پیکربندی Batch

```java
@Configuration
@EnableBatchProcessing
public class BatchConfig {

    @Autowired
    private JobRepository jobRepository;
    
    @Autowired
    private PlatformTransactionManager transactionManager;

    @Bean
    public ItemReader<String> itemReader() {
        List<String> items = Arrays.asList("Item 1", "Item 2", "Item 3", "Item 4", "Item 5");
        return new ListItemReader<>(items);
    }

    @Bean
    public ItemProcessor<String, String> itemProcessor() {
        return item -> {
            System.out.println("Processing: " + item);
            return item.toUpperCase();
        };
    }

    @Bean
    public ItemWriter<String> itemWriter() {
        return items -> {
            for (String item : items) {
                System.out.println("Writing: " + item);
            }
        };
    }

    @Bean
    public Step step() {
        return new StepBuilder("step1", jobRepository)
                .<String, String>chunk(2, transactionManager)
                .reader(itemReader())
                .processor(itemProcessor())
                .writer(itemWriter())
                .build();
    }

    @Bean
    public Job job(Step step) {
        return new JobBuilder("job1", jobRepository)
                .start(step)
                .build();
    }
}
```

### 4. اجرای Job

```java
@RestController
@RequestMapping("/api/batch")
public class BatchController {
    
    @Autowired
    private JobLauncher jobLauncher;
    
    @Autowired
    private Job job;
    
    @PostMapping("/run")
    public ResponseEntity<String> runJob() {
        try {
            JobParameters jobParameters = new JobParametersBuilder()
                .addLong("time", System.currentTimeMillis())
                .toJobParameters();
            
            jobLauncher.run(job, jobParameters);
            return ResponseEntity.ok("Job started successfully");
        } catch (Exception e) {
            return ResponseEntity.status(500).body("Error: " + e.getMessage());
        }
    }
}
```

### 5. پیکربندی (application.yml)

```yaml
spring:
  batch:
    jdbc:
      initialize-schema: always
    job:
      enabled: false  # غیرفعال کردن auto-start
  datasource:
    url: jdbc:h2:tcp://h2-database:9092/~/batchdb
    driver-class-name: org.h2.Driver
```

### 6. اجرای پروژه

```bash
# اجرای H2 Database
docker-compose up -d h2-database

# ساخت و اجرای پروژه
mvn clean package
docker build -t spring-batch .
docker run -p 8085:8085 --network spring-network spring-batch

# اجرای Job
curl -X POST http://localhost:8085/api/batch/run
```

## مثال‌های پیشرفته

### مثال 1: پردازش فایل CSV

```java
@Bean
public FlatFileItemReader<User> csvReader() {
    return new FlatFileItemReaderBuilder<User>()
        .name("csvReader")
        .resource(new ClassPathResource("users.csv"))
        .delimited()
        .names("name", "email", "age")
        .targetType(User.class)
        .build();
}

@Bean
public JpaItemWriter<User> jpaWriter(EntityManagerFactory entityManagerFactory) {
    JpaItemWriter<User> writer = new JpaItemWriter<>();
    writer.setEntityManagerFactory(entityManagerFactory);
    return writer;
}
```

### مثال 2: Error Handling و Retry

```java
@Bean
public Step step() {
    return new StepBuilder("step1", jobRepository)
        .<String, String>chunk(10, transactionManager)
        .reader(itemReader())
        .processor(itemProcessor())
        .writer(itemWriter())
        .faultTolerant()
        .retryLimit(3)
        .retry(DataAccessException.class)
        .skipLimit(10)
        .skip(Exception.class)
        .build();
}
```

### مثال 3: Parallel Processing

```java
@Bean
public Step step() {
    return new StepBuilder("step1", jobRepository)
        .<String, String>chunk(10, transactionManager)
        .reader(itemReader())
        .processor(itemProcessor())
        .writer(itemWriter())
        .taskExecutor(taskExecutor())
        .build();
}

@Bean
public TaskExecutor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(5);
    executor.setMaxPoolSize(10);
    executor.setQueueCapacity(25);
    executor.initialize();
    return executor;
}
```

### مثال 4: Conditional Flow

```java
@Bean
public Job job() {
    return new JobBuilder("job1", jobRepository)
        .start(step1())
        .on("COMPLETED").to(step2())
        .on("FAILED").to(step3())
        .end()
        .build();
}
```

### مثال 5: Job Scheduling

```java
@Configuration
@EnableScheduling
public class BatchScheduler {
    
    @Autowired
    private JobLauncher jobLauncher;
    
    @Autowired
    private Job job;
    
    @Scheduled(cron = "0 0 2 * * ?") // هر روز ساعت 2 صبح
    public void runScheduledJob() {
        try {
            JobParameters jobParameters = new JobParametersBuilder()
                .addLong("time", System.currentTimeMillis())
                .toJobParameters();
            
            jobLauncher.run(job, jobParameters);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## نکات مهم

1. **Chunk Size**:
    - اندازه chunk را بر اساس حجم داده و memory تنظیم کنید
    - معمولاً بین 10 تا 1000 مناسب است

2. **Transaction Management**:
    - هر chunk در یک transaction اجرا می‌شود
    - در صورت خطا، کل chunk rollback می‌شود

3. **Job Restart**:
    - Spring Batch به صورت خودکار job‌های ناقص را track می‌کند
    - می‌توانید job را restart کنید و از جایی که متوقف شده ادامه دهد

4. **Performance**:
    - از parallel processing برای بهبود performance استفاده کنید
    - از async processing برای I/O operations استفاده کنید

## عیب‌یابی

### مشکل: Job اجرا نمی‌شود

- بررسی کنید که `@EnableBatchProcessing` اضافه شده است
- مطمئن شوید که JobRepository درست پیکربندی شده است

### مشکل: Memory Out of Memory

- اندازه chunk را کاهش دهید
- از streaming reader استفاده کنید

## منابع بیشتر

- [مستندات Spring Batch](https://spring.io/projects/spring-batch)
- [Spring Batch Reference](https://docs.spring.io/spring-batch/docs/current/reference/html/)

