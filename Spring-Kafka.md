# Spring Kafka

## تعریف و کاربرد

Spring for Apache Kafka یک پروژه Spring است که یکپارچگی با Apache Kafka را فراهم می‌کند. Kafka یک پلتفرم stream
processing توزیع‌شده است که برای ساخت pipeline‌های داده real-time و اپلیکیشن‌های stream processing استفاده می‌شود.

### ویژگی‌های اصلی:

- **Message Publishing**: ارسال پیام به Kafka topics
- **Message Consumption**: دریافت و پردازش پیام‌ها
- **Transaction Support**: پشتیبانی از تراکنش‌ها
- **Error Handling**: مدیریت خطاها
- **Kafka Streams**: پشتیبانی از Kafka Streams API

### موارد استفاده:

- Event-Driven Architecture
- Real-time Data Processing
- Log Aggregation
- Message Queuing
- Microservices Communication
- Stream Processing

## نحوه کار

Kafka با استفاده از یک معماری Publisher-Subscriber کار می‌کند:

1. **Producer**: پیام‌ها را به Topic ارسال می‌کند
2. **Topic**: کانال ارتباطی که پیام‌ها در آن ذخیره می‌شوند
3. **Consumer**: پیام‌ها را از Topic می‌خواند
4. **Broker**: سرورهای Kafka که پیام‌ها را ذخیره و مدیریت می‌کنند

### اجزای اصلی:

1. **KafkaTemplate**: برای ارسال پیام‌ها
2. **@KafkaListener**: برای دریافت پیام‌ها
3. **KafkaConsumer**: Consumer API
4. **KafkaProducer**: Producer API

## نحوه استفاده

### 1. ساختار پروژه

```
spring-kafka/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/kafka/
│   │   │       ├── SpringKafkaApplication.java
│   │   │       ├── controller/
│   │   │       │   └── KafkaController.java
│   │   │       └── consumer/
│   │   │           └── KafkaConsumer.java
│   │   └── resources/
│   │       └── application.yml
├── pom.xml
└── Dockerfile
```

### 2. وابستگی‌ها (pom.xml)

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

### 3. پیکربندی Producer

```java
@Configuration
public class KafkaProducerConfig {
    
    @Bean
    public ProducerFactory<String, String> producerFactory() {
        Map<String, Object> configProps = new HashMap<>();
        configProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        configProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        return new DefaultKafkaProducerFactory<>(configProps);
    }
    
    @Bean
    public KafkaTemplate<String, String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

### 4. ارسال پیام (Producer)

```java
@RestController
@RequestMapping("/api/kafka")
public class KafkaController {

    @Autowired
    private KafkaTemplate<String, String> kafkaTemplate;

    private static final String TOPIC = "test-topic";

    @PostMapping("/publish")
    public Map<String, String> publishMessage(@RequestBody Map<String, String> message) {
        kafkaTemplate.send(TOPIC, message.get("message"));
        Map<String, String> response = new HashMap<>();
        response.put("status", "Message published successfully");
        return response;
    }
    
    @PostMapping("/publish/{key}")
    public Map<String, String> publishWithKey(
            @PathVariable String key,
            @RequestBody Map<String, String> message) {
        kafkaTemplate.send(TOPIC, key, message.get("message"));
        return Map.of("status", "Message published with key: " + key);
    }
}
```

### 5. دریافت پیام (Consumer)

```java
@Component
public class KafkaConsumer {

    @KafkaListener(topics = "test-topic", groupId = "group-id")
    public void consume(String message) {
        System.out.println("Received message: " + message);
        // پردازش پیام
    }
    
    @KafkaListener(topics = "test-topic", groupId = "group-id")
    public void consumeWithHeaders(
            @Payload String message,
            @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
            @Header(KafkaHeaders.RECEIVED_PARTITION_ID) int partition) {
        System.out.println("Received message: " + message + 
                         " from topic: " + topic + 
                         " partition: " + partition);
    }
}
```

### 6. پیکربندی (application.yml)

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      acks: all
      retries: 3
    consumer:
      group-id: group-id
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      auto-offset-reset: earliest
      enable-auto-commit: false
```

