# Spring Boot 3 Actuator & Custom Endpoints

A hands-on Spring Boot demonstration project showcasing **Spring Boot Actuator** configuration, production-ready endpoint exposure, and custom management endpoint creation using `@Endpoint` and `@ReadOperation`.

---

## 🛠️ Tech Stack & Dependencies

- **Java**: 21
- **Framework**: Spring Boot 3.3.0
- **Build Tool**: Maven
- **Dependencies**:
  - `spring-boot-starter-web`
  - `spring-boot-starter-actuator`

---

## 📁 Project Structure

```
Actuators/
├── pom.xml
├── README.md
└── src/
    ├── main/
    │   ├── java/
    │   │   └── org/example/
    │   │       ├── Main.java               # Spring Boot Entry Point
    │   │       └── CustomEndpoint.java     # Custom Actuator Endpoint definition
    │   └── resources/
    │       └── application.properties      # Actuator Web Exposure Settings
    └── test/
        └── java/
```

---

## 🚀 Key Features & Implementation

1. **Custom Actuator Endpoint (`CustomEndpoint.java`)**
   - Implemented using Spring Boot Actuator's `@Endpoint(id = "custom")` annotation.
   - Read operations handled via `@ReadOperation` to return custom runtime diagnostics.

2. **Web Exposure Configuration (`application.properties`)**
   - Configured `management.endpoints.web.exposure.include=*` to expose management and monitoring endpoints over HTTP.

---

## ⚙️ How to Build & Run

### Prerequisites
- JDK 21 installed and configured
- Apache Maven installed (or run through your IDE like IntelliJ / Eclipse / VS Code)

### Build and Run with Maven
```bash
# Clone the repository
git clone <your-repository-url>
cd Actuators

# Compile and run
mvn clean spring-boot:run
```

---

## 🔍 Testing Actuator Endpoints

Once the application is running (default port `8080`), you can test the following endpoints in your browser or with `curl`:

| Endpoint | Method | Description | URL |
| :--- | :--- | :--- | :--- |
| **Custom Endpoint** | `GET` | Returns custom endpoint response | `http://localhost:8080/actuator/custom` |
| **Health Check** | `GET` | Application health status | `http://localhost:8080/actuator/health` |
| **Actuator Discovery** | `GET` | List all available endpoints | `http://localhost:8080/actuator` |
| **App Info** | `GET` | Application metadata | `http://localhost:8080/actuator/info` |
| **Metrics** | `GET` | System metrics (JVM, memory, threads) | `http://localhost:8080/actuator/metrics` |

---

## 👤 Author
Developed as part of Java & Spring Boot Training.
