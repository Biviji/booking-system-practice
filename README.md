# Booking System API

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

A RESTful backend for hotel room reservations, built with Spring Boot. It covers JWT authentication, room and user management, and reservation booking with conflict detection, all on a layered, DTO-driven architecture backed by PostgreSQL.

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4 (Web, Data JPA, Validation, Security) |
| Database | PostgreSQL (previously H2) |
| ORM | Hibernate / JPA |
| Authentication | Spring Security + JWT (JJWT 0.11.5), BCrypt password hashing |
| Mapping | MapStruct 1.6 (plus one hand-written mapper for comparison) |
| Boilerplate | Lombok |
| Build | Maven (wrapper included) |
| Containerisation | Docker (multi-stage build) |

---

## Features

- **Authentication**: register and log in, then call the API with a stateless JWT. Passwords are hashed with BCrypt.
- **Users**: create users and look them up. Emails are normalised, and duplicate emails are rejected.
- **Rooms**: create rooms (`SINGLE`, `DOUBLE`, `FAMILY`), list them and filter by availability.
- **Reservations**:
  - Bookings for unavailable rooms are rejected.
  - Overlapping bookings for the same room are rejected with `409 Conflict`.
  - Reservations can be searched by user, by room or by date range.
- **Validation**: Bean Validation on every request DTO, plus a custom `@ValidDates` class-level constraint that requires check-out to be after check-in.
- **Error handling**: a global `@RestControllerAdvice` turns exceptions into consistent JSON error responses (`404`, `400`, `409`, `401`, `500`).

---

## Architecture

The project uses a classic layered architecture:

```
Controller  →  Service  →  Repository  →  Database
    ↑              ↑
   DTOs         Mappers (Entity ⇄ DTO)
```

```
src/main/java/com/example/booking_system_practice
├── annotation/    # Custom validation (@ValidDates + DateRangeValidator)
├── config/        # Spring Security configuration
├── controller/    # REST endpoints (Auth, Users, Rooms, Reservations)
├── dto/
│   ├── request/   # Incoming payloads with validation rules
│   └── response/  # Outgoing payloads (entities are never exposed directly)
├── entity/        # JPA entities: User, Room, Reservation
├── enums/         # RoomType, ReservationStatus
├── exception/     # Custom exceptions + GlobalExceptionHandler
├── mapper/        # MapStruct mappers (and a manual mapper for comparison)
├── repository/    # Spring Data JPA repositories
├── security/      # JwtService, JwtFilter, CustomUserDetailsService
└── service/       # Business logic
```

### Design decisions

- **DTOs keep the API separate from the database.** Entities are never returned directly, so the API contract can change without touching the schema. It also avoids JPA lazy-loading and serialization problems.
- **Constructor injection everywhere.** Dependencies are explicit and `final`, which makes classes easy to test.
- **Real entity relationships.** `User 1 ── * Reservation * ── 1 Room` is modelled with `@ManyToOne` / `@OneToMany`. Responses nest `UserResponse` and `RoomResponse` instead of returning bare IDs.
- **Transactions at the service layer.** Services default to `@Transactional(readOnly = true)` and only switch to read-write where they write.
- **Compile-time mapping.** MapStruct generates the entity–DTO conversion code, so no reflection is needed at runtime. `RoomMapperManual` shows the hand-written equivalent for reference.
- **Stateless security.** No server sessions. A `JwtFilter` validates the token on every request before `UsernamePasswordAuthenticationFilter` runs.

### Data model

```
┌────────────┐        ┌──────────────────┐        ┌────────────┐
│   users    │ 1    * │   reservations   │ *    1 │   rooms    │
├────────────┤────────├──────────────────┤────────├────────────┤
│ userId     │        │ reservationId    │        │ roomId     │
│ userName   │        │ userId (FK)      │        │ roomNumber │
│ userEmail  │        │ roomId (FK)      │        │ roomType   │
│ password   │        │ checkInDate      │        │ roomPrice  │
└────────────┘        │ checkOutDate     │        │ isAvailable│
                      │ reservationStatus│        └────────────┘
                      └──────────────────┘
```

---

## API Endpoints

