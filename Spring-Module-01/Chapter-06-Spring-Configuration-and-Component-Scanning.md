# Chapter 6 – Spring Configuration and Component Scanning

> **Module:** Spring Core Fundamentals

## Configuration Styles

### XML Configuration

Legacy approach using `<bean>` declarations.

### Java Configuration

```java
@Configuration
public class AppConfig {
    @Bean
    public EmailService emailService() {
        return new EmailService();
    }
}
```

### Annotation-Based Configuration

```java
@Service
public class StudentService {
}
```

## Component Scanning

Component scanning discovers stereotype-annotated classes and registers them as Beans.

```java
@Configuration
@ComponentScan("com.techvidyalaya")
public class AppConfig {
}
```

## Package Structure

```text
com.techvidyalaya
├── controller
├── service
├── repository
├── model
├── config
└── exception
```

Place the main configuration or Boot application class in the root package so subpackages are scanned automatically.

## `@Configuration`

Marks a class as a source of Bean definitions.

## `@Bean`

Registers the returned object as a Bean. Useful for:

- Third-party libraries
- Custom constructors
- Conditional setup
- Explicit configuration

## Common Errors

- Bean class outside the scanned package
- Duplicate Bean names
- Missing stereotype annotation
- Scanning an overly broad package
- Circular dependencies

## Lab

Create annotated service and repository components, then register a third-party-style object through `@Bean`.

## Interview Questions

1. What is component scanning?
2. What does `@Configuration` do?
3. Difference between `@Component` and `@Bean`?
4. What happens when a package is not scanned?
5. Why should the main application class be in the root package?

## Summary

Spring configuration defines what the container manages, while component scanning automates discovery and registration of application classes.
