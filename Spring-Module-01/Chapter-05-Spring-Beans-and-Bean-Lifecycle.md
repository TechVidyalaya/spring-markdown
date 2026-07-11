# Chapter 5 – Spring Beans and Bean Lifecycle

> **Module:** Spring Core Fundamentals

## What Is a Spring Bean?

A Spring Bean is an object created, configured, and managed by the Spring Container.

```java
@Service
public class StudentService {
}
```

## Stereotype Annotations

- `@Component`: Generic component
- `@Service`: Business service
- `@Repository`: Data access component
- `@Controller`: MVC controller
- `@RestController`: REST controller

## Creating Beans with `@Bean`

```java
@Configuration
public class AppConfig {
    @Bean
    public EmailClient emailClient() {
        return new EmailClient();
    }
}
```

Use `@Bean` for third-party classes or custom creation logic.

## Basic Bean Lifecycle

1. Bean definition is registered.
2. Bean is instantiated.
3. Dependencies are injected.
4. Initialization callbacks run.
5. Bean is used.
6. Destruction callbacks run during shutdown.

## Lifecycle Callbacks

```java
@PostConstruct
public void initialize() {
    System.out.println("Initialized");
}

@PreDestroy
public void cleanup() {
    System.out.println("Cleaned up");
}
```

## Bean Scopes

| Scope | Meaning |
|---|---|
| Singleton | One instance per container |
| Prototype | New instance for each request |
| Request | One per HTTP request |
| Session | One per HTTP session |
| Application | One per web application |

## Stateful Singleton Risk

Singleton Beans are shared. Avoid mutable request-specific fields inside them unless correctly synchronized.

## Lab

Create a service Bean with constructor logging, `@PostConstruct`, and `@PreDestroy`. Observe the order in the console.

## Interview Questions

1. What is a Spring Bean?
2. What is the default scope?
3. Difference between `@Component` and `@Bean`?
4. What are lifecycle callbacks?
5. Why should Singleton Beans usually be stateless?

## Summary

Beans are container-managed objects. Spring controls their creation, dependency injection, scope, initialization, and destruction.
