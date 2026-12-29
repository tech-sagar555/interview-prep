# Spring Bean Lifecycle

## 1. The Big Picture

A Spring bean passes through three phases:

```text
CONTAINER STARTUP
├── 1. Read bean definitions (metadata)
└── 2. BeanFactoryPostProcessors modify definitions

PER-BEAN CREATION
├── 3. Instantiate: constructor
├── 4. Populate dependencies: dependency injection
├── 5. Invoke Aware callbacks
├── 6. Run BeanPostProcessor.beforeInitialization
├── 7. Run @PostConstruct
├── 8. Run InitializingBean.afterPropertiesSet()
├── 9. Run custom init method
└── 10. Run BeanPostProcessor.afterInitialization

BEAN IN USE
└── Application context provides the bean

SHUTDOWN
├── 11. Run @PreDestroy
├── 12. Run DisposableBean.destroy()
└── 13. Run custom destroy method
```

> **Important**
>
> - Steps 3–13 apply to singleton beans, the default scope.
> - Spring does not destroy prototype beans.
> - Spring creates prototypes when requested and leaves cleanup to the application.

---

## 2. Full Lifecycle Example

### Service Bean

```java
@Component
public class OrderService implements
        BeanNameAware,
        BeanFactoryAware,
        ApplicationContextAware,
        InitializingBean,
        DisposableBean {

    private final PaymentClient paymentClient;
    @Autowired
    private AuditLogger auditLogger;

    @Value("${order.max-items:100}")
    private int maxItems;

    public OrderService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;

        System.out.println(
            "3. Constructor | auditLogger=" + auditLogger
                + " maxItems=" + maxItems
        );
    }

    @Autowired
    public void setAuditLogger2(AuditLogger logger) {
        System.out.println("4. Setter injection");
    }

    @Override
    public void setBeanName(String name) {
        System.out.println("5a. BeanNameAware | " + name);
    }

    @Override
    public void setBeanFactory(BeanFactory beanFactory) {
        System.out.println("5b. BeanFactoryAware");
    }

    @Override
    public void setApplicationContext(ApplicationContext context) {
        System.out.println("5c. ApplicationContextAware");
    }

    @PostConstruct
    public void postConstruct() {
        System.out.println(
            "7. @PostConstruct | maxItems=" + maxItems
        );
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("8. afterPropertiesSet");
    }

    public void customInit() {
        System.out.println("9. custom init-method");
    }

    @PreDestroy
    public void preDestroy() {
        System.out.println("11. @PreDestroy");
    }

    @Override
    public void destroy() {
        System.out.println("12. DisposableBean.destroy");
    }

    public void customDestroy() {
        System.out.println("13. custom destroy-method");
    }
}
```

### Bean Configuration

```java
@Configuration
public class AppConfig {

    @Bean(
        initMethod = "customInit",
        destroyMethod = "customDestroy"
    )
    public OrderService orderService(PaymentClient paymentClient) {
        return new OrderService(paymentClient);
    }
}
```

Use `@Bean(initMethod = "...", destroyMethod = "...")` when the bean cannot be annotated, or for third-party classes.

### BeanPostProcessor

```java
@Component
public class LoggingBpp implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
            Object bean,
            String beanName) {

        if ("orderService".equals(beanName)) {
            System.out.println(
                "6. BeanPostProcessor.beforeInitialization"
            );
        }

        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
            Object bean,
            String beanName) {

        if ("orderService".equals(beanName)) {
            System.out.println(
                "10. BeanPostProcessor.afterInitialization"
            );
        }

        // This may return a different object, such as a proxy.
        return bean;
    }
}
```

### BeanFactoryPostProcessor

```java
@Component
public class LoggingBfpp implements BeanFactoryPostProcessor {

    @Override
    public void postProcessBeanFactory(
            ConfigurableListableBeanFactory beanFactory) {

        System.out.println(
            "2. BeanFactoryPostProcessor"
                + " | definitions loaded: "
                + beanFactory.getBeanDefinitionCount()
                + ", no beans instantiated yet"
        );
    }
}
```

Declare bean factory post-processors with static `@Bean` methods:

```java
@Bean
public static BeanFactoryPostProcessor myBfpp() {
    return beanFactory -> {
        // Modify bean definitions.
    };
}
```

### Expected Output

