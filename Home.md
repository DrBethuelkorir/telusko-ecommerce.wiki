Welcome to the telusko-ecommerce wiki!
<html>
<body>
<!--StartFragment--><h1><span>Spring Boot Wiki: Introduction and Getting Started</span></h1><p><strong><span>Category:</span></strong><span> Java Backend Development</span><br><strong><span>Framework:</span></strong><span> Spring Boot 3.x</span><br><strong><span>Language:</span></strong><span> Java 21</span><br><strojng><span>Build Tool:</span></strong><span> Maven</span><br><strong><span>Application Type:</span></strong><span> RESTful Web Application</span></p><div><hr></div><h1><span>Table of Contents</span></h1><ol start="1"><li><p><a href="#1-introduction-to-spring-boot"><span>Introduction to Spring Boot</span></a></p></li><li><p><a href="#2-what-is-spring-framework"><span>What Is Spring Framework?</span></a></p></li><li><p><a href="#3-what-is-spring-boot"><span>What Is Spring Boot?</span></a></p></li><li><p><a href="#4-why-use-spring-boot"><span>Why Use Spring Boot?</span></a></p></li><li><p><a href="#5-spring-framework-vs-spring-boot"><span>Spring Framework vs Spring Boot</span></a></p></li><li><p><a href="#6-understanding-how-spring-boot-works"><span>Understanding How Spring Boot Works</span></a></p></li><li><p><a href="#7-core-spring-boot-concepts"><span>Core Spring Boot Concepts</span></a></p></li><li><p><a href="#8-prerequisites-and-development-environment"><span>Prerequisites and Development Environment</span></a></p></li><li><p><a href="#9-creating-your-first-spring-boot-application"><span>Creating Your First Spring Boot Application</span></a></p></li><li><p><a href="#10-understanding-the-project-structure"><span>Understanding the Project Structure</span></a></p></li><li><p><a href="#11-understanding-the-main-application-class"><span>Understanding the Main Application Class</span></a></p></li><li><p><a href="#12-creating-your-first-rest-controller"><span>Creating Your First REST Controller</span></a></p></li><li><p><a href="#13-understanding-dependency-injection"><span>Understanding Dependency Injection</span></a></p></li><li><p><a href="#14-understanding-application-configuration"><span>Understanding Application Configuration</span></a></p></li><li><p><a href="#15-running-and-testing-your-application"><span>Running and Testing Your Application</span></a></p></li><li><p><a href="#16-understanding-the-spring-boot-request-lifecycle"><span>Understanding the Spring Boot Request Lifecycle</span></a></p></li><li><p><a href="#17-common-spring-boot-annotations"><span>Common Spring Boot Annotations</span></a></p></li><li><p><a href="#18-common-beginner-mistakes"><span>Common Beginner Mistakes</span></a></p></li><li><p><a href="#19-suggested-learning-roadmap"><span>Suggested Learning Roadmap</span></a></p></li><li><p><a href="#20-official-learning-resources"><span>Official Learning Resources</span></a></p></li></ol><div><hr></div><h1><span>1. Introduction to Spring Boot</span></h1><p><span>Spring Boot is a Java-based framework used to build standalone, production-ready applications with minimal configuration.</span></p><p><span>It is built on top of the Spring Framework and simplifies the process of developing Java applications.</span></p><p><span>Before Spring Boot, developers had to configure many application components manually, including:</span></p><ul><li><p><span>Application servers.</span></p></li><li><p><span>Dependency management.</span></p></li><li><p><span>Database connections.</span></p></li><li><p><span>Web application configuration.</span></p></li><li><p><span>Security configuration.</span></p></li><li><p><span>Application deployment.</span></p></li></ul><p><span>Spring Boot simplifies these responsibilities by providing sensible defaults, automatic configuration, and embedded servers.</span></p><p><span>For example, you can create a REST API using Spring Boot without manually installing and configuring an external Tomcat server.</span></p><h3><span>What can you build with Spring Boot?</span></h3><p><span>Spring Boot can be used to develop:</span></p><ul><li><p><span>RESTful APIs.</span></p></li><li><p><span>E-commerce backends.</span></p></li><li><p><span>Banking applications.</span></p></li><li><p><span>Authentication systems.</span></p></li><li><p><span>Enterprise applications.</span></p></li><li><p><span>Microservices.</span></p></li><li><p><span>Web applications.</span></p></li><li><p><span>Cloud-based applications.</span></p></li></ul><p><strong><span>Example:</span></strong><span> If you are building an e-commerce platform, Spring Boot can handle user authentication, product management, orders, payments, and communication with a PostgreSQL database.</span></p><div><hr></div><h1><span>2. What Is Spring Framework?</span></h1><p><span>Before understanding Spring Boot, it is important to understand the Spring Framework.</span></p><p><span>The Spring Framework is a comprehensive Java framework that provides infrastructure for developing enterprise applications.</span></p><p><span>It helps developers manage application objects, dependencies, transactions, web requests, and other application responsibilities.</span></p><p><span>Some important Spring Framework modules include:</span></p>
Module | Responsibility
-- | --
Spring Core | Dependency Injection and IoC container
Spring MVC | Building web applications and REST APIs
Spring Data | Simplifying database operations
Spring Security | Authentication and authorization
Spring AOP | Aspect-oriented programming
Spring Transaction | Managing database transactions