All endpoints except `/auth/**` need an `Authorization: Bearer <token>` header.

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user → `201 Created` |
| POST | `/auth/login` | Log in and receive a JWT → `200 OK` |

### Users
| Method | Endpoint | Description |
|---|---|---|
| POST | `/users` | Create a user |
| GET | `/users` | List all users |
| GET | `/users/{id}` | Get a user by ID |

### Rooms
| Method | Endpoint | Description |
|---|---|---|
| POST | `/rooms` | Create a room |
| GET | `/rooms` | List all rooms |
| GET | `/rooms/{id}` | Get a room by ID |
| GET | `/rooms/availability?isAvailable=true` | Filter rooms by availability |

### Reservations
| Method | Endpoint | Description |
|---|---|---|
| POST | `/reservations` | Create a reservation |
| GET | `/reservations` | List all reservations |
| GET | `/reservations/{id}` | Get a reservation by ID |
| GET | `/reservations/user/{userId}` | Reservations of a user |
| GET | `/reservations/room/{roomId}` | Reservations of a room |
| GET | `/reservations/date-range?start=YYYY-MM-DD&end=YYYY-MM-DD` | Reservations with check-in in a date range |

### Example requests

**Register**
```http
POST /auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "secret123"
}
```

**Log in**
```http
POST /auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "secret123"
}
```
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "userId": 1,
  "email": "john@example.com"
}
```

**Create a room**
```http
POST /rooms
Authorization: Bearer <token>
Content-Type: application/json

{
  "roomNumber": "101",
  "roomType": "DOUBLE",
  "roomPrice": 120.0,
  "isAvailable": true
}
```

**Create a reservation**
```http
POST /reservations
Authorization: Bearer <token>
Content-Type: application/json

{
  "userId": 1,
  "roomId": 1,
  "checkInDate": "2027-01-10",
  "checkOutDate": "2027-01-14"
}
```

**Example error (overlapping booking)**
```json
{
  "timestamp": "2027-01-05T12:00:00",
  "status": 409,
  "error": "Conflict",
  "message": "Room is already booked for these dates!"
}
```

---

## Getting Started

### Prerequisites
- Java 17+
- PostgreSQL (or Docker to run it)

### 1. Start PostgreSQL

The app expects a database on `localhost:5433`. The quickest way to get one is Docker:

```bash
docker run -d --name booking-db \
  -e POSTGRES_DB=bookingdb \
  -e POSTGRES_USER=booking \
  -e POSTGRES_PASSWORD=booking_password \
  -p 5433:5432 postgres:16
```

### 2. Set the JWT secret

The secret is read from the `JWT_SECRET` environment variable. It must be a Base64-encoded key of at least 256 bits.

```bash
# Linux / macOS
export JWT_SECRET=<your-base64-secret>

# Windows (PowerShell)
$env:JWT_SECRET="<your-base64-secret>"
```

### 3. Run the app

```bash
./mvnw spring-boot:run
```

The API is available at `http://localhost:8080`.

### Run with Docker

```bash
docker build -t booking-system .
docker run -p 8080:8080 \
  -e JWT_SECRET=<your-base64-secret> \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5433/bookingdb \
  booking-system
```

---

## Technical Highlights

- Layered architecture with a clear split between controllers, services, repositories and DTOs
- Stateless JWT authentication with a custom security filter and BCrypt password hashing
- Relational data model with JPA/Hibernate on PostgreSQL
- Reservation conflict detection that prevents double bookings
- Custom Bean Validation constraint (`@ValidDates`) for date-range rules
- Centralised exception handling with consistent JSON error responses and correct HTTP status codes
- Compile-time entity–DTO mapping with MapStruct
- Multi-stage Docker build for a lightweight runtime image
- Commit history that follows [Conventional Commits](https://www.conventionalcommits.org/)

## Roadmap

- Unit and integration tests (JUnit, Mockito, Testcontainers)
- Swagger / OpenAPI documentation
- `docker-compose.yml` to start the app and the database together
- Role-based access (e.g. only admins can create rooms)
- Take the user from the JWT instead of passing `userId` in the reservation request
- Pagination for list endpoints
- Reservation cancellation and status transitions
- Database migrations with Flyway or Liquibase

---

## Author

**Biviji**: [GitHub](https://github.com/Biviji)