```text
2. BeanFactoryPostProcessor | definitions loaded: 87, no beans instantiated yet
3. Constructor | auditLogger=null maxItems=0
4. Setter injection
5a. BeanNameAware | orderService
5b. BeanFactoryAware
5c. ApplicationContextAware
6. BPP.beforeInitialization
7. @PostConstruct | maxItems=100
8. afterPropertiesSet
9. custom init-method
10. BPP.afterInitialization
   ... application runs ...
11. @PreDestroy
12. DisposableBean.destroy
13. custom destroy-method
```

The constructor runs before field and setter injection. Therefore, constructor code cannot safely use fields populated through `@Autowired` or `@Value`.

---

## 3. Lifecycle Steps in Detail

### Steps 1–2: Bean Definitions

Spring reads metadata from:

- `@Component` scanning
- `@Configuration` classes
- `@Bean` methods
- Auto-configuration imports

This metadata becomes `BeanDefinition` objects. A bean definition is a recipe, not yet a bean instance.

`BeanFactoryPostProcessor` can modify definitions before beans are instantiated.

Common implementations include:

- `PropertySourcesPlaceholderConfigurer`
- `ConfigurationClassPostProcessor`
- `ConfigurationPropertiesBindingPostProcessor`

`BeanDefinitionRegistryPostProcessor` is a more powerful subtype that can register additional bean definitions.

Declare `BeanFactoryPostProcessor` beans as static `@Bean` methods. Otherwise, Spring may instantiate the enclosing `@Configuration` class too early.

---

### Step 3: Instantiation

Spring calls the bean constructor.

When a class has only one constructor, `@Autowired` is implicit.

```java
@Component
public class ReportService {

    private final ReportRepository repository;

    public ReportService(ReportRepository repository) {
        this.repository = repository;
    }
}
```

Constructor dependencies are created before the bean itself.

#### Instantiation Short-Circuit

An `InstantiationAwareBeanPostProcessor` can return an existing object in `postProcessBeforeInstantiation()`. In that case, Spring skips the constructor.

AOP uses this hook for some proxying scenarios.

#### Why Constructor Injection Is Recommended

- Fields can be `final`.
- Required dependencies are explicit.
- Beans cannot be half-initialized.
- Classes are easier to instantiate in tests.

---

### Step 4: Dependency Injection

Spring populates properties through:

- `@Autowired`
- `@Value`
- `@Resource`
- Setter injection
- Field injection

`AutowiredAnnotationBeanPostProcessor` handles `@Autowired` and `@Value`.

---

### Step 5: Aware Callbacks

Aware interfaces give beans access to container infrastructure.

The fixed order is:

1. `BeanNameAware`
2. `BeanClassLoaderAware`
3. `BeanFactoryAware`
4. `EnvironmentAware`
5. `EmbeddedValueResolverAware`
6. `ResourceLoaderAware`
7. `ApplicationEventPublisherAware`
8. `MessageSourceAware`
9. `ApplicationContextAware`

The first three run directly. The remaining callbacks are invoked through `ApplicationContextAwareProcessor`.

#### Example

```java
@Component
public class SpringContext implements ApplicationContextAware {

    private static ApplicationContext context;

    @Override
    public void setApplicationContext(ApplicationContext context) {
        SpringContext.context = context;
    }

    public static <T> T getBean(Class<T> type) {
        return context.getBean(type);
    }
}
```

Use these sparingly because they turn application code into a service locator and hide dependencies.

---

### Steps 6 and 10: BeanPostProcessor

A `BeanPostProcessor` runs for every bean, before and after initialization.

| BeanPostProcessor | Responsibility |
|---|---|
| `CommonAnnotationBeanPostProcessor` | Invokes `@PostConstruct` and `@PreDestroy` |
| `AutowiredAnnotationBeanPostProcessor` | Handles `@Autowired` and `@Value` |
| `AbstractAutoProxyCreator` | Creates AOP proxies |
| `ConfigurationPropertiesBindingPostProcessor` | Binds `@ConfigurationProperties` |

#### Custom BeanPostProcessor Example

```java
@Component
public class EncryptedFieldBpp implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
            Object bean,
            String beanName) {

        for (Field field : bean.getClass().getDeclaredFields()) {
            if (field.isAnnotationPresent(Encrypted.class)) {
                field.setAccessible(true);

                Object rawValue = ReflectionUtils.getField(field, bean);
                ReflectionUtils.setField(
                    field,
                    bean,
                    decrypt((String) rawValue)
                );
            }
        }

        return bean;
    }
}
```

