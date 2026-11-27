# Spring Boot Unit Test

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-8-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-6.3-02303A.svg)](https://gradle.org/)

A minimal Spring Boot example project demonstrating how to test REST API controllers in Java using `MockMvc`, `@SpringBootTest`, `@AutoConfigureMockMvc`, JUnit, and Gradle.

## Key Features

- **Component-oriented REST API**: Separate controllers (`GetAll` and `GetOne`) under `/api/v1/articles` returning `Article` domain models with UUID identifiers.
- **MockMvc controller testing**: Verifies HTTP status codes and JSON payloads using `MockMvcRequestBuilders` and `MockMvcResultMatchers` (`status()` and `jsonPath()`).
- **Application context verification**: Includes a baseline `@SpringBootTest` check (`ApplicationTests`) confirming the Spring application context loads cleanly.
- **Gradle Wrapper support**: Self-contained Gradle 6.3 wrapper configured with `useJUnitPlatform()` for consistent test execution across environments.

## Tech Stack

- **Language**: Java 8 (`sourceCompatibility = 1.8`)
- **Framework**: Spring Boot `2.3.0.RELEASE` (`spring-boot-starter-web`)
- **Testing**: `spring-boot-starter-test`, JUnit (JUnit Platform / `SpringRunner`), Spring `MockMvc`, JsonPath
- **Build Tool**: Gradle 6.3 (with Gradle Wrapper)

## Project Structure

```text
spring-boot-unit-test/
├── build.gradle
├── settings.gradle
├── gradlew / gradlew.bat
└── src/
    ├── main/
    │   ├── java/com/example/demo/
    │   │   ├── Application.java
    │   │   └── components/article/
    │   │       ├── api/
    │   │       │   ├── GetAll.java        # GET /api/v1/articles
    │   │       │   └── GetOne.java        # GET /api/v1/articles/{id}
    │   │       └── domain/
    │   │           └── Article.java       # Article domain model (UUID id, title)
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/example/demo/
            ├── ApplicationTests.java      # Spring context load test
            └── components/article/
                ├── GetAllTest.java        # MockMvc test for GET /api/v1/articles
                └── GetOneTest.java        # MockMvc test for GET /api/v1/articles/{id}
```

## API Endpoints

| Method | Endpoint | Controller | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/articles` | `GetAll` | Returns a list of 5 sample `Article` objects (`Article 001`–`Article 005`). |
| `GET` | `/api/v1/articles/{id}` | `GetOne` | Returns a single `Article` with title `"article of id {id}"`. |

## Getting Started

### Prerequisites

- **JDK 8** (or a JDK version compatible with Gradle 6.3)

### Clone the Repository

```bash
git clone https://github.com/sinhsac/spring-boot-unit-test.git
cd spring-boot-unit-test
```

### Run the Tests

On Linux / macOS:

```bash
./gradlew test
```

On Windows:

```bat
gradlew.bat test
```

### Run the Application

On Linux / macOS:

```bash
./gradlew bootRun
```

On Windows:

```bat
gradlew.bat bootRun
```

Once running on the default Spring Boot port (`8080`), you can query the endpoints:

```bash
curl http://localhost:8080/api/v1/articles
curl http://localhost:8080/api/v1/articles/id001
```

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
