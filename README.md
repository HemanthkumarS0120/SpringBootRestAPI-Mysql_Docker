# Spring Boot REST API — MySQL + Docker


A Spring Boot REST API for User management backed by MySQL, fully containerized with Docker and Docker Compose. Both the Spring Boot application and the MySQL database run as separate containers on the same Docker network.


---


## Table of Contents


- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Architecture Overview](#architecture-overview)
- [API Endpoints](#api-endpoints)
- [Data Model](#data-model)
- [Docker Setup](#docker-setup)
- [Getting Started](#getting-started)
- [Running with Docker Compose](#running-with-docker-compose)
- [Running Locally (without Docker)](#running-locally-without-docker)


---


## Tech Stack


| Technology       | Version          |
|------------------|------------------|
| Java             | 21               |
| Spring Boot      | 4.0.5            |
| Spring Web       | -                |
| Spring Data JPA  | -                |
| MySQL            | -                |
| Lombok           | -                |
| Docker           | Any recent       |
| Docker Compose   | v3.8             |
| Maven            | Wrapper included |


---


## Project Structure


```
SpringBootRestAPI-Mysql_Docker/
├── src/
│   └── main/
│       └── java/
│           └── net/javaguides/springboot/
│               ├── controller/
│               │   └── UserController.java          # REST endpoints for User CRUD
│               ├── entity/
│               │   └── User.java                    # JPA entity mapped to 'users' table
│               ├── repository/
│               │   └── UserRepository.java          # Spring Data JPA repository
│               ├── service/
│               │   ├── UserService.java             # Service interface
│               │   └── impl/
│               │       └── UserServiceImpl.java     # Service implementation
│               └── SpringbootRestfulWebservicesApplication.java
├── Dockerfile                                       # Docker image definition
├── docker-compose.yml                               # Multi-container orchestration
└── pom.xml
```


---


## Architecture Overview


```
HTTP Client
    │
    ▼
UserController           (@RestController — handles CRUD requests)
    │
    ▼
UserService / UserServiceImpl    (business logic)
    │
    ▼
UserRepository           (Spring Data JPA)
    │
    ▼
MySQL Database           (employeedb — containerized)
```


### Docker Network


```
┌────────────────────────────── springboot-mysql-net ──────────────────────────────┐
│                                                                                   │
│   ┌──────────────────────────┐          ┌──────────────────────────────────┐     │
│   │  springboot-app          │          │  mysql-container                 │     │
│   │  (port 8080:8080)        │◄────────►│  (employeedb)                    │     │
│   │  Built from Dockerfile   │          │  mysql:latest image              │     │
│   └──────────────────────────┘          └──────────────────────────────────┘     │
│                                                                                   │
└───────────────────────────────────────────────────────────────────────────────────┘
```


---


## API Endpoints


Base path: `/api/users`


| Method | Endpoint          | Description            | Request Body      | Response  |
|--------|-------------------|------------------------|-------------------|-----------|
| POST   | `/api/users`      | Create a new user      | `User` JSON       | 201 Created |
| GET    | `/api/users/{id}` | Get user by ID         | -                 | 200 OK    |
| GET    | `/api/users`      | Get all users          | -                 | 200 OK    |
| PUT    | `/api/users/{id}` | Update an existing user| `User` JSON       | 200 OK    |
| DELETE | `/api/users/{id}` | Delete a user          | -                 | 200 OK    |


### Example Requests


**Create User:**
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Hemanth","lastName":"Kumar","email":"hemanth@example.com"}'
```


**Get All Users:**
```bash
curl http://localhost:8080/api/users
```


**Update User:**
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Hemanth","lastName":"S","email":"hemanth@example.com"}'
```


**Delete User:**
```bash
curl -X DELETE http://localhost:8080/api/users/1
```


---


## Data Model


### User Entity (`users` table)


| Field       | Type     | Constraint           |
|-------------|----------|----------------------|
| `id`        | `Long`   | Auto-generated PK    |
| `firstName` | `String` | Not null             |
| `lastName`  | `String` | Not null             |
| `email`     | `String` | Not null, unique     |


---


## Docker Setup


### Dockerfile


```dockerfile
FROM eclipse-temurin:21
LABEL maintainer="hemanthkumar882001@gmail.com"
WORKDIR /app
COPY target/springboot-restful-webservices-0.0.1-SNAPSHOT.jar /app/springboot-restful-webservices.jar
ENTRYPOINT ["java", "-jar", "springboot-restful-webservices.jar"]
```


### docker-compose.yml


```yaml
version: "3.8"
services:


  mysql:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: <root_password>
      MYSQL_DATABASE: employeedb
    networks:
      - springboot-mysql-net


  springboot-app:
    build: .
    ports:
      - "8080:8080"
    depends_on:
      - mysql
    restart: on-failure
    networks:
      - springboot-mysql-net


networks:
  springboot-mysql-net:
    driver: bridge
```


**Key points:**
- Both services share the `springboot-mysql-net` bridge network for direct container-to-container communication
- `depends_on: mysql` ensures MySQL starts before the app container
- `restart: on-failure` automatically retries if the app starts before MySQL is fully ready


---


## Getting Started


### Prerequisites


- Java 21+
- Maven (or use the included `mvnw` wrapper)
- Docker Desktop installed and running


### Clone the Repository


```bash
git clone https://github.com/HemanthkumarS0120/SpringBootRestAPI-Mysql_Docker.git
cd SpringBootRestAPI-Mysql_Docker
```


---


## Running with Docker Compose


**Step 1 — Build the JAR:**


```bash
# Linux/Mac
./mvnw clean package -DskipTests


# Windows
mvnw.cmd clean package -DskipTests
```


**Step 2 — Start both containers:**


```bash
docker-compose up --build
```


This will:
1. Pull the MySQL image and start the database
2. Build the Spring Boot Docker image from the `Dockerfile`
3. Start the app container connected to the MySQL container


**Step 3 — Access the API:**


```
http://localhost:8080/api/users
```


**Stop all containers:**
```bash
docker-compose down
```


---


## Running Locally (without Docker)


Update `src/main/resources/application.properties` with your local MySQL connection:


```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employeedb
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```


Then run:


```bash
# Linux/Mac
./mvnw spring-boot:run


# Windows
mvnw.cmd spring-boot:run
```


The application starts on **http://localhost:8080**.