### 7. اجرای پروژه

```bash
# اجرای Kafka با Docker
docker-compose up -d zookeeper kafka

# ساخت و اجرای پروژه
mvn clean package
docker build -t spring-kafka .
docker run -p 8084:8084 --network spring-network spring-kafka

# تست ارسال پیام
curl -X POST http://localhost:8084/api/kafka/publish \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello Kafka!"}'
```

## مثال‌های پیشرفته

### مثال 1: Custom Object Serialization

```java
// ایجاد Custom Serializer
public class UserSerializer implements Serializer<User> {
    private final ObjectMapper objectMapper = new ObjectMapper();
    
    @Override
    public byte[] serialize(String topic, User user) {
        try {
            return objectMapper.writeValueAsBytes(user);
        } catch (Exception e) {
            throw new SerializationException("Error serializing User", e);
        }
    }
}

// استفاده
@Bean
public ProducerFactory<String, User> userProducerFactory() {
    Map<String, Object> configProps = new HashMap<>();
    configProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, UserSerializer.class);
    return new DefaultKafkaProducerFactory<>(configProps);
}
```

### مثال 2: Error Handling

```java
@Component
public class KafkaErrorHandler implements ConsumerAwareErrorHandler {
    
    @Override
    public void handle(Exception exception, List<ConsumerRecord<?, ?>> records, 
                      Consumer<?, ?> consumer) {
        System.err.println("Error in Kafka consumer: " + exception.getMessage());
        // منطق مدیریت خطا
    }
}

// پیکربندی
@Bean
public ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory() {
    ConcurrentKafkaListenerContainerFactory<String, String> factory = 
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory());
    factory.setErrorHandler(new KafkaErrorHandler());
    return factory;
}
```

### مثال 3: Transaction Support

```java
@Configuration
@EnableKafka
public class KafkaTransactionConfig {
    
    @Bean
    public KafkaTransactionManager<String, String> kafkaTransactionManager() {
        return new KafkaTransactionManager<>(producerFactory());
    }
    
    @Transactional
    public void sendMessageWithTransaction(String message) {
        kafkaTemplate.send("topic", message);
        // اگر خطا رخ دهد، پیام ارسال نمی‌شود
    }
}
```

### مثال 4: Multiple Topics

```java
@Component
public class MultiTopicConsumer {
    
    @KafkaListener(topics = {"topic1", "topic2"}, groupId = "group-id")
    public void consumeFromMultipleTopics(String message) {
        System.out.println("Received: " + message);
    }
    
    @KafkaListener(topicPattern = "test-.*", groupId = "group-id")
    public void consumeWithPattern(String message) {
        System.out.println("Pattern match: " + message);
    }
}
```

## نکات مهم

1. **Consumer Groups**:
    - هر consumer group یک کپی از پیام را دریافت می‌کند
    - برای load balancing از consumer group استفاده کنید

2. **Partitions**:
    - پیام‌ها با همان key به همان partition می‌روند
    - برای ordering از key استفاده کنید

3. **Offset Management**:
    - `auto-offset-reset: earliest` برای خواندن از ابتدا
    - `auto-offset-reset: latest` برای خواندن فقط پیام‌های جدید

4. **Performance**:
    - از batch processing استفاده کنید
    - تعداد partitions را بر اساس throughput تنظیم کنید

## عیب‌یابی

### مشکل: Connection refused

- مطمئن شوید که Kafka در حال اجرا است
- بررسی کنید که bootstrap-servers درست است

### مشکل: Consumer lag

- تعداد consumers را افزایش دهید
- batch size را تنظیم کنید

## منابع بیشتر

- [مستندات Spring Kafka](https://spring.io/projects/spring-kafka)
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)