<div><hr></div><h1><span>Conclusion</span></h1><p><span>Spring Boot simplifies Java backend development by providing automatic configuration, dependency management, embedded servers, and integration with the wider Spring ecosystem.</span></p><p><span>To become proficient in Spring Boot, focus on understanding the underlying concepts rather than simply memorizing annotations.</span></p><p><span>The most important concepts to master first are:</span></p><ol start="1"><li><p><span>Inversion of Control.</span></p></li><li><p><span>Dependency Injection.</span></p></li><li><p><span>Spring Beans.</span></p></li><li><p><span>ApplicationContext.</span></p></li><li><p><span>Auto-configuration.</span></p></li><li><p><span>Spring MVC.</span></p></li><li><p><span>REST API development.</span></p></li><li><p><span>Database integration.</span></p></li></ol><p><strong><span>Remember:</span></strong><span> Spring Boot makes application development easier, but understanding how Spring works internally is what makes you a better backend engineer.</span></p><!--EndFragment-->
</body>
</html># Spring Boot Wiki: Introduction and Getting Started

**Category:** Java Backend Development  
**Framework:** Spring Boot 3.x  
**Language:** Java 21  
**Build Tool:** Maven  
**Application Type:** RESTful Web Application

---

# Table of Contents

1. [[Introduction to Spring Boot](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#1-introduction-to-spring-boot)](#1-introduction-to-spring-boot)
2. [[What Is Spring Framework?](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#2-what-is-spring-framework)](#2-what-is-spring-framework)
3. [[What Is Spring Boot?](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#3-what-is-spring-boot)](#3-what-is-spring-boot)
4. [[Why Use Spring Boot?](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#4-why-use-spring-boot)](#4-why-use-spring-boot)
5. [[Spring Framework vs Spring Boot](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#5-spring-framework-vs-spring-boot)](#5-spring-framework-vs-spring-boot)
6. [[Understanding How Spring Boot Works](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#6-understanding-how-spring-boot-works)](#6-understanding-how-spring-boot-works)
7. [[Core Spring Boot Concepts](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#7-core-spring-boot-concepts)](#7-core-spring-boot-concepts)
8. [[Prerequisites and Development Environment](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#8-prerequisites-and-development-environment)](#8-prerequisites-and-development-environment)
9. [[Creating Your First Spring Boot Application](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#9-creating-your-first-spring-boot-application)](#9-creating-your-first-spring-boot-application)
10. [[Understanding the Project Structure](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#10-understanding-the-project-structure)](#10-understanding-the-project-structure)
11. [[Understanding the Main Application Class](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#11-understanding-the-main-application-class)](#11-understanding-the-main-application-class)
12. [[Creating Your First REST Controller](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#12-creating-your-first-rest-controller)](#12-creating-your-first-rest-controller)
13. [[Understanding Dependency Injection](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#13-understanding-dependency-injection)](#13-understanding-dependency-injection)
14. [[Understanding Application Configuration](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#14-understanding-application-configuration)](#14-understanding-application-configuration)
15. [[Running and Testing Your Application](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#15-running-and-testing-your-application)](#15-running-and-testing-your-application)
16. [[Understanding the Spring Boot Request Lifecycle](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#16-understanding-the-spring-boot-request-lifecycle)](#16-understanding-the-spring-boot-request-lifecycle)
17. [[Common Spring Boot Annotations](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#17-common-spring-boot-annotations)](#17-common-spring-boot-annotations)
18. [[Common Beginner Mistakes](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#18-common-beginner-mistakes)](#18-common-beginner-mistakes)
19. [[Suggested Learning Roadmap](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#19-suggested-learning-roadmap)](#19-suggested-learning-roadmap)
20. [[Official Learning Resources](https://github.com/DrBethuelkorir/telusko-ecommerce/wiki/_new#20-official-learning-resources)](#20-official-learning-resources)

---

# 1. Introduction to Spring Boot

Spring Boot is a Java-based framework used to build standalone, production-ready applications with minimal configuration.

It is built on top of the Spring Framework and simplifies the process of developing Java applications.

Before Spring Boot, developers had to configure many application components manually, including:

- Application servers.
- Dependency management.
- Database connections.
- Web application configuration.
- Security configuration.
- Application deployment.

Spring Boot simplifies these responsibilities by providing sensible defaults, automatic configuration, and embedded servers.

For example, you can create a REST API using Spring Boot without manually installing and configuring an external Tomcat server.

### What can you build with Spring Boot?

Spring Boot can be used to develop:

- RESTful APIs.
- E-commerce backends.
- Banking applications.
- Authentication systems.
- Enterprise applications.
- Microservices.
- Web applications.
- Cloud-based applications.

**Example:** If you are building an e-commerce platform, Spring Boot can handle user authentication, product management, orders, payments, and communication with a PostgreSQL database.

---

# 2. What Is Spring Framework?

Before understanding Spring Boot, it is important to understand the Spring Framework.

The Spring Framework is a comprehensive Java framework that provides infrastructure for developing enterprise applications.

It helps developers manage application objects, dependencies, transactions, web requests, and other application responsibilities.

Some important Spring Framework modules include:

| Module | Responsibility |
|---|---|
| Spring Core | Dependency Injection and IoC container |
| Spring MVC | Building web applications and REST APIs |
| Spring Data | Simplifying database operations |
| Spring Security | Authentication and authorization |
| Spring AOP | Aspect-oriented programming |
| Spring Transaction | Managing database transactions |

Spring Boot builds on these capabilities and makes them easier to configure and use.

---

# 3. What Is Spring Boot?

Spring Boot is an opinionated extension of the Spring ecosystem.

The term *opinionated* means it provides recommended configurations and defaults so developers do not have to configure everything manually.

Its major features include:

### 3.1 Auto-configuration

Spring Boot automatically configures application components based on the dependencies available in your project.

For example, when you add the Spring Web dependency, Spring Boot configures the necessary web infrastructure.

### 3.2 Embedded servers

Spring Boot applications can run with embedded servers such as:

- Tomcat.
- Jetty.
- Undertow.

This means you can run your application directly using:

```bash
mvn spring-boot:run
```

You do not need to deploy your application manually to an externally installed Tomcat server.

### 3.3 Starter dependencies

Spring Boot provides starter dependencies that group commonly required libraries.

For example:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

This starter provides the dependencies required for traditional Spring MVC web applications and REST APIs.

### 3.4 Production-ready features

Spring Boot provides production-oriented capabilities through Spring Boot Actuator.

Examples include:

- Application health checks.
- Metrics.
- Monitoring.
- Application information.
- Environment inspection.

---

# 4. Why Use Spring Boot?

Spring Boot solves several common challenges in Java application development.

| Challenge | How Spring Boot helps |
|---|---|
| Complex configuration | Automatic configuration |
| Manual server installation | Embedded web server |
| Dependency management | Starter dependencies |
| Application deployment | Executable JAR files |
| Database integration | Spring Data integrations |
| Security implementation | Spring Security integration |
| Monitoring | Spring Boot Actuator |

### Example without Spring Boot

A developer may need to manually configure:

- A web server.
- Servlet infrastructure.
- Spring MVC.
- Dependency configuration.
- Application deployment.

### Example with Spring Boot

You can start a web application with a simple main method:

```java
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            MyApplication.class,
            args
        );
    }
}
```

Spring Boot handles much of the underlying configuration.

---

# 5. Spring Framework vs Spring Boot

These technologies are related, but they are not the same.

| Spring Framework | Spring Boot |
|---|---|
| Provides core application infrastructure | Simplifies building Spring applications |
| Requires more explicit configuration | Provides auto-configuration |
| Does not itself require an embedded server | Supports embedded servers |
| Provides dependency injection | Uses Spring's dependency injection |
| Provides Spring MVC | Simplifies Spring MVC configuration |
| Provides Spring Security | Simplifies Spring Security integration |

**Important:** Spring Boot does not replace the Spring Framework. It builds on top of it.

---

# 6. Understanding How Spring Boot Works

To understand Spring Boot, you need to understand how the application starts.

When you execute a Spring Boot application, several things happen.

1. The Java Virtual Machine starts the application.
2. The `main()` method executes.
3. `SpringApplication.run()` starts the Spring application.
4. Spring creates an ApplicationContext.
5. Spring scans for components and configuration classes.
6. Dependencies are created and injected.
7. Auto-configuration configures application infrastructure.
8. If it is a web application, the embedded web server starts.
9. The application becomes ready to receive HTTP requests.

### Architecture diagram

```text
             DEVELOPER
                 |
                 v
          Java Application
                 |
                 v
          SpringApplication
                 |
                 v
          ApplicationContext
                 |
        +--------+---------+
        |        |         |
        v        v         v
    Component  Auto-    Dependency
     Scanning  Config   Injection
        |        |         |
        +--------+---------+
                 |
                 v
          Embedded Tomcat
                 |
                 v
           HTTP Requests
                 |
                 v
          Spring MVC Layer
                 |
                 v
             Controller
                 |
                 v
              Service
                 |
                 v
             Repository
                 |
                 v
              Database
```

This is a simplified architecture. The actual application may contain additional components such as security filters, exception handlers, and messaging infrastructure.

---

# 7. Core Spring Boot Concepts

There are several concepts every Spring Boot developer should understand.

## 7.1 Inversion of Control (IoC)

Inversion of Control means that the responsibility for creating and managing application objects is transferred from the developer's code to a framework or container.

Normally, you might create an object manually:

```java
UserService userService = new UserService();
```

With Spring, the IoC container manages the object.

```java
@Service
public class UserService {

}
```

Spring detects the `@Service` annotation and registers the class as a Spring-managed bean.

## 7.2 Dependency Injection (DI)

Dependency Injection is a technique where an object receives the dependencies it needs instead of creating them itself.

Example:

```java
@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

Spring automatically provides the `UserRepository` dependency when creating `UserService`, provided that the repository is registered as a Spring bean.

## 7.3 Spring Beans

A Spring Bean is an object managed by the Spring IoC container.

Examples:

- Controllers.
- Services.
- Repositories.
- Configuration classes.

Common annotations used to register beans include:

```java
@Component
@Service
@Repository
@Controller
@RestController
```

## 7.4 ApplicationContext

`ApplicationContext` is the Spring IoC container.

It is responsible for:

- Creating beans.
- Managing dependencies.
- Managing bean lifecycle.
- Providing access to application components.
- Processing configuration.

## 7.5 Auto-configuration

Spring Boot examines the dependencies and configuration available in the application and configures appropriate components automatically.

For example, adding Spring Data JPA and a database driver allows Spring Boot to configure much of the database infrastructure when the required connection properties are supplied.

---

# 8. Prerequisites and Development Environment

Before creating a Spring Boot application, ensure you have the following tools.

| Tool | Purpose |
|---|---|
| Java JDK 21 | Compiling and running Java applications |
| Visual Studio Code or IntelliJ IDEA | Writing Java code |
| Maven | Managing dependencies and building projects |
| Docker Desktop | Running databases and other services |
| PostgreSQL | Relational database |
| Postman | Testing REST APIs |
| Git | Version control |

### Verify Java installation

Open your terminal and execute:

```bash
java -version
```

Expected output should indicate Java 21.

Check the Java compiler:

```bash
javac -version
```

### Verify Maven installation

```bash
mvn -version
```

If you use a project generated with Maven Wrapper, you can use the wrapper without installing Maven globally.

On Windows:

```powershell
.\mvnw.cmd -version
```

---

# 9. Creating Your First Spring Boot Application

The easiest way to generate a Spring Boot project is through Spring Initializr.

Official website:

https://start.spring.io/

### Step 1: Configure the project

Select the following configuration:

| Setting | Value |
|---|---|
| Project | Maven |
| Language | Java |
| Spring Boot | Compatible stable 3.x release |
| Group | `com.example` |
| Artifact | `demo` |
| Name | `demo` |
| Package name | `com.example.demo` |
| Packaging | Jar |
| Java | 21 |

### Step 2: Add dependencies

For your first application, select:

1. Spring Web.
2. Spring Boot DevTools (optional).
3. Spring Boot Actuator (optional).

You can add database and security dependencies later.

### Step 3: Generate the project

Click **Generate**.

A ZIP file will be downloaded.

Extract it and open the project in Visual Studio Code or IntelliJ IDEA.

### Step 4: Understand the Maven dependencies

Open `pom.xml`.

A simplified example:

```xml
<dependencies>

    <!-- Build REST APIs and web applications -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Development tools -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
        <optional>true</optional>
    </dependency>

</dependencies>
```

The `pom.xml` file is Maven's project configuration file.

It defines:

- Project information.
- Dependencies.
- Build plugins.
- Java version.
- Application packaging.

---

# 10. Understanding the Project Structure

A typical Spring Boot project looks like this:

```text
demo/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── demo/
│   │   │               │
│   │   │               ├── DemoApplication.java
│   │   │               │
│   │   │               ├── controller/
│   │   │               │   └── HelloController.java
│   │   │               │
│   │   │               ├── service/
│   │   │               │
│   │   │               ├── repository/
│   │   │               │
│   │   │               ├── entity/
│   │   │               │
│   │   │               └── config/
│   │   │
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── static/
│   │       └── templates/
│   │
│   └── test/
│       └── java/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
└── .gitignore
```

### Understanding the folders

| Folder/File | Responsibility |
|---|---|
| `src/main/java` | Main Java source code |
| `src/main/resources` | Application resources and configuration |
| `controller` | Handles incoming HTTP requests |
| `service` | Contains business logic |
| `repository` | Handles database operations |
| `entity` | Represents database entities |
| `config` | Application configuration |
| `static` | Static web resources |
| `templates` | Server-side HTML templates |
| `src/test/java` | Application tests |
| `application.properties` | Application configuration |
| `pom.xml` | Maven dependencies and build configuration |

**Important:** These folders are a recommended organizational structure, not mandatory Spring Boot requirements.

Also, place your main application class in a root package above the other application packages. This allows component scanning to discover them naturally.

---

# 11. Understanding the Main Application Class

Every standard Spring Boot application has an entry point.

Example:

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            DemoApplication.class,
            args
        );

    }
}
```

Let's understand what happens here.

### @SpringBootApplication

This is a combination of three important annotations:

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

Each has a different responsibility.

| Annotation | Responsibility |
|---|---|
| `@SpringBootConfiguration` | Marks the class as a source of Spring configuration |
| `@EnableAutoConfiguration` | Enables Spring Boot's automatic configuration |
| `@ComponentScan` | Searches for Spring-managed components |

### SpringApplication.run()

This method starts the Spring Boot application.

```java
SpringApplication.run(
    DemoApplication.class,
    args
);
```

It bootstraps the Spring environment, creates the ApplicationContext, and starts the embedded server when the application is configured as a web application.

---

# 12. Creating Your First REST Controller

Now let's create an endpoint that returns a message.

Create:

`controller/HelloController.java`

```java
package com.example.demo.controller;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/hello")
    public String hello() {

        return "Hello, Spring Boot!";

    }
}
```

### Understanding the annotations

**@RestController**

Tells Spring that this class handles REST requests and that returned values are written to the HTTP response body by default.

It combines:

```java
@Controller
@ResponseBody
```

**@GetMapping**

Maps HTTP GET requests to a particular method.

For example:

```java
@GetMapping("/hello")
```

Means that this method handles requests to:

```http
GET /hello
```

### Expected response

When you visit:

```text
http://localhost:8080/hello
```

You should receive:

```text
Hello, Spring Boot!
```

Congratulations! You have created your first Spring Boot REST endpoint.

---

# 13. Understanding Dependency Injection

Dependency Injection is one of the most important concepts in Spring Boot.

Let's use a practical example.

Suppose we have:

- A Controller.
- A Service.
- A Repository.

The Controller receives HTTP requests.

The Service handles business logic.

The Repository handles data access.

### Step 1: Create a Service

```java
package com.example.demo.service;

import org.springframework.stereotype.Service;

@Service
public class GreetingService {

    public String getGreeting() {
        return "Welcome to Spring Boot!";
    }
}
```

### Step 2: Inject the Service into the Controller

```java
package com.example.demo.controller;

import com.example.demo.service.GreetingService;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class GreetingController {

    private final GreetingService greetingService;

    public GreetingController(
            GreetingService greetingService
    ) {
        this.greetingService = greetingService;
    }

    @GetMapping("/greeting")
    public String greeting() {

        return greetingService.getGreeting();
    }
}
```

Notice that we did not write:

```java
GreetingService greetingService =
    new GreetingService();
```

Instead, Spring creates the service bean and injects it into the Controller.

This is called constructor-based dependency injection.

It is generally the recommended approach because it makes dependencies explicit and supports immutable fields.

### Understanding the architecture

```text
        HTTP REQUEST
              |
              v
          Controller
              |
              v
          Service
              |
              v
          Repository
              |
              v
           Database
```

This separation makes applications easier to test, maintain, and extend.

---

# 14. Understanding Application Configuration

Spring Boot uses configuration files to manage application settings.

The default configuration file is:

```text
src/main/resources/application.properties
```

Example:

```properties
# Application name
spring.application.name=demo

# Server configuration
server.port=8080

# Logging configuration
logging.level.root=INFO

# Application-specific configuration
app.message=Welcome to my application
```

### Changing the server port

By default, Spring Boot web applications commonly run on port `8080`.

To change it:

```properties
server.port=9090
```

The application will now be available at:

```text
http://localhost:9090
```

### Using application.yml

Spring Boot also supports YAML configuration.

Example:

```yaml
spring:
  application:
    name: demo

server:
  port: 8080

logging:
  level:
    root: INFO
```

Both `.properties` and `.yml` files are supported.

Choose one as your primary configuration format to keep the project organized.

---

# 15. Running and Testing Your Application

Once you have created your Controller and configured the project, you can run it.

### Option 1: Using Maven

```bash
mvn spring-boot:run
```

### Option 2: Using Maven Wrapper on Windows

```powershell
.\mvnw.cmd spring-boot:run
```

### Option 3: Building an executable JAR

```powershell
.\mvnw.cmd clean package
```

Then run:

```powershell
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

The exact JAR filename depends on your project configuration.

### Testing with a browser

Open:

```text
http://localhost:8080/hello
```

### Testing with Postman

Create a GET request:

```http
GET http://localhost:8080/hello
```

Expected response:

```text
Hello, Spring Boot!
```

### Testing with curl

```bash
curl http://localhost:8080/hello
```

---

# 16. Understanding the Spring Boot Request Lifecycle

Now that you understand how to create a REST endpoint, let's understand what happens when a request reaches your application.

Suppose a client sends:

```http
GET /greeting
```

The request follows this simplified lifecycle:

```text
             CLIENT
                |
                v
          HTTP REQUEST
                |
                v
         EMBEDDED TOMCAT
                |
                v
         SERVLET FILTERS
                |
                v
        DISPATCHER SERVLET
                |
                v
          HANDLER MAPPING
                |
                v
           CONTROLLER
                |
                v
             SERVICE
                |
                v
           REPOSITORY
                |
                v
            DATABASE
                |
                v
         RESPONSE RETURNED
                |
                v
             CLIENT
```

### Step-by-step explanation

1. The client sends an HTTP request.
2. Tomcat receives the request.
3. Servlet Filters process the request.
4. If Spring Security is configured, its security filters perform authentication and authorization checks.
5. The request reaches `DispatcherServlet`.
6. Spring MVC identifies the matching Controller method.
7. The Controller calls the Service.
8. The Service performs business logic.
9. The Repository interacts with the database if necessary.
10. The result travels back through the application layers.
11. Spring MVC converts the result into an HTTP response.
12. The client receives the response.

**Important:** The Repository and Database stages are optional. A Controller can return a response without accessing a database.

---

# 17. Common Spring Boot Annotations

The following annotations are among the most frequently used in Spring Boot applications.

| Annotation | Purpose |
|---|---|
| `@SpringBootApplication` | Main Spring Boot application configuration |
| `@RestController` | Creates REST controllers |
| `@Controller` | Creates MVC controllers |
| `@Service` | Marks a service component |
| `@Repository` | Marks a data-access component |
| `@Component` | Registers a general Spring bean |
| `@Autowired` | Injects dependencies |
| `@Bean` | Registers an object as a Spring bean |
| `@Configuration` | Declares configuration classes |
| `@GetMapping` | Handles HTTP GET requests |
| `@PostMapping` | Handles HTTP POST requests |
| `@PutMapping` | Handles HTTP PUT requests |
| `@PatchMapping` | Handles HTTP PATCH requests |
| `@DeleteMapping` | Handles HTTP DELETE requests |
| `@RequestMapping` | Maps HTTP requests to controllers or methods |
| `@PathVariable` | Extracts values from URL paths |
| `@RequestParam` | Extracts query parameters |
| `@RequestBody` | Reads an HTTP request body |
| `@ResponseBody` | Writes a method return value to the response body |
| `@Value` | Injects configuration values |

### Example of request handling

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public String getUser(
            @PathVariable Long id
    ) {
        return "User ID: " + id;
    }

    @GetMapping
    public String searchUser(
            @RequestParam String email
    ) {
        return "Searching for: " + email;
    }
}
```

Examples:

```http
GET /api/users/10
GET /api/users?email=user@example.com
```

---

# 18. Common Beginner Mistakes

When learning Spring Boot, developers commonly encounter the following issues.

| Mistake | Explanation / Solution |
|---|---|
| Incorrect Java version | Use a Java version supported by your Spring Boot release. |
| Wrong package structure | Place application components under the main application package or configure scanning explicitly. |
| Missing dependencies | Check `pom.xml` and reload Maven. |
| Port already in use | Change `server.port` or stop the conflicting application. |
| Missing database configuration | Configure the database URL, username, password, and driver. |
| Creating objects manually | Prefer Spring-managed beans and dependency injection. |
| Putting all logic in Controllers | Separate responsibilities into Controller, Service, and Repository layers. |
| Ignoring exceptions | Implement appropriate exception handling. |
| Exposing passwords | Never return password hashes in API responses. |
| Committing secrets | Use environment variables or secret management rather than committing credentials. |

---

# 19. Suggested Learning Roadmap

After understanding the introduction and creating your first application, follow this learning sequence.

| Stage | Topic | What to learn |
|---|---|---|
| 1 | Spring Core | IoC, DI, Beans, ApplicationContext |
| 2 | Spring MVC | Controllers, HTTP methods, request handling |
| 3 | REST APIs | HTTP status codes, DTOs, validation |
| 4 | Spring Data JPA | Entities, repositories, Hibernate |
| 5 | PostgreSQL | Database integration and relationships |
| 6 | Spring Security | Authentication, authorization, filters |
| 7 | JWT | Token-based authentication |
| 8 | Exception Handling | Global exception handling and error responses |
| 9 | Testing | JUnit, Mockito, integration testing |
| 10 | Docker | Containerizing Spring Boot applications |
| 11 | Deployment | Deploying applications to cloud environments |
| 12 | Microservices | Service communication and distributed systems |

### Recommended practical projects

Build these projects as you progress:

**Project 1: Student Management API**

Features:
- Create students.
- Retrieve students.
- Update student information.
- Delete students.

Concepts: Spring MVC, REST APIs, and CRUD operations.

**Project 2: Authentication System**

Features:
- User registration.
- Password hashing.
- User login.
- JWT generation.
- JWT validation.
- Role-based authorization.

Concepts: Spring Security, BCrypt, JWT, and PostgreSQL.

**Project 3: E-commerce Backend**

Features:
- Product management.
- User management.
- Shopping cart.
- Order management.
- Payment integration.

Concepts: Spring Data JPA, database relationships, transactions, and security.

**Project 4: Microservices Application**

Features:
- Separate user service.
- Product service.
- Order service.
- API Gateway.
- Inter-service communication.

Concepts: Spring Boot microservices and distributed architecture.

---

# 20. Official Learning Resources

Use these resources to continue learning.

| Resource | Link |
|---|---|
| Spring Boot Documentation | https://docs.spring.io/spring-boot/reference/ |
| Spring Framework Documentation | https://docs.spring.io/spring-framework/reference/ |
| Spring Initializr | https://start.spring.io/ |
| Spring Guides | https://spring.io/guides |
| Spring Boot Tutorials | https://spring.io/projects/spring-boot |
| Maven Documentation | https://maven.apache.org/guides/ |
| Java Documentation | https://docs.oracle.com/en/java/ |

---

# Conclusion

Spring Boot simplifies Java backend development by providing automatic configuration, dependency management, embedded servers, and integration with the wider Spring ecosystem.

To become proficient in Spring Boot, focus on understanding the underlying concepts rather than simply memorizing annotations.

The most important concepts to master first are:

1. Inversion of Control.
2. Dependency Injection.
3. Spring Beans.
4. ApplicationContext.
5. Auto-configuration.
6. Spring MVC.
7. REST API development.
8. Database integration.

**Remember:** Spring Boot makes application development easier, but understanding how Spring works internally is what makes you a better backend engineer.