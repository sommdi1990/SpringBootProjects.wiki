# Spring AMQP

## تعریف و کاربرد

Spring AMQP یک پروژه Spring است که یکپارچگی با Advanced Message Queuing Protocol (AMQP) را فراهم می‌کند. این پروژه
عمدتاً برای کار با RabbitMQ استفاده می‌شود و امکان ارسال و دریافت پیام‌ها را به صورت asynchronous فراهم می‌کند.

### ویژگی‌های اصلی:

- **Message Publishing**: ارسال پیام به queue
- **Message Consumption**: دریافت و پردازش پیام‌ها
- **Exchange Types**: پشتیبانی از انواع exchange (direct, topic, fanout, headers)
- **Transaction Support**: پشتیبانی از تراکنش‌ها
- **Error Handling**: مدیریت خطاها

### موارد استفاده:

- Asynchronous Processing
- Event-Driven Architecture
- Task Queues
- Message Routing
- Microservices Communication

## نحوه کار

RabbitMQ با استفاده از Exchange و Queue کار می‌کند:

1. **Producer**: پیام را به Exchange ارسال می‌کند
2. **Exchange**: پیام را بر اساس routing key به queue مناسب route می‌کند
3. **Queue**: پیام‌ها در queue ذخیره می‌شوند
4. **Consumer**: پیام‌ها را از queue می‌خواند و پردازش می‌کند

## نحوه استفاده

### 1. ساختار پروژه

```
spring-amqp/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/springboot/amqp/
│   │   │       ├── SpringAmqpApplication.java
│   │   │       ├── config/
│   │   │       │   └── RabbitMQConfig.java
│   │   │       ├── producer/
│   │   │       └── consumer/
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
        <artifactId>spring-boot-starter-amqp</artifactId>
    </dependency>
</dependencies>
```

### 3. پیکربندی RabbitMQ

```java
@Configuration
public class RabbitMQConfig {
    
    public static final String QUEUE = "test-queue";
    public static final String EXCHANGE = "test-exchange";
    public static final String ROUTING_KEY = "test-routing-key";
    
    @Bean
    public Queue queue() {
        return new Queue(QUEUE, false);
    }
    
    @Bean
    public TopicExchange exchange() {
        return new TopicExchange(EXCHANGE);
    }
    
    @Bean
    public Binding binding(Queue queue, TopicExchange exchange) {
        return BindingBuilder.bind(queue).to(exchange).with(ROUTING_KEY);
    }
}
```

### 4. ارسال پیام (Producer)

```java
@RestController
@RequestMapping("/api/rabbitmq")
public class MessageProducer {
    
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    @PostMapping("/send")
    public ResponseEntity<String> sendMessage(@RequestBody String message) {
        rabbitTemplate.convertAndSend(RabbitMQConfig.EXCHANGE, 
                                      RabbitMQConfig.ROUTING_KEY, 
                                      message);
        return ResponseEntity.ok("Message sent: " + message);
    }
}
```

### 5. دریافت پیام (Consumer)

```java
@Component
public class MessageConsumer {
    
    @RabbitListener(queues = RabbitMQConfig.QUEUE)
    public void receiveMessage(String message) {
        System.out.println("Received message: " + message);
        // پردازش پیام
    }
}
```

### 6. پیکربندی (application.yml)

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: admin
    password: admin123
    listener:
      simple:
        acknowledge-mode: auto
        concurrency: 1
        max-concurrency: 10
```

### 7. اجرای پروژه

```bash
# اجرای RabbitMQ
docker-compose up -d rabbitmq

# ساخت و اجرای پروژه
mvn clean package
docker build -t spring-amqp .
docker run -p 8086:8086 --network spring-network spring-amqp

# تست ارسال پیام
curl -X POST http://localhost:8086/api/rabbitmq/send \
  -H "Content-Type: application/json" \
  -d "Hello RabbitMQ"
```

## مثال‌های پیشرفته

### مثال 1: انواع Exchange

```java
// Direct Exchange
@Bean
public DirectExchange directExchange() {
    return new DirectExchange("direct-exchange");
}

// Topic Exchange
@Bean
public TopicExchange topicExchange() {
    return new TopicExchange("topic-exchange");
}

// Fanout Exchange
@Bean
public FanoutExchange fanoutExchange() {
    return new FanoutExchange("fanout-exchange");
}
```

### مثال 2: Error Handling

```java
@Component
public class RabbitMQErrorHandler implements RabbitListenerErrorHandler {
    
    @Override
    public Object handleError(Message amqpMessage, 
                             org.springframework.messaging.Message<?> message,
                             ListenerExecutionFailedException exception) {
        System.err.println("Error processing message: " + exception.getMessage());
        // منطق مدیریت خطا
        return null;
    }
}

// استفاده
@RabbitListener(queues = "queue", errorHandler = "rabbitMQErrorHandler")
public void processMessage(String message) {
    // ...
}
```

### مثال 3: Retry Mechanism

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        retry:
          enabled: true
          initial-interval: 1000
          max-attempts: 3
          multiplier: 2
```

## منابع بیشتر

- [مستندات Spring AMQP](https://spring.io/projects/spring-amqp)
- [RabbitMQ Documentation](https://www.rabbitmq.com/documentation.html)

