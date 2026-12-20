# Healthcare Microservices System

A production-ready **Healthcare Microservices System** built with **Spring Boot 3**, **Apache Kafka**, **MongoDB**, **React**, and **Docker**. This project is designed for self-learning and interview preparation, demonstrating real-world microservices patterns used at top tech companies.

> **Course**: HungryCoders - Java & Spring Boot Masterclass  
> **License**: Available only for paid HungryCoders course users

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [Microservices Breakdown](#microservices-breakdown)
- [Key Design Patterns](#key-design-patterns)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENTS                                         │
│                    (React UI / Mobile App / Postman)                        │
└─────────────────────────────────┬───────────────────────────────────────────┘
                                  │
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         API GATEWAY (Port 8080)                              │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────────────────────┐  │
│  │ JWT Filter  │  │ Circuit Breaker │  │ Request Routing & Load Balance │  │
│  └─────────────┘  └─────────────────┘  └─────────────────────────────────┘  │
└────────┬──────────────────┬──────────────────┬──────────────────┬───────────┘
         │                  │                  │                  │
         ▼                  ▼                  ▼                  ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────────┐
│    Auth     │    │   Doctor    │    │   Patient   │    │   Appointment   │
│   Service   │    │   Service   │    │   Service   │    │     Service     │
│  (Port 8080)│    │  (Port 8080)│    │  (Port 8080)│    │   (Port 8080)   │
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘    └────────┬────────┘
       │                  │                  │                    │
       │                  │                  │                    │ Kafka Producer
       │                  ▼                  ▼                    ▼
       │           ┌─────────────────────────────────────────────────────┐
       │           │                    MongoDB                          │
       │           │              (Port 27017)                           │
       │           └─────────────────────────────────────────────────────┘
       │
       │                                    ┌─────────────────────────────┐
       │                                    │      Apache Kafka           │
       │                                    │      (Port 9092)            │
       │                                    │   Topic: appointments       │
       │                                    └──────────────┬──────────────┘
       │                                                   │ Kafka Consumer
       │                                                   ▼
       │                                    ┌─────────────────────────────┐
       │                                    │   Notification Service      │
       │                                    │      (Email via SMTP)       │
       │                                    └─────────────────────────────┘
       │
       └──────────────────────────────────────────────────────────────────────┐
                                                                              │
┌─────────────────────────────────────────────────────────────────────────────┘
│                         Spring Boot Admin (Port 9093)
│                    (Centralized Monitoring Dashboard)
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

| Category | Technology | Version | Purpose |
|----------|------------|---------|---------|
| **Backend Framework** | Spring Boot | 3.x | Microservices foundation |
| **API Gateway** | Spring Cloud Gateway | 4.x | Request routing, filtering |
| **Database** | MongoDB | Latest | NoSQL document storage |
| **Message Broker** | Apache Kafka | 3.9.0 | Event-driven communication |
| **Security** | Spring Security + JWT | - | Authentication & Authorization |
| **Resilience** | Resilience4j | - | Circuit breaker pattern |
| **Monitoring** | Spring Boot Admin | 3.x | Service health monitoring |
| **Frontend** | React + Vite | 18.x | User interface |
| **Containerization** | Docker + Docker Compose | - | Container orchestration |

---

## Microservices Breakdown

### 1. Gateway Service
The single entry point for all client requests.

**Responsibilities:**
- Route requests to appropriate microservices
- JWT token validation for secured endpoints
- Circuit breaker implementation for fault tolerance
- CORS handling for cross-origin requests
- Request/Response logging

**Key Classes:**
- `GatewayConfig.java` - Route definitions
- `AuthenticationFilter.java` - JWT validation filter
- `CircuitBreakerConfiguration.java` - Resilience4j config
- `JwtUtil.java` - Token parsing utilities

---

### 2. Auth Service
Handles user authentication and authorization.

**Responsibilities:**
- User registration with role assignment
- User authentication with JWT generation
- Password encryption using BCrypt
- Role-based access control (ADMIN, DOCTOR, PATIENT)

**Key Classes:**
- `AuthController.java` - REST endpoints
- `AuthService.java` - Business logic
- `JwtUtils.java` - Token generation
- `WebSecurityConfig.java` - Security configuration

**Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/signup` | Register new user |
| POST | `/api/auth/signin` | Authenticate user |

---

### 3. Doctor Service
Manages doctor-related operations.

**Responsibilities:**
- CRUD operations for doctor profiles
- Doctor search by ID or email
- Status management (ACTIVE, INACTIVE, ON_LEAVE)

**Key Classes:**
- `DoctorController.java` - REST endpoints
- `DoctorService.java` - Business logic
- `DoctorRepository.java` - MongoDB repository

**Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/doctor/all` | Get all doctors |
| GET | `/api/v1/doctor/{id}` | Get doctor by ID |
| GET | `/api/v1/doctor/email/{email}` | Get doctor by email |
| POST | `/api/v1/doctor` | Create new doctor |
| PUT | `/api/v1/doctor/{id}` | Update doctor |
| DELETE | `/api/v1/doctor/{id}` | Delete doctor |

---

### 4. Patient Service
Manages patient-related operations.

**Responsibilities:**
- CRUD operations for patient profiles
- Patient search by ID or email

**Key Classes:**
- `PatientController.java` - REST endpoints
- `PatientService.java` - Business logic
- `PatientRepository.java` - MongoDB repository

**Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/patient/all` | Get all patients |
| GET | `/api/v1/patient/{id}` | Get patient by ID |
| GET | `/api/v1/patient/email/{email}` | Get patient by email |
| POST | `/api/v1/patient/` | Create new patient |
| PATCH | `/api/v1/patient/{id}` | Update patient |

---

### 5. Appointment Service
Core service for managing appointments with Kafka integration.

**Responsibilities:**
- Book new appointments
- Update appointment status
- Fetch appointments by doctor/patient
- Publish appointment events to Kafka

**Key Classes:**
- `AppointmentController.java` - REST endpoints
- `AppointmentService.java` - Business logic with Kafka producer
- `KafkaProducerConfig.java` - Kafka producer configuration

**Endpoints:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/appointments/all` | Get all appointments |
| GET | `/api/v1/appointments/doctor/{doctorId}` | Get by doctor |
| GET | `/api/v1/appointments/patient/{patientId}` | Get by patient |
| POST | `/api/v1/appointments/create` | Book appointment |
| PUT | `/api/v1/appointments` | Update appointment |

**Appointment Status Flow:**
```
PENDING → CONFIRMED → COMPLETED
    ↓         ↓
 CANCELLED  CANCELLED
```

---

### 6. Notification Service
Event-driven service that consumes Kafka messages and sends email notifications.

**Responsibilities:**
- Consume appointment events from Kafka
- Send email notifications to doctors and patients
- Handle different appointment status notifications

**Key Classes:**
- `KafkaConsumerListener.java` - Kafka consumer with `@KafkaListener`
- `KafkaConsumerConfig.java` - Consumer configuration
- `EmailService.java` - SMTP email sender

---

### 7. Admin Service
Centralized monitoring dashboard using Spring Boot Admin.

**Responsibilities:**
- Monitor health of all microservices
- View application metrics
- Check service uptime and status

**Access:** http://localhost:9093

---

### 8. UI Service
React-based frontend application.

**Features:**
- User login/registration
- Doctor and patient management
- Appointment booking interface
- Protected routes based on authentication

---

## Key Design Patterns

### 1. API Gateway Pattern
Single entry point for all microservices, handling cross-cutting concerns.

```java
@Bean
public RouteLocator routes(RouteLocatorBuilder builder) {
    return builder.routes()
        .route("doctor-service", r -> r.path("/api/v1/doctor/**")
            .filters(f -> f
                .circuitBreaker(c -> c.setName("doctorCircuitBreaker")
                    .setFallbackUri("forward:/fallback/doctor")))
            .uri("http://doctor-service:8080"))
        .build();
}
```

### 2. Circuit Breaker Pattern
Prevents cascading failures when a service is unavailable.

```java
CircuitBreakerConfig circuitBreakerConfig = CircuitBreakerConfig.custom()
    .failureRateThreshold(50)           // Trip after 50% failures
    .waitDurationInOpenState(Duration.ofMillis(1000))
    .slidingWindowSize(2)
    .build();
```

### 3. Event-Driven Architecture
Asynchronous communication between services using Kafka.

```java
// Producer (Appointment Service)
CompletableFuture<SendResult<String, String>> future = 
    kafkaTemplate.send(topicName, appointmentJson);

// Consumer (Notification Service)
@KafkaListener(topics = "#{'${spring.kafka.topic.name}'}")
public void listen(String message) {
    Appointment appointment = objectMapper.readValue(message, Appointment.class);
    emailService.triggerEmailNotification(appointment);
}
```

### 4. Database per Service
Each microservice has its own logical database/collection in MongoDB.

### 5. JWT-based Authentication
Stateless authentication using JSON Web Tokens.

```java
public boolean isInvalid(String token) {
    return getAllClaimsFromToken(token).getExpiration().before(new Date());
}
```

