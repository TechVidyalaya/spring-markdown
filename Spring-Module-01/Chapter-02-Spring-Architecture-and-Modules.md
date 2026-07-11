# Chapter 2 – Spring Architecture and Modules

> **Module:** Spring Core Fundamentals

## Learning Objectives

- Understand Spring's modular architecture.
- Explain the Core Container.
- Identify important Spring modules.
- Understand how modules work together.

## Modular Architecture

Spring is a collection of modules rather than one large library. Applications include only the modules they need.

## Core Container

The Core Container is the foundation of Spring.

### Core

Provides fundamental utilities and IoC support.

### Beans

Provides Bean creation, configuration, and lifecycle management.

### Context

Provides `ApplicationContext`, events, internationalization, and resource loading.

### SpEL

Spring Expression Language supports runtime access to object properties, methods, collections, and expressions.

```java
@Value("#{10 + 20}")
private int total;
```

## Major Modules

### Spring AOP

Supports logging, transactions, security, auditing, and proxy-based behavior.

### Spring Data Access

Includes JDBC support, ORM integration, transaction management, and DAO exception translation.

### Spring Web and MVC

Supports web applications, REST APIs, request handling, validation, and MVC architecture.

### Spring Test

Provides integration with JUnit, test contexts, mock web components, and transactional testing.

## Spring Container

The container:

1. Reads configuration.
2. Creates Bean definitions.
3. Instantiates Beans.
4. Injects dependencies.
5. Runs lifecycle callbacks.
6. Makes Beans available.

## BeanFactory vs ApplicationContext

| Feature | BeanFactory | ApplicationContext |
|---|---|---|
| Basic IoC | Yes | Yes |
| Events | Limited | Yes |
| Internationalization | No | Yes |
| Enterprise usage | Rare | Common |

## Enterprise Example

A banking service may use:

- Spring Core for DI
- Spring MVC for APIs
- Spring Data JPA for persistence
- Spring Security for access control
- Spring Test for automated testing

## Hands-on Lab

Create a Spring project and inspect the Maven dependency tree to locate Spring Core, Beans, Context, and Expression modules.

## Interview Questions

1. What is the Core Container?
2. What is `ApplicationContext`?
3. What is SpEL?
4. Name major Spring modules.
5. How is Spring modular?

## Summary

Spring's modular architecture allows developers to combine focused modules while relying on the Core Container for object and dependency management.
