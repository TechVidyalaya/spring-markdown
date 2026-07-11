# Chapter 7 – Autowiring and Dependency Resolution

> **Module:** Spring Core Fundamentals

## Autowiring

Autowiring allows Spring to resolve and inject dependencies automatically.

Constructor Injection does not require `@Autowired` when a class has a single constructor.

```java
@Service
public class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

## Multiple Implementations

```java
public interface PaymentService {
    void pay();
}
```

```java
@Service
public class UpiPaymentService implements PaymentService {
    public void pay() {}
}
```

```java
@Service
public class CardPaymentService implements PaymentService {
    public void pay() {}
}
```

Without guidance, Spring throws `NoUniqueBeanDefinitionException`.

## `@Primary`

```java
@Service
@Primary
public class CardPaymentService implements PaymentService {
    public void pay() {}
}
```

Marks the default candidate.

## `@Qualifier`

```java
public OrderService(
        @Qualifier("upiPaymentService") PaymentService paymentService) {
    this.paymentService = paymentService;
}
```

Selects a specific Bean.

## Resolution Priority

A simplified resolution order:

1. Match by type.
2. Apply `@Qualifier` when present.
3. Prefer a `@Primary` candidate.
4. Consider the injection-point name when applicable.
5. Throw an error if ambiguity remains.

## Optional Dependencies

Prefer `Optional<T>` or `ObjectProvider<T>` when a dependency is genuinely optional.

```java
public NotificationService(Optional<SmsClient> smsClient) {
}
```

## Best Practices

- Prefer Constructor Injection.
- Use interfaces for replaceable behavior.
- Use `@Qualifier` for explicit selection.
- Use `@Primary` only for a sensible default.
- Avoid making dependencies optional without a clear reason.

## Lab

Build three payment implementations, set one as primary, and inject another with a qualifier.

## Summary

Autowiring connects Beans by type. `@Primary` establishes a default, while `@Qualifier` provides explicit selection.
