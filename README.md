# Task Manager REST API

A RESTful API for managing tasks built with **Spring Boot** and **MySQL**.
Each task uses a **UUID as the primary key**, and an asynchronous scheduler automatically updates task status from **PENDING** to **IN_PROGRESS** after a fixed time.

---

## Features

### CRUD Operations

* Create, retrieve, update, and delete tasks.
* Task status transitions: **PENDING → IN_PROGRESS → COMPLETED**.

### UUID Support

* Tasks are identified using **UUIDs**, ensuring uniqueness and better scalability.

### Asynchronous Scheduler

* Automatically updates task status to **IN_PROGRESS** after **5 minutes** from the task creation timestamp.

### Input Validation & Error Handling

* Uses `@Valid` for request validation.
* Centralized exception handling using:

  * `@RestControllerAdvice`
  * `@ExceptionHandler`

### Layered Architecture

* Clear separation of concerns:

  * **Controller Layer**
  * **Service Layer**
  * **Repository Layer**
  * **Entity Layer**

### Logging

* Implemented logging for monitoring and debugging.
* Log levels used:

  * **INFO**
  * **DEBUG**
  * **ERROR**

### DTO Pattern

* Uses **DTO (Data Transfer Object)** pattern to separate internal entities from API responses.
* Allows refactoring internal models without breaking external clients.

### Object Mapping

Mapping frameworks used in Java applications include:

* **ModelMapper**
* **MapStruct**
* **Dozer**

### Interceptors

Spring Boot **request interceptors** allow processing of HTTP requests before reaching controllers.

Common use cases:

* Logging incoming requests
* Authentication and authorization
* Adding custom headers
* Request/response modification

### Lombok

Uses **Project Lombok** to reduce boilerplate code through annotations such as:

* `@Getter`
* `@Setter`
* `@Builder`
* `@NoArgsConstructor`
* `@AllArgsConstructor`

---

## Setup & Running the Project

### Prerequisites

Ensure the following tools are installed:

* **Java 17+**
* **Apache Maven**
* **MySQL**
* Any IDE:

  * IntelliJ IDEA
  * Eclipse
  * VS Code
  * Spring Tool Suite
* API testing tool:

  * Postman or HTTPie

---

## Tech Stack

### Spring Boot

Provides a production-ready framework for building Java backend applications.

### Spring Data JPA

Simplifies the data access layer and reduces boilerplate database code.

### Apache Maven

Used for project build and dependency management.

### MySQL

Chosen for its reliability, performance, and strong support for relational data management.

---

## REST API Endpoints

### Task Management APIs

| HTTP Method | Endpoint                  | Description              |
| ----------- | ------------------------- | ------------------------ |
| GET         | `/v1/tasks`               | Retrieve all tasks       |
| GET         | `/v1/tasks/{id}`          | Retrieve a task by UUID  |
| POST        | `/v1/tasks`               | Create a new task        |
| PUT         | `/v1/tasks/{id}`          | Update an existing task  |
| DELETE      | `/v1/tasks/{id}`          | Delete a task            |
| PATCH       | `/v1/tasks/{id}/complete` | Mark a task as completed |

---

## Example API Requests

### Create Task

```
POST /v1/tasks
Content-Type: application/json

{
  "title": "Learn Spring Boot",
  "description": "Build a REST API project"
}
```

### Get All Tasks

```
GET /v1/tasks
```

### Mark Task as Completed

```
PATCH /v1/tasks/{id}/complete
```

These examples demonstrate how the APIs can be tested using tools like **Postman**, **cURL**, or any HTTP client.

## Running the Project

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/springboot-task-api.git
cd springboot-task-api
```

Open the project in your IDE:

```bash
code .
```

---

## Database Configuration

### MySQL (Production)

Update `application.properties`:

```properties
server.port=8090

spring.datasource.url=jdbc:mysql://localhost:3306/task_management_db?createDatabaseIfNotExist=true
spring.datasource.username=your_db_username
spring.datasource.password=your_db_password

spring.jpa.hibernate.ddl-auto=update
```

---

### H2 In-Memory Database (Development)

Update `application-dev.properties`:

```properties
server.port=8080

spring.jpa.hibernate.ddl-auto=update

spring.h2.console.enabled=true
spring.h2.console.path=/h2-console

spring.datasource.url=jdbc:h2:file:./h2db/devdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
```

Access the H2 console:

```
http://localhost:8080/h2-console
```

---

## Build the Project

```bash
mvn clean install
```

---

## Package the Application

```bash
mvn clean package
```

---

## Run the Application

```bash
mvn spring-boot:run
```

API base URL:

```
http://localhost:8090/v1/tasks
```

---

## Run with Development Profile

```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```

---

## Run with Production Profile

```bash
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=prod"
```

---

## Run Unit Tests

```bash
mvn test
```

---

## Author

Built as a learning project to demonstrate core **Spring Boot backend development concepts** including REST APIs, layered architecture, validation, scheduling, and database integration.