The object returned by `postProcessAfterInitialization()` is what consuming beans receive.

For transactional beans, this object may be a JDK or CGLIB proxy rather than the original bean instance.

#### Proxy and Self-Invocation

```java
@Service
public class ReportService {

    public void generate() {
        this.save();
    }

    @Transactional
    public void save() {
        // Transaction logic
    }
}
```

A call through `this.save()` bypasses the proxy. Therefore, `@Transactional` is ignored.

Avoid self-invocation by:

- Extracting the method into another bean.
- Injecting a lazy proxy of the bean.
- Using explicit transaction APIs where appropriate.

---

### Step 7: @PostConstruct

`@PostConstruct` runs after dependency injection.

```java
@Component
public class CountryCache {

    private final CountryRepository repository;
    private Map<String, Country> cache;

    public CountryCache(CountryRepository repository) {
        this.repository = repository;
    }

    @PostConstruct
    void warmUp() {
        cache = repository.findAll()
            .stream()
            .collect(toMap(Country::code, identity()));
    }
}
```

#### Rules

- The method must return `void`.
- It takes no arguments.
- Its visibility can be public or private.
- An exception fails bean creation and usually application startup.
- Use `jakarta.annotation.PostConstruct` in Spring Boot 3 and Jakarta EE 9+.
- Older applications use `javax.annotation.PostConstruct`.

---

### Step 8: InitializingBean.afterPropertiesSet()

```java
public class CustomComponent implements InitializingBean {

    @Override
    public void afterPropertiesSet() {
        // Perform initialization.
    }
}
```

It performs the same general role as `@PostConstruct`, but couples application code to Spring.

Prefer `@PostConstruct` for application classes. Framework code may use `InitializingBean`.

---

### Step 9: Custom Init Method

A custom init method is useful for third-party classes:

```java
@Bean(initMethod = "start")
public ExternalClient externalClient() {
    return new ExternalClient();
}
```

If `@PostConstruct`, `afterPropertiesSet()`, and a custom init method are all defined, Spring runs them in that order:

1. `@PostConstruct`
2. `afterPropertiesSet()`
3. Custom init method

Spring skips the custom init method if it refers to the same method as `afterPropertiesSet()`.

---

### Step 10: After-Initialization

The bean is ready for use.

Spring may wrap it in an AOP proxy during this step.

This means AOP annotations are not available during `@PostConstruct`:

- `@Transactional`
- `@Async`
- `@Cacheable`
- `@Retryable`

---

## 4. Hooks After All Singleton Beans Are Initialized

### SmartInitializingSingleton

`SmartInitializingSingleton.afterSingletonsInstantiated()` runs after every singleton is fully initialized.

Use it when initialization depends on multiple application beans.

It is used by Spring internally to register `@EventListener` methods.

### SmartLifecycle

Use `SmartLifecycle` for resources that require controlled startup and shutdown:

- Kafka consumers
- Message listeners
- Schedulers
- Socket listeners
- Background threads

```java
@Component
public class PollerLifecycle implements SmartLifecycle {

    private volatile boolean running;

    @Override
    public void start() {
        running = true;
        // Start the poller.
    }

    @Override
    public void stop() {
        running = false;
        // Drain and join threads.
    }

    @Override
    public boolean isRunning() {
        return running;
    }

    @Override
    public int getPhase() {
        return 100;
    }
}
```

Lifecycle phases control startup and shutdown:

- Lower phases start first.
- Lower phases stop last.

### Application Context Events

Startup lifecycle generally proceeds as follows:

1. All beans are initialized.
2. `SmartLifecycle.start()` is called.
3. `ContextRefreshedEvent` is published.
4. Spring Boot publishes `ApplicationStartedEvent`.
5. `CommandLineRunner` and `ApplicationRunner` execute.
6. Spring Boot publishes `ApplicationReadyEvent`.

---

## 5. Choosing the Correct Startup Hook

| Need | Recommended Hook |
|---|---|
| Derive state from an injected dependency | `@PostConstruct` |
| Validate initialization state | `@PostConstruct` |
| Start a listener or scheduler | `SmartLifecycle` |
| Run once the application is fully ready | `ApplicationReadyEvent` or `ApplicationRunner` |
| Run one startup task | `CommandLineRunner` or `ApplicationRunner` |

