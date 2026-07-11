# Chapter 3 – Setting Up the Spring Development Environment

> **Module:** Spring Core Fundamentals

## Required Tools

| Tool | Purpose |
|---|---|
| JDK 21 LTS | Compile and run Java |
| IntelliJ IDEA | Development environment |
| Maven | Build and dependency management |
| Git | Version control |
| Spring Initializr | Project generation |

## Verify Java

```bash
java -version
javac -version
```

## Verify Maven

```bash
mvn -version
```

## Create a Project

Recommended Spring Initializr values:

- Project: Maven
- Language: Java
- Group: `com.techvidyalaya`
- Artifact: `spring-demo`
- Packaging: Jar
- Java: 21

## Project Structure

```text
spring-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
├── pom.xml
├── mvnw
└── mvnw.cmd
```

## Main Application Class

```java
@SpringBootApplication
public class SpringDemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringDemoApplication.class, args);
    }
}
```

## Run the Application

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

## Common Problems

| Problem | Resolution |
|---|---|
| Java not found | Configure `JAVA_HOME` and PATH |
| Wrong JDK in IDE | Select JDK 21 in project settings |
| Dependencies fail | Check network and Maven settings |
| Port 8080 occupied | Stop the process or change the port |

## Best Practices

- Prefer Maven Wrapper.
- Commit `pom.xml`, wrapper files, and source code.
- Do not commit build output such as `target/`.
- Keep package names lowercase.
- Place the main class in the root package.

## Lab

Generate, open, build, and run a Spring project. Confirm that the application starts without errors.

## Summary

A correct development setup prevents avoidable build and runtime issues and prepares learners for Spring application development.
