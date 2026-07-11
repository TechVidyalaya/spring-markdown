# Chapter 8 – Advanced Bean Lifecycle Features

> **Module:** Spring Core Advanced Concepts

## Learning Objectives

- Explain the complete Bean lifecycle.
- Understand Bean definitions and post-processors.
- Use initialization and destruction callbacks.
- Understand lazy initialization and dependency ordering.
- Compare Singleton and Prototype lifecycle behavior.

## Internal Bean Creation Process

Spring first creates a **Bean Definition**, which stores metadata such as:

- Bean class
- Bean name
- Scope
- Constructor arguments
- Dependencies
- Initialization method
- Destruction method
- Lazy and primary status

A simplified lifecycle is:

```text
Read Configuration
      ↓
Register Bean Definitions
      ↓
Instantiate Bean
      ↓
Populate Properties and Inject Dependencies
      ↓
Invoke Aware Callbacks
      ↓
BeanPostProcessor Before Initialization
      ↓
@PostConstruct
      ↓
afterPropertiesSet()
      ↓
Custom initMethod
      ↓
BeanPostProcessor After Initialization
      ↓
Bean Ready
```

## Initialization Order

When multiple initialization mechanisms are used, the typical order is:

1. `@PostConstruct`
2. `InitializingBean.afterPropertiesSet()`
3. Custom `initMethod`

Using all three together is possible but usually unnecessary.

## Destruction Order

For eligible Singleton Beans:

1. `@PreDestroy`
2. `DisposableBean.destroy()`
3. Custom `destroyMethod`

## Aware Interfaces

Aware interfaces expose container information to Beans.

| Interface | Purpose |
|---|---|
| `BeanNameAware` | Receive the Bean name |
| `BeanFactoryAware` | Access the BeanFactory |
| `ApplicationContextAware` | Access the application context |
| `EnvironmentAware` | Access environment properties |

```java
@Component
public class AuditService implements BeanNameAware {
    @Override
    public void setBeanName(String name) {
        System.out.println("Bean name: " + name);
    }
}
```

Use these sparingly because they couple application code to Spring infrastructure.

## `BeanPostProcessor`

A `BeanPostProcessor` can inspect or modify Beans before and after initialization.

```java
@Component
public class LoggingBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessBeforeInitialization(
            Object bean, String beanName) {
        System.out.println("Before init: " + beanName);
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(
            Object bean, String beanName) {
        System.out.println("After init: " + beanName);
        return bean;
    }
}
```

Spring uses post-processors internally for features such as annotation handling, AOP proxies, and transaction support.

## Proxies and the Final Bean Reference

`postProcessAfterInitialization()` may return a proxy rather than the original object. Therefore, the object stored in the container may wrap the original Bean.

This is important for:

- `@Transactional`
- Spring AOP
- Method security
- Caching annotations
- Async method execution

## `@PostConstruct`

Runs after dependency injection and before the Bean is ready.

```java
@PostConstruct
public void initializeCache() {
    // Validate configuration or warm a small cache
}
```

Keep this method fast. A failure usually prevents the application context from starting.

## `@PreDestroy`

Runs during graceful shutdown for eligible Beans.

```java
@PreDestroy
public void shutdown() {
    // Close custom resources or stop background tasks
}
```

## `InitializingBean` and `DisposableBean`

```java
public class ReportService
        implements InitializingBean, DisposableBean {

    @Override
    public void afterPropertiesSet() {}

    @Override
    public void destroy() {}
}
```

These work but couple the class directly to Spring APIs. Annotation or custom methods are usually cleaner.

## Custom Init and Destroy Methods

```java
@Bean(initMethod = "start", destroyMethod = "stop")
public Worker worker() {
    return new Worker();
}
```

Useful for third-party classes that cannot be annotated.

## Lazy Initialization

```java
@Service
@Lazy
public class ExpensiveReportService {
}
```

The Bean is created only when first requested.

### Advantages

- Faster startup in some applications
- Avoids creating unused expensive objects

### Risks

- Errors appear later at runtime
- First request may be slower
- Startup validation becomes less complete

## `@DependsOn`

```java
@Component
@DependsOn("databaseInitializer")
public class ReportService {
}
```

This controls initialization order, not normal method-level dependency injection. Prefer actual constructor dependencies when one Bean truly requires another.

## Singleton vs Prototype Lifecycle

### Singleton

Spring manages creation, initialization, use, and destruction.

### Prototype

Spring creates and initializes the Bean, but does not automatically run destruction callbacks when the client stops using it.

Prototype Beans that own resources require explicit cleanup by application code.

## Bean Factory Post-Processor vs Bean Post-Processor

| Extension Point | Works On | Timing |
|---|---|---|
| `BeanFactoryPostProcessor` | Bean definitions | Before Bean creation |
| `BeanPostProcessor` | Bean instances | Before/after initialization |

A factory post-processor changes metadata; a Bean post-processor changes or wraps actual objects.

## Failure During Initialization

When an initialization callback throws an exception:

- Bean creation fails.
- Dependent Beans may also fail.
- The application context may stop refreshing.
- Spring destroys already-created eligible Singletons during cleanup.

## Circular Dependencies

Constructor-based circular dependencies fail because neither Bean can be created first.

```text
ServiceA → ServiceB → ServiceA
```

The best solution is to redesign responsibilities rather than hide the issue with lazy injection.

## Enterprise Examples

During startup:

- Validate required configuration
- Build client objects
- Register metrics
- Warm a small cache
- Start controlled background resources

During shutdown:

- Stop executors
- Close custom clients
- Flush buffers
- Stop consumers
- Release file or socket resources

## Common Mistakes

- Running long database jobs in `@PostConstruct`
- Starting unmanaged threads
- Assuming Prototype destruction is automatic
- Depending on incidental creation order
- Using Aware interfaces in normal business services
- Returning `null` from a `BeanPostProcessor`
- Calling proxied methods from inside the same class and expecting AOP interception

## Hands-on Lab

Create an application containing:

1. A Bean with constructor logging.
2. Constructor Injection.
3. `BeanNameAware`.
4. `@PostConstruct`.
5. `InitializingBean`.
6. Custom init and destroy methods.
7. `@PreDestroy`.
8. A custom `BeanPostProcessor`.
9. A lazy Bean.
10. A Prototype Bean requiring manual cleanup.

Record the console output and identify the exact order.

## Interview Questions

1. What is a Bean Definition?
2. Explain the complete Bean lifecycle.
3. What is a `BeanPostProcessor`?
4. Difference between `BeanFactoryPostProcessor` and `BeanPostProcessor`?
5. Why can `postProcessAfterInitialization()` return a proxy?
6. What happens when `@PostConstruct` fails?
7. Does Spring destroy Prototype Beans automatically?
8. What is the difference between `@DependsOn` and constructor dependency?
9. Why can constructor-based circular dependencies not be resolved?
10. How do Spring transactions depend on Bean post-processing?

## Summary

The advanced Bean lifecycle explains how Spring turns metadata into fully initialized, potentially proxied objects. Understanding these extension points is essential for debugging Spring behavior, using AOP-based features correctly, and managing enterprise resources safely.
