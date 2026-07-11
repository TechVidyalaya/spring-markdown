# Chapter 4 – Dependency Injection and Inversion of Control

> **Module:** Spring Core Fundamentals

## What Is a Dependency?

A dependency is an object required by another object.

```java
public class StudentService {
    private final StudentRepository repository;
}
```

## Tight Coupling

```java
public class StudentService {
    private final StudentRepository repository = new StudentRepository();
}
```

This makes implementations harder to replace and tests harder to isolate.

## Inversion of Control

IoC transfers responsibility for object creation and wiring from application code to the Spring Container.

## Dependency Injection

DI is the mechanism Spring uses to implement IoC.

### Constructor Injection

```java
@Service
public class StudentService {
    private final StudentRepository repository;

    public StudentService(StudentRepository repository) {
        this.repository = repository;
    }
}
```

Constructor Injection is recommended because dependencies are explicit, mandatory, immutable, and easy to test.

### Setter Injection

```java
@Autowired
public void setRepository(StudentRepository repository) {
    this.repository = repository;
}
```

Useful for optional or replaceable dependencies.

### Field Injection

```java
@Autowired
private StudentRepository repository;
```

Concise, but hides dependencies and complicates testing. Avoid it in production code.

## Comparison

| Type | Best Use |
|---|---|
| Constructor | Required dependencies |
| Setter | Optional dependencies |
| Field | Small demos only |

## How Spring Resolves Dependencies

1. Detects constructor parameters.
2. Searches the container for matching Bean types.
3. Resolves ambiguity using `@Primary` or `@Qualifier`.
4. Injects the selected Beans.
5. Reports an error if no valid candidate exists.

## Lab

Create repository, service, and controller classes. Connect them using Constructor Injection.

## Interview Questions

1. What is IoC?
2. What is DI?
3. Why is Constructor Injection preferred?
4. What are the disadvantages of Field Injection?
5. What happens when a required Bean is missing?

## Summary

IoC and DI reduce coupling by allowing Spring to create and connect application objects.