Do not start external listeners in `@PostConstruct`.

The application may not be ready for traffic, health checks may not be available, and graceful shutdown ordering may be incorrect.

---

## 6. Bean Destruction

Destroy callbacks run when:

- `context.close()` is called.
- Spring's JVM shutdown hook executes.
- Spring Boot receives a shutdown signal.

Destruction order is:

1. `ContextClosedEvent`
2. `SmartLifecycle.stop()` in reverse phase order
3. `@PreDestroy`
4. `DisposableBean.destroy()`
5. Custom destroy method

```java
@PreDestroy
void flushMetrics() {
    metricsBuffer.flushToBackend();
}
```

If bean A depends on bean B, Spring destroys A before B.

### Destroy Method Examples

- `HikariDataSource` uses inferred `close()`.
- Public `close()` and `shutdown()` methods are inferred for `@Bean` definitions.
- `ThreadPoolTaskExecutor.destroy()` can wait for running tasks if configured.

```java
@Bean
public ThreadPoolTaskExecutor executor() {
    ThreadPoolTaskExecutor executor =
        new ThreadPoolTaskExecutor();

    executor.setWaitForTasksToCompleteOnShutdown(true);

    return executor;
}
```

`@PreDestroy` does not run on:

- `kill -9`
- JVM crashes
- Process termination caused by power loss
- Abrupt container termination that skips JVM shutdown hooks

Do not use it for data that cannot be reconstructed or safely persisted another way.

---

## 7. Bean Scopes

| Scope | Created | Destroy Callbacks |
|---|---|---|
| `singleton` | Once, eagerly at startup by default | Yes |
| `prototype` | Every `getBean()` or injection | No |
| `request` | Once per HTTP request | By the request scope |
| `session` | Once per HTTP session | By the session scope |
| `@Lazy` singleton | On first use | Yes |

### Prototype Injection Problem

A prototype injected into a singleton is resolved only once:

```java
@Service
public class Worker {

    private final Task task;

    public Worker(Task task) {
        this.task = task;
    }
}
```

The prototype effectively becomes a singleton-like dependency.

Use `ObjectProvider` to request a fresh instance:

```java
@Service
public class Worker {

    private final ObjectProvider<Task> tasks;

    public Worker(ObjectProvider<Task> tasks) {
        this.tasks = tasks;
    }

    public void run() {
        Task task = tasks.getObject();
        // Use and clean up the prototype instance.
    }
}
```

Prototype beans never receive Spring-managed destruction callbacks. The application must close or release prototype resources explicitly.

---

## 8. Common Gotchas

1. **Using injected fields in constructors**

   Fields are null or unset in the constructor. Use constructor injection or `@PostConstruct`.

2. **Using transactional or asynchronous annotations in `@PostConstruct`**

   Proxies do not exist until step 10. Use `ApplicationReadyEvent`, `ApplicationRunner`, or an explicit `TransactionTemplate`.

3. **Self-invocation bypasses proxies**

   Calls through `this.method()` bypass Spring AOP.

4. **Constructor circular dependencies**

   Constructor cycles fail with `BeanCurrentlyInCreationException`.

   Fix the design rather than enabling `spring.main.allow-circular-references=true`.

5. **Heavy `@PostConstruct` work**

   Remote calls and expensive initialization increase startup time and can block deployment.

6. **BeanPostProcessors depending on other beans**

   The dependency bean may be created early and skip processing by the other post-processors.

7. **Prototype beans requiring cleanup**

   Spring does not invoke destruction callbacks for prototypes.

8. **Using `@Lazy` without instantiation**

   Non-singleton destruction callbacks do not run for lazy beans that were never created.

---

## 9. Observability

To see bean creation and lifecycle behavior:

```properties
logging.level.org.springframework.beans.factory=DEBUG
```

To show Spring Boot's auto-configuration report:

```bash
java -jar application.jar --debug
```

In Spring Boot Actuator:

- `/actuator/beans` lists beans and dependencies.
- `/actuator/startup` shows startup timing per bean.

`/actuator/startup` requires `BufferingApplicationStartup`.

---

## 10. One-Line Summary

**Define bean metadata, post-process definitions, instantiate, inject, invoke Aware callbacks, run pre-init hooks, execute initialization, create proxies, make the bean available, and then destroy it in dependency-reverse order.**
