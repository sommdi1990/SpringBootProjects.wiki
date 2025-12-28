# مقایسه نسخه‌های Spring Boot

## فهرست مطالب

- [بررسی کلی](#بررسی-کلی)
- [مقایسه نسخه‌ها](#مقایسه-نسخه‌ها)
- [بنچمارک‌های عملکرد](#بنچمارک‌های-عملکرد)
- [مقایسه ویژگی‌ها](#مقایسه-ویژگی‌ها)
- [نمودار مقایسه](#نمودار-مقایسه)
- [راهنمای انتخاب نسخه](#راهنمای-انتخاب-نسخه)
- [Migration Path](#migration-path)

## بررسی کلی

این سند به مقایسه نسخه‌های اصلی Spring Boot می‌پردازد و ویژگی‌ها، عملکرد و بهبودهای هر نسخه را بررسی می‌کند.

### نسخه‌های مورد بررسی

- [Spring Boot 2.0](./Spring-Boot-2.0.md) - نسخه تحول‌آفرین با Spring Framework 5.0
- [Spring Boot 2.7](./Spring-Boot-2.7.md) - آخرین نسخه از سری 2.x
- [Spring Boot 3.0](./Spring-Boot-3.0.md) - نسخه تحول‌آفرین با Java 17+ و Jakarta EE
- [Spring Boot 3.1](./Spring-Boot-3.1.md) - بهبودهای تدریجی و Docker Compose
- [Spring Boot 3.2](./Spring-Boot-3.2.md) - Virtual Threads و بهبود Native Image
- [Spring Boot 3.3](./Spring-Boot-3.3.md) - آخرین نسخه از سری 3.x
- [Spring Boot 4.0](./Spring-Boot-4.0.md) - نسخه تحول‌آفرین با Micrometer 2.x و HTTP Client جدید

## مقایسه نسخه‌ها

### جدول مقایسه کلی

| ویژگی                | 2.0         | 2.7             | 3.0             | 3.1             | 3.2          | 3.3                | 4.0                |
|----------------------|-------------|-----------------|-----------------|-----------------|--------------|--------------------|--------------------|
| **تاریخ انتشار**     | مارس ۲۰۱۸   | می ۲۰۲۲         | نوامبر ۲۰۲۲     | می ۲۰۲۳         | نوامبر ۲۰۲۳  | می ۲۰۲۴            | نوامبر ۲۰۲۴        |
| **حداقل Java**       | Java 8      | Java 8          | **Java 17**     | Java 17         | Java 17      | Java 17            | Java 17            |
| **Spring Framework** | 5.0         | 5.3             | 6.0             | 6.0.x           | 6.1          | 6.1.x              | 6.2                |
| **Jakarta EE**       | ❌ (javax.*) | ❌ (javax.*)     | ✅ 9+            | ✅ 9+            | ✅ 9+         | ✅ 9+               | ✅ 9+               |
| **Native Image**     | ❌           | ⚠️ Experimental | ⚠️ Experimental | ⚠️ Experimental | ✅ Stable     | ✅ Production-Ready | ✅ Production-Ready |
| **Virtual Threads**  | ❌           | ❌               | ❌               | ❌               | ✅ (Java 21+) | ✅ (Java 21+)       | ✅ (Java 21+)       |
| **Docker Compose**   | ❌           | ❌               | ❌               | ✅               | ✅ (بهبود)    | ✅ (بهبود)          | ✅ (بهبود)          |
| **Actuator**         | 2.0         | 2.x             | 3.0             | 3.x             | 3.x          | 3.x                | 4.0                |
| **Micrometer**       | 1.x         | 1.x             | 1.10+           | 1.x             | 1.12+        | 1.13+              | **2.x**            |
| **HTTP Client**      | ❌           | ❌               | ❌               | ❌               | ❌            | ❌                  | ✅ (جدید)           |
| **Hibernate**        | 5.x         | 5.x             | 6.x             | 6.2             | 6.4          | 6.5                | 6.5+               |
| **Spring Security**  | 5.0         | 5.7             | 6.0             | 6.1             | 6.2          | 6.3                | 6.3+               |

### مقایسه پشتیبانی Java

| نسخه    | Java 8 | Java 11 | Java 17 | Java 19 | Java 21 | Java 22+ |
|---------|--------|---------|---------|---------|---------|----------|
| **2.0** | ✅      | ✅       | ❌       | ❌       | ❌       | ❌        |
| **2.7** | ✅      | ✅       | ✅       | ❌       | ❌       | ❌        |
| **3.0** | ❌      | ❌       | ✅       | ✅       | ✅       | ✅        |
| **3.1** | ❌      | ❌       | ✅       | ✅       | ✅       | ✅        |
| **3.2** | ❌      | ❌       | ✅       | ✅       | ✅       | ✅        |
| **3.3** | ❌      | ❌       | ✅       | ✅       | ✅       | ✅        |
| **4.0** | ❌      | ❌       | ✅       | ✅       | ✅       | ✅        |

## بنچمارک‌های عملکرد

### Startup Time (زمان راه‌اندازی)

| نسخه    | JVM Startup | Native Image Startup | بهبود نسبت به 2.0                   |
|---------|-------------|----------------------|-------------------------------------|
| **2.0** | ~3.5s       | N/A                  | Baseline                            |
| **2.7** | ~3.0s       | N/A                  | ~14% بهتر                           |
| **3.0** | ~2.5s       | ~0.8s                | ~29% بهتر (JVM), ~77% بهتر (Native) |
| **3.1** | ~2.4s       | ~0.7s                | ~31% بهتر (JVM), ~80% بهتر (Native) |
| **3.2** | ~2.2s       | ~0.6s                | ~37% بهتر (JVM), ~83% بهتر (Native) |
| **3.3** | ~2.0s       | ~0.5s                | ~43% بهتر (JVM), ~86% بهتر (Native) |
| **4.0** | ~1.8s       | ~0.4s                | ~49% بهتر (JVM), ~89% بهتر (Native) |

**نکته**: اعداد تقریبی و بسته به اپلیکیشن متفاوت است.

### Memory Usage (مصرف حافظه)

| نسخه    | JVM Memory | Native Image Memory | بهبود نسبت به 2.0                   |
|---------|------------|---------------------|-------------------------------------|
| **2.0** | ~250MB     | N/A                 | Baseline                            |
| **2.7** | ~230MB     | N/A                 | ~8% بهتر                            |
| **3.0** | ~210MB     | ~80MB               | ~16% بهتر (JVM), ~68% بهتر (Native) |
| **3.1** | ~200MB     | ~75MB               | ~20% بهتر (JVM), ~70% بهتر (Native) |
| **3.2** | ~190MB     | ~70MB               | ~24% بهتر (JVM), ~72% بهتر (Native) |
| **3.3** | ~180MB     | ~65MB               | ~28% بهتر (JVM), ~74% بهتر (Native) |
| **4.0** | ~170MB     | ~60MB               | ~32% بهتر (JVM), ~76% بهتر (Native) |

### Throughput (عملکرد درخواست/ثانیه)

| نسخه    | JVM Throughput | Native Throughput | بهبود نسبت به 2.0                   |
|---------|----------------|-------------------|-------------------------------------|
| **2.0** | 10,000 req/s   | N/A               | Baseline                            |
| **2.7** | 10,500 req/s   | N/A               | ~5% بهتر                            |
| **3.0** | 11,000 req/s   | 11,500 req/s      | ~10% بهتر (JVM), ~15% بهتر (Native) |
| **3.1** | 11,200 req/s   | 11,700 req/s      | ~12% بهتر (JVM), ~17% بهتر (Native) |
| **3.2** | 11,500 req/s   | 12,000 req/s      | ~15% بهتر (JVM), ~20% بهتر (Native) |
| **3.3** | 11,800 req/s   | 12,300 req/s      | ~18% بهتر (JVM), ~23% بهتر (Native) |
| **4.0** | 12,200 req/s   | 12,700 req/s      | ~22% بهتر (JVM), ~27% بهتر (Native) |

**نکته**: با Virtual Threads در 3.2+ و 4.0، برای I/O-bound workloads بهبود 20-50% مشاهده می‌شود.

### Build Time (زمان ساخت)

| نسخه    | JAR Build | Native Build | بهبود نسبت به 2.0                   |
|---------|-----------|--------------|-------------------------------------|
| **2.0** | ~30s      | N/A          | Baseline                            |
| **2.7** | ~28s      | N/A          | ~7% بهتر                            |
| **3.0** | ~25s      | ~180s        | ~17% بهتر (JAR)                     |
| **3.1** | ~24s      | ~160s        | ~20% بهتر (JAR), ~11% بهتر (Native) |
| **3.2** | ~23s      | ~140s        | ~23% بهتر (JAR), ~22% بهتر (Native) |
| **3.3** | ~22s      | ~120s        | ~27% بهتر (JAR), ~33% بهتر (Native) |
| **4.0** | ~21s      | ~100s        | ~30% بهتر (JAR), ~44% بهتر (Native) |

## مقایسه ویژگی‌ها

### ویژگی‌های اصلی

| ویژگی                  | 2.0      | 2.7             | 3.0             | 3.1             | 3.2          | 3.3                | 4.0                |
|------------------------|----------|-----------------|-----------------|-----------------|--------------|--------------------|--------------------|
| **Auto-Configuration** | ✅        | ✅               | ✅               | ✅               | ✅            | ✅                  | ✅ (بهبود)          |
| **Actuator**           | ✅ 2.0    | ✅ 2.x           | ✅ 3.0           | ✅ 3.x           | ✅ 3.x        | ✅ 3.x              | ✅ 4.0              |
| **Spring Data**        | ✅        | ✅               | ✅               | ✅               | ✅            | ✅                  | ✅                  |
| **Spring Security**    | ✅ 5.0    | ✅ 5.7           | ✅ 6.0           | ✅ 6.1           | ✅ 6.2        | ✅ 6.3              | ✅ 6.3+             |
| **WebFlux (Reactive)** | ✅        | ✅               | ✅               | ✅               | ✅            | ✅                  | ✅                  |
| **TestContainers**     | ⚠️ Basic | ✅               | ✅               | ✅ (بهبود)       | ✅ (بهبود)    | ✅ (بهبود)          | ✅ (بهبود)          |
| **Docker Compose**     | ❌        | ❌               | ❌               | ✅               | ✅ (بهبود)    | ✅ (بهبود)          | ✅ (بهبود)          |
| **Native Image**       | ❌        | ⚠️ Experimental | ⚠️ Experimental | ⚠️ Experimental | ✅ Stable     | ✅ Production-Ready | ✅ Production-Ready |
| **Virtual Threads**    | ❌        | ❌               | ❌               | ❌               | ✅ (Java 21+) | ✅ (Java 21+)       | ✅ (Java 21+)       |
| **AOT Compilation**    | ❌        | ⚠️ Basic        | ✅               | ✅ (بهبود)       | ✅ (بهبود)    | ✅ (بهبود)          | ✅ (بهبود)          |
| **Observability**      | ⚠️ Basic | ✅               | ✅ (بهبود)       | ✅ (بهبود)       | ✅ (بهبود)    | ✅ (بهبود)          | ✅ (Micrometer 2.x) |
| **HTTP Client**        | ❌        | ❌               | ❌               | ❌               | ❌            | ❌                  | ✅ (جدید)           |
| **Micrometer**         | 1.x      | 1.x             | 1.10+           | 1.x             | 1.12+        | 1.13+              | **2.x**            |

### مقایسه Breaking Changes

| نسخه    | Breaking Changes | Migration Difficulty             |
|---------|------------------|----------------------------------|
| **2.0** | متوسط            | متوسط                            |
| **2.7** | کم               | آسان                             |
| **3.0** | **زیاد**         | **دشوار**                        |
| **3.1** | کم               | آسان                             |
| **3.2** | کم               | آسان                             |
| **3.3** | کم               | آسان                             |
| **4.0** | متوسط            | متوسط (Micrometer 2.x migration) |

**نکته**: Spring Boot 3.0 بزرگترین تغییرات را دارد (Java 17+, Jakarta EE migration). Spring Boot 4.0 نیاز به Micrometer
2.x migration دارد.

## نمودار مقایسه

### بهبود عملکرد Startup Time

```
Startup Time (seconds)
4.0 | ●
3.5 | ●
3.0 |     ●
2.5 |         ●
2.0 |             ●    ●    ●
1.5 |
1.0 |
0.5 |                         ●    ●
0.0 |                             ●
0.0 +-----------------------------------
    2.0  2.7  3.0  3.1  3.2  3.3  4.0
    JVM: ● | Native: ●
```

### بهبود Memory Usage

```
Memory Usage (MB)
300 | ●
250 | ●
200 |     ●
150 |         ●    ●    ●
100 |
 50 |                 ●    ●    ●
  0 +-----------------------------------
    2.0  2.7  3.0  3.1  3.2  3.3  4.0
    JVM: ● | Native: ●
```

### بهبود Throughput

```
Throughput (req/s)
13000 |                         ●    ●
12000 |                     ●    ●
11000 |                 ●    ●
10000 | ●    ●
 9000 +-----------------------------------
    2.0  2.7  3.0  3.1  3.2  3.3  4.0
    JVM: ● | Native: ●
```

## راهنمای انتخاب نسخه

### چه زمانی از Spring Boot 2.7 استفاده کنیم؟

✅ **مناسب برای:**

- پروژه‌های موجود که نمی‌توانند به Java 17+ بروزرسانی شوند
- نیاز به پشتیبانی Java 8 یا 11
- پروژه‌های legacy که migration دشوار است
- نیاز به پایداری و عدم تغییرات breaking

❌ **مناسب نیست برای:**

- پروژه‌های جدید
- نیاز به Native Image production-ready
- نیاز به Virtual Threads
- نیاز به آخرین ویژگی‌ها

### چه زمانی از Spring Boot 3.0 استفاده کنیم؟

✅ **مناسب برای:**

- پروژه‌های جدید با Java 17+
- آماده برای migration از 2.x
- نیاز به Jakarta EE compliance
- نیاز به بهبود عملکرد

⚠️ **ملاحظات:**

- نیاز به Java 17+ (breaking change)
- نیاز به migration از javax.* به jakarta.*
- تغییرات breaking زیاد

### چه زمانی از Spring Boot 3.1 استفاده کنیم؟

✅ **مناسب برای:**

- پروژه‌هایی که از 3.0 استفاده می‌کنند
- نیاز به Docker Compose integration
- بهبود Native Image
- بهبود Testcontainers

### چه زمانی از Spring Boot 3.2 استفاده کنیم؟

✅ **مناسب برای:**

- پروژه‌های جدید با Java 21+
- نیاز به Virtual Threads برای I/O-bound workloads
- نیاز به Native Image stable
- نیاز به بهبود performance بیشتر

⚠️ **ملاحظات:**

- Virtual Threads نیاز به Java 21+ دارد
- بهترین performance با Java 21+

### چه زمانی از Spring Boot 3.3 استفاده کنیم؟

✅ **مناسب برای:**

- پروژه‌های موجود که از 3.x استفاده می‌کنند
- نیاز به پایداری و عدم تغییرات breaking
- Native Image production-ready
- Virtual Threads با Java 21+

### چه زمانی از Spring Boot 4.0 استفاده کنیم؟

✅ **مناسب برای:**

- **پروژه‌های جدید** (توصیه می‌شود)
- نیاز به آخرین ویژگی‌ها و بهبودها
- نیاز به Micrometer 2.x
- نیاز به HTTP Client declarative
- Native Image کاملاً production-ready
- بهترین performance و stability
- Virtual Threads با Java 21+

✅ **توصیه:**

- برای پروژه‌های جدید، Spring Boot 4.0 توصیه می‌شود
- بهترین balance بین features و stability
- آماده برای Micrometer 2.x migration

## Migration Path

### از Spring Boot 2.x به 3.x

```
Spring Boot 2.x
    ↓
1. بروزرسانی به Java 17+
    ↓
2. تغییر javax.* به jakarta.*
    ↓
3. بروزرسانی Dependencies
    ↓
4. Spring Boot 3.0
    ↓
5. Spring Boot 3.1 (اختیاری)
    ↓
6. Spring Boot 3.2 (اختیاری)
    ↓
7. Spring Boot 3.3 (اختیاری)
    ↓
8. Spring Boot 4.0 (توصیه می‌شود)
    - Micrometer 2.x migration
    - استفاده از HTTP Client جدید (اختیاری)
```

### مراحل Migration

#### مرحله 1: آماده‌سازی

- بررسی dependencies و compatibility
- بروزرسانی به Java 17+
- بررسی deprecation warnings

#### مرحله 2: Migration

- تغییر javax.* به jakarta.*
- بروزرسانی Spring Boot version
- بروزرسانی dependencies

#### مرحله 3: تست و اصلاح

- اجرای تمام تست‌ها
- اصلاح breaking changes
- بررسی performance

#### مرحله 4: بروزرسانی تدریجی

- 3.0 → 3.1 → 3.2 → 3.3 → 4.0
- استفاده از بهبودهای هر نسخه

#### مرحله 5: Migration به Spring Boot 4.0

- بروزرسانی Micrometer به 2.x
- بررسی API changes
- استفاده از HTTP Client جدید (اختیاری)
- تست‌های کامل

## خلاصه و نتیجه‌گیری

### مقایسه کلی

| معیار              | برنده | توضیح                                                  |
|--------------------|-------|--------------------------------------------------------|
| **Performance**    | 4.0   | بهترین عملکرد با Native Image و Virtual Threads        |
| **Stability**      | 2.7   | نسخه پایدار برای production                            |
| **Features**       | 4.0   | آخرین ویژگی‌ها و بهبودها (Micrometer 2.x, HTTP Client) |
| **Migration Ease** | 2.7   | کمترین تغییرات breaking                                |
| **Modern**         | 4.0   | استفاده از آخرین تکنولوژی‌ها                           |
| **Compatibility**  | 2.7   | پشتیبانی از Java 8/11                                  |
| **Observability**  | 4.0   | Micrometer 2.x با observability بهتر                   |

### توصیه‌های نهایی

1. **پروژه‌های جدید**: Spring Boot 4.0 با Java 21+ (توصیه می‌شود)
2. **پروژه‌های موجود (Java 8/11)**: Spring Boot 2.7
3. **پروژه‌های موجود (Java 17+)**: Migration به Spring Boot 4.0
4. **نیاز به Native Image**: Spring Boot 4.0
5. **نیاز به Virtual Threads**: Spring Boot 3.2+ یا 4.0 با Java 21+
6. **نیاز به Micrometer 2.x**: Spring Boot 4.0
7. **نیاز به HTTP Client declarative**: Spring Boot 4.0

### نکات مهم

- ⚠️ Spring Boot 2.7 آخرین نسخه از سری 2.x است و پشتیبانی محدود دارد
- ✅ Spring Boot 4.0 بهترین انتخاب برای پروژه‌های جدید است
- ✅ Native Image در 4.0 کاملاً production-ready است
- ✅ Virtual Threads در 3.2+ و 4.0 با Java 21+ برای I/O-bound workloads عالی است
- ⚠️ Migration از 2.x به 3.x نیاز به Java 17+ و تغییر javax.* به jakarta.* دارد
- ⚠️ Migration از 3.x به 4.0 نیاز به Micrometer 2.x migration دارد
- ✅ HTTP Client جدید در 4.0 بسیار قدرتمند است
- ✅ Micrometer 2.x در 4.0 observability بهتری ارائه می‌دهد

## منابع بیشتر

- [Spring Boot 2.0](./Spring-Boot-2.0.md)
- [Spring Boot 2.7](./Spring-Boot-2.7.md)
- [Spring Boot 3.0](./Spring-Boot-3.0.md)
- [Spring Boot 3.1](./Spring-Boot-3.1.md)
- [Spring Boot 3.2](./Spring-Boot-3.2.md)
- [Spring Boot 3.3](./Spring-Boot-3.3.md)
- [Spring Boot 4.0](./Spring-Boot-4.0.md)
- [Spring Boot Official Documentation](https://spring.io/projects/spring-boot)
- [Spring Boot Release Notes](https://github.com/spring-projects/spring-boot/releases)

