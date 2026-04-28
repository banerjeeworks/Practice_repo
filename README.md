# Library System Repository

A production-ready **Spring Boot 3.3.4** CRUD application demonstrating advanced backend development patterns including Command Query Separation (CQS), Data Access Objects (DAO), Data Transfer Objects (DTO), distributed caching, JWT-based security, asynchronous event processing, and comprehensive monitoring with the Elastic Stack and Prometheus.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Building and Running](#building-and-running)
- [API Documentation](#api-documentation)
- [Authentication & Authorization](#authentication--authorization)
- [Features](#features)
- [Monitoring and Observability](#monitoring-and-observability)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project serves as a comprehensive example of a modern Java backend using Spring Boot with industry best practices. It implements a library book management system with the following capabilities:

- **CRUD Operations**: Create, read, update, and delete books with role-based access control
- **JWT Authentication**: Secure API endpoints with token-based authentication
- **Distributed Caching**: Caffeine cache for optimized read performance
- **Concurrent Processing**: Batch operations with async/concurrent execution patterns
- **Server-Sent Events (SSE)**: Real-time event streaming for live book updates
- **Full Observability**: ELK Stack (Elasticsearch, Logstash, Kibana) for centralized logging
- **Metrics & Monitoring**: Prometheus metrics collection with Grafana dashboards
- **Async Event Processing**: Event-driven architecture for decoupled operations

## 🏗️ Architecture

The application follows a layered architecture pattern with clear separation of concerns:

```
┌─────────────────────────────────────────────┐
│           REST API Controllers              │
├─────────────────────────────────────────────┤
│        Service Layer (Commands/Queries)     │
│              (CQS Pattern)                  │
├─────────────────────────────────────────────┤
│    Data Access Object (DAO) Layer           │
│       JPA Repository Pattern                │
├─────────────────────────────────────────────┤
│         Database (H2/Persistent DB)         │
└─────────────────────────────────────────────┘

├─ Caching Layer (Caffeine)
├─ Security Layer (JWT, Spring Security)
├─ Event System (Async Listeners)
└─ Observability (Logging, Metrics, Tracing)
```

### Design Patterns Used

- **Command Query Separation (CQS)**: Separates read and write operations at the service layer
- **Data Transfer Objects (DTO)**: Decouples entity models from API responses
- **Data Access Objects (DAO)**: Abstracts database operations through repositories
- **Async Event Pattern**: Decouples book lifecycle events from business logic
- **Circuit Breaker & Resilience**: Built through Spring Security and cache invalidation
- **Correlation ID Propagation**: Enables traceability across distributed requests

## 🛠️ Technology Stack

### Core Framework
- **Spring Boot 3.3.4**: Modern, production-grade application framework
- **Java 17**: LTS version with latest language features
- **Maven 3.9+**: Dependency management and build automation

### Data & Persistence
- **Spring Data JPA**: Object-relational mapping with Hibernate
- **H2 Database**: In-memory/embedded relational database
- **Caffeine Cache**: High-performance in-memory caching library

### Security
- **Spring Security**: Authentication and authorization framework
- **JWT (JJWT 0.11.5)**: JSON Web Token implementation for stateless authentication
- **Jackson**: JSON serialization/deserialization

### API & Web
- **Spring Web MVC**: RESTful API development
- **Spring Validation**: Bean validation with JSR-380
- **Server-Sent Events (SSE)**: Real-time event streaming

### Observability & Monitoring
- **Spring Boot Actuator**: Application metrics and health endpoints
- **Micrometer Prometheus**: Metrics collection and export
- **Logstash Logback Encoder**: Structured JSON logging
- **Elasticsearch 7.17.10**: Centralized log storage and search
- **Logstash 7.17.10**: Log processing and pipeline
- **Kibana 7.17.10**: Log visualization and analysis
- **Prometheus 2.44.0**: Metrics collection and alerting
- **Grafana 9.5.2**: Metrics visualization and dashboards

### Testing
- **Spring Boot Test**: Integrated testing framework
- **JUnit 5**: Modern unit testing framework
- **Mockito**: Mocking framework for unit tests

## 📁 Project Structure

```
library-system-repo/
├── src/main/java/com/example/cqsapp/
│   ├── controller/          # REST API endpoints
│   ├── service/             # Business logic (CQS)
│   │   ├── command/         # Write operations
│   │   └── query/           # Read operations
│   ├── repository/          # DAO layer (JPA)
│   ├── entity/              # JPA entities
│   ├── dto/                 # Data transfer objects
│   ├── security/            # JWT and auth configuration
│   ├── event/               # Async event system
│   ├── cache/               # Caching configuration
│   └── CqsAppApplication.java  # Application entry point
├── src/main/resources/
│   ├── application.yml      # Spring Boot configuration
│   ├── application-dev.yml  # Development profile
│   └── application-prod.yml # Production profile
├── config/
│   ├── logstash.conf        # Logstash pipeline configuration
│   └── prometheus.yml       # Prometheus scrape configuration
├── docker-compose.yml       # ELK Stack & Prometheus/Grafana services
├── pom.xml                  # Maven POM with all dependencies
├── USAGE.md                 # Quick start and API usage guide
└── README.md               # This file

```

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

1. **Java 17 or Higher**
   ```bash
   java -version
   # Output should show version 17.x or higher
   ```

2. **Maven 3.9 or Higher**
   ```bash
   mvn --version
   # Output should show version 3.9.x or higher
   ```

3. **Docker & Docker Compose** (optional, for observability stack)
   ```bash
   docker --version
   docker-compose --version
   ```

4. **Git**
   ```bash
   git --version
   ```

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/banerjeeworks/library-system-repo.git
cd library-system-repo
```

### Verify Project Structure

```bash
# View the project structure
tree -L 2 -I 'target'

# Or on Windows:
dir /s
```

### Initial Setup

1. **Install dependencies** (Maven will download these automatically on first build):
   ```bash
   mvn dependency:resolve
   ```

2. **Set up database schema** (H2 will create on first run):
   - The application auto-generates the schema via Spring Data JPA
   - Default credentials: `user` / `password`

## 🔨 Building and Running

### Build the Application

```bash
# Clean build
mvn clean package

# Build without running tests
mvn clean package -DskipTests

# Build with specific profile
mvn clean package -P prod
```

### Run the Application

```bash
# Option 1: Using Maven Spring Boot plugin (recommended for development)
mvn spring-boot:run

# Option 2: Using Java directly (after packaging)
java -jar target/cqs-app-0.0.1-SNAPSHOT.jar

# Option 3: With environment-specific properties
mvn spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```

### Default Credentials

```
Username: user
Password: password
```

### Verify Application is Running

```bash
curl -s http://localhost:8080/actuator/health | jq .
# Expected output: { "status": "UP" }
```

## 📡 API Documentation

### Base URL
```
http://localhost:8080
```

### Authentication

All endpoints (except `/api/auth/login`) require JWT authentication.

#### Obtain JWT Token

**Endpoint**: `POST /api/auth/login`

**Request**:
```json
{
  "username": "user",
  "password": "password"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Usage in Subsequent Requests**:
```bash
curl -H "Authorization: Bearer <JWT_TOKEN>" http://localhost:8080/api/books
```

### Book Management Endpoints

#### Get All Books (Paginated)

**Endpoint**: `GET /api/books`

**Headers**:
```
Authorization: Bearer <JWT_TOKEN>
```

**Query Parameters**:
- `page` (optional): Page number (0-indexed), default: 0
- `size` (optional): Page size, default: 20

**Response** (HTTP 200):
```json
{
  "content": [
    {
      "id": 1,
      "title": "The Great Gatsby",
      "author": "F. Scott Fitzgerald",
      "isbn": "978-0743273565",
      "publishedYear": 1925,
      "pageCount": 180
    }
  ],
  "pageable": { "pageNumber": 0, "pageSize": 20 },
  "totalElements": 150
}
```

#### Get Book by ID

**Endpoint**: `GET /api/books/{id}`

**Example**: `GET /api/books/1`

**Response** (HTTP 200):
```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": "978-0743273565",
  "publishedYear": 1925,
  "pageCount": 180
}
```

#### Get Book by ISBN

**Endpoint**: `GET /api/books/isbn/{isbn}`

**Example**: `GET /api/books/isbn/978-0743273565`

**Response** (HTTP 200):
```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "isbn": "978-0743273565",
  "publishedYear": 1925,
  "pageCount": 180
}
```

#### Fetch Large Payload (Stress Testing)

**Endpoint**: `GET /api/books/large`

**Query Parameters**:
- `size` (required): Number of records to return
- `payloadKb` (required): Approximate payload size in KB per record

**Example**: `GET /api/books/large?size=1000&payloadKb=8`

**Use Case**: Performance testing and cache validation

#### Concurrent Batch Fetch

**Endpoint**: `GET /api/books/ids`

**Query Parameters**:
- `ids` (required): Comma-separated list of book IDs

**Example**: `GET /api/books/ids?ids=1,2,3,4,5`

**Response** (HTTP 200):
```json
{
  "books": [
    { "id": 1, "title": "Book 1", ... },
    { "id": 2, "title": "Book 2", ... }
  ],
  "fetchTimeMs": 45
}
```

**Note**: Uses concurrent stream processing for optimal performance

#### Create Book

**Endpoint**: `POST /api/books`

**Required Role**: ADMIN

**Request Body**:
```json
{
  "title": "Brave New World",
  "author": "Aldous Huxley",
  "isbn": "978-0060085260",
  "publishedYear": 1932,
  "pageCount": 268
}
```

**Response** (HTTP 201):
```json
{
  "id": 151,
  "title": "Brave New World",
  "author": "Aldous Huxley",
  "isbn": "978-0060085260",
  "publishedYear": 1932,
  "pageCount": 268
}
```

**Async Events**: Book creation event is published asynchronously to event listeners

#### Update Book

**Endpoint**: `PUT /api/books/{id}`

**Required Role**: ADMIN

**Example**: `PUT /api/books/1`

**Request Body**:
```json
{
  "title": "The Great Gatsby (Revised Edition)",
  "author": "F. Scott Fitzgerald",
  "isbn": "978-0743273565",
  "publishedYear": 1925,
  "pageCount": 180
}
```

**Response** (HTTP 200):
```json
{
  "id": 1,
  "title": "The Great Gatsby (Revised Edition)",
  ...
}
```

#### Delete Book

**Endpoint**: `DELETE /api/books/{id}`

**Required Role**: ADMIN

**Example**: `DELETE /api/books/1`

**Response** (HTTP 204): No Content

#### Stream Live Book Events

**Endpoint**: `GET /api/books/stream`

**Protocol**: Server-Sent Events (SSE)

**Headers**:
```
Authorization: Bearer <JWT_TOKEN>
```

**Usage** (JavaScript):
```javascript
const eventSource = new EventSource(
  'http://localhost:8080/api/books/stream',
  { withCredentials: false }
);

eventSource.onmessage = (event) => {
  console.log('Book event:', JSON.parse(event.data));
};

eventSource.onerror = (error) => {
  console.error('Stream error:', error);
  eventSource.close();
};
```

**Event Format**:
```json
{
  "eventType": "BOOK_CREATED",
  "bookId": 151,
  "timestamp": "2026-04-27T10:30:00Z"
}
```

### Metrics Endpoints

#### Get Executor Metrics (ADMIN only)

**Endpoint**: `GET /api/metrics/executor`

**Response** (HTTP 200):
```json
{
  "threadPoolSize": 10,
  "activeCount": 2,
  "queuedTasks": 5,
  "completedTasks": 1000
}
```

#### Get Cache Metrics (ADMIN only)

**Endpoint**: `GET /api/metrics/cache`

**Response** (HTTP 200):
```json
{
  "cacheSize": 150,
  "hitCount": 5432,
  "missCount": 287,
  "hitRate": 0.9497
}
```

### Health & Actuator Endpoints

#### Application Health

**Endpoint**: `GET /actuator/health`

**Response** (HTTP 200):
```json
{
  "status": "UP",
  "components": {
    "db": { "status": "UP" },
    "diskSpace": { "status": "UP" },
    "ping": { "status": "UP" }
  }
}
```

#### Prometheus Metrics

**Endpoint**: `GET /actuator/prometheus`

**Response**: Prometheus-formatted metrics

## 🔐 Authentication & Authorization

### Security Architecture

The application implements a **stateless, token-based security model** using JWT:

1. **Login**: User submits credentials to `/api/auth/login`
2. **Token Generation**: Server generates a JWT containing user roles and permissions
3. **Token Storage**: Client stores JWT (typically in localStorage or sessionStorage)
4. **Request Authorization**: Client includes JWT in `Authorization: Bearer <TOKEN>` header
5. **Validation**: Server validates token signature and expiration on each request
6. **Authorization**: Endpoints check user roles to determine access

### Role-Based Access Control

| Role | Permissions |
|------|---|
| USER | GET /api/books/* (all read endpoints) |
| ADMIN | All endpoints (GET, POST, PUT, DELETE) + metrics endpoints |

### JWT Token Structure

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyIiwiZXhwIjoxNzE2NzgyMDAwfQ.signature
├─ Header: Algorithm (HS256) and type (JWT)
├─ Payload: Subject (username), expiration, roles
└─ Signature: HMAC-SHA256 signed with secret key
```

### Obtaining and Using Tokens

```bash
# Step 1: Login and get token
TOKEN=$(curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"user","password":"password"}' | jq -r '.token')

# Step 2: Use token in subsequent requests
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/books
```

## ✨ Features

### 1. Command Query Separation (CQS)

Separates read and write operations into distinct command and query services:

- **Command Services**: Handle CREATE, UPDATE, DELETE operations
- **Query Services**: Handle READ operations with caching
- **Benefits**: 
  - Independent scaling and optimization
  - Clear separation of concerns
  - Easier to implement caching on queries

### 2. Distributed Caching with Caffeine

High-performance in-memory caching reduces database load:

- **Cache Policy**: TTL (Time-To-Live) based expiration
- **Cache Invalidation**: Automatic on CREATE, UPDATE, DELETE
- **Metrics**: Cache hit/miss rates available via `/api/metrics/cache`
- **Configuration**: Customizable via `application.yml`

```yaml
spring:
  cache:
    caffeine:
      spec: "maximumSize=10000,expireAfterWrite=10m"
```

### 3. Asynchronous Event Processing

Book lifecycle events are published asynchronously:

- **Events**: BOOK_CREATED, BOOK_UPDATED, BOOK_DELETED
- **Listeners**: Decoupled event handlers for logging, notifications, etc.
- **Benefits**: Non-blocking operations, improved response times

### 4. Server-Sent Events (SSE)

Real-time streaming of book events to connected clients:

- **Protocol**: HTTP with `text/event-stream` content type
- **Use Cases**: Live dashboards, real-time updates, event monitoring
- **No Polling**: Reduces client-side complexity

### 5. Correlation ID Propagation

Every request includes a unique `X-Correlation-Id` for traceability:

- **Purpose**: Track requests across multiple services
- **Usage**: Included in logs, metrics, and error responses
- **Format**: UUID v4

```bash
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/books \
  -H "X-Correlation-Id: 550e8400-e29b-41d4-a716-446655440000"
```

### 6. Concurrent Batch Processing

The `/api/books/ids` endpoint uses parallel streams for optimal performance:

- **Technique**: Java Streams with concurrent execution
- **Performance**: ~10-100x faster than sequential processing for large batches
- **Thread Pool**: Configurable via `ForkJoinPool`

### 7. Input Validation

All API inputs are validated using JSR-380 Bean Validation:

- **Constraints**: `@NotBlank`, `@Min`, `@Max`, `@Pattern`, etc.
- **Error Responses**: HTTP 400 Bad Request with validation details
- **Example**: ISBN format validation, page count range

## 📊 Monitoring and Observability

The application includes comprehensive observability through three layers:

### 1. Application Logs (Centralized with ELK Stack)

**Components**:
- **Logstash**: Collects and processes logs
- **Elasticsearch**: Stores logs for search and analysis
- **Kibana**: Visualizes logs and creates dashboards

**Setup**:
```bash
# Start ELK Stack
docker-compose up -d elasticsearch logstash kibana

# Verify services
curl http://localhost:9200/_cluster/health  # Elasticsearch
curl http://localhost:5601                   # Kibana web UI
```

**Accessing Kibana**:
1. Navigate to `http://localhost:5601`
2. Create index pattern: `logstash-*`
3. View and analyze application logs in real-time

**Structured Logging Format**:
```json
{
  "@timestamp": "2026-04-27T10:30:00.000Z",
  "message": "Book retrieved successfully",
  "level": "INFO",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "service": "cqs-app"
}
```

### 2. Metrics & Performance (Prometheus + Grafana)

**Components**:
- **Prometheus**: Collects time-series metrics
- **Grafana**: Visualizes metrics with customizable dashboards

**Setup**:
```bash
# Start Prometheus and Grafana
docker-compose up -d prometheus grafana

# Verify services
curl http://localhost:9090                   # Prometheus
curl http://localhost:3000                   # Grafana web UI
```

**Accessing Prometheus**:
1. Navigate to `http://localhost:9090`
2. Execute queries: `http_requests_total`, `cache_hits_total`, etc.

**Accessing Grafana**:
1. Navigate to `http://localhost:3000`
2. Default credentials: `admin` / `admin`
3. Add Prometheus data source: `http://prometheus:9090`
4. Import dashboards or create custom ones

**Key Metrics**:
- `http_requests_total`: Total HTTP requests by endpoint and method
- `http_request_duration_seconds`: Request duration histogram
- `jvm_memory_used_bytes`: JVM memory usage
- `cache_puts_total`: Cache put operations
- `cache_hits_total`: Cache hit count
- `cache_misses_total`: Cache miss count

### 3. Application Health (Spring Actuator)

**Health Endpoint**: `GET /actuator/health`

**Shows**:
- Database connectivity
- Disk space availability
- Application status
- Custom health indicators

**Full Actuator Endpoints**:
```
GET /actuator/metrics              # Available metrics
GET /actuator/metrics/{metric}     # Specific metric details
GET /actuator/env                  # Environment properties
GET /actuator/loggers              # Logger configuration
```

### Running the Complete Observability Stack

```bash
# Start all monitoring services in background
docker-compose up -d

# Check all services
docker-compose ps

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# View specific service logs
docker-compose logs -f elasticsearch
docker-compose logs -f logstash
docker-compose logs -f prometheus
docker-compose logs -f grafana
```

**Service Endpoints Summary**:

| Service | URL | Port |
|---------|-----|------|
| Application | http://localhost:8080 | 8080 |
| Elasticsearch | http://localhost:9200 | 9200 |
| Logstash | N/A | 5000 |
| Kibana | http://localhost:5601 | 5601 |
| Prometheus | http://localhost:9090 | 9090 |
| Grafana | http://localhost:3000 | 3000 |

### Database Console

H2 Database Web Console (useful for development):

**URL**: `http://localhost:8080/h2-console`

**Connection Settings**:
- **JDBC URL**: `jdbc:h2:mem:cqsdb`
- **Username**: `sa`
- **Password**: (leave blank)

## 👨‍💻 Development

### Code Organization

```
src/main/java/com/example/cqsapp/
├── CqsAppApplication.java              # Spring Boot main class
├── controller/
│   ├── AuthController.java             # Login and token generation
│   └── BookController.java             # Book CRUD endpoints
├── service/
│   ├── command/
│   │   └── BookCommandService.java     # Write operations (Create, Update, Delete)
│   ├── query/
│   │   └── BookQueryService.java       # Read operations (Get, Search)
│   └── AuthService.java                # Authentication logic
├── repository/
│   ├── BookRepository.java             # JPA Repository for Book entity
│   └── UserRepository.java             # JPA Repository for User entity
├── entity/
│   ├── Book.java                       # JPA Entity for books
│   └── User.java                       # JPA Entity for users
├── dto/
│   ├── BookDTO.java                    # DTO for Book API responses
│   ├── LoginRequest.java               # DTO for login request
│   └── TokenResponse.java              # DTO for token response
├── security/
│   ├── JwtTokenProvider.java           # JWT token generation and validation
│   ├── JwtAuthenticationFilter.java    # Request filter for JWT validation
│   └── SecurityConfig.java             # Spring Security configuration
├── event/
│   ├── BookEvent.java                  # Book event model
│   ├── BookEventPublisher.java         # Event publisher
│   └── BookEventListener.java          # Async event listener
├── cache/
│   └── CacheConfig.java                # Caffeine cache configuration
└── exception/
    └── GlobalExceptionHandler.java     # Centralized exception handling
```

### Running Tests

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=BookControllerTest

# Run tests with coverage
mvn test jacoco:report

# View coverage report
open target/site/jacoco/index.html  # macOS
xdg-open target/site/jacoco/index.html  # Linux
```

### Development Workflow

1. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make changes and commit**:
   ```bash
   git add .
   git commit -m "Add your feature description"
   ```

3. **Run tests and build**:
   ```bash
   mvn clean package
   ```

4. **Push and create a pull request**:
   ```bash
   git push origin feature/your-feature-name
   ```

### Adding New Features

Example: Adding a new endpoint to filter books by author

1. **Add DTO**:
   ```java
   public class BookFilterDTO {
       private String author;
       private Integer minYear;
       // getters/setters
   }
   ```

2. **Add query method to Repository**:
   ```java
   List<Book> findByAuthorContainingIgnoreCase(String author);
   ```

3. **Add service method**:
   ```java
   public List<BookDTO> searchByAuthor(String author) {
       return bookRepository.findByAuthorContainingIgnoreCase(author)
           .stream()
           .map(BookDTO::from)
           .collect(Collectors.toList());
   }
   ```

4. **Add controller endpoint**:
   ```java
   @GetMapping("/search/author")
   public ResponseEntity<List<BookDTO>> searchByAuthor(@RequestParam String author) {
       return ResponseEntity.ok(bookQueryService.searchByAuthor(author));
   }
   ```

5. **Add tests** and document in API section

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

**Code Style**:
- Follow Java naming conventions (camelCase for methods/variables, PascalCase for classes)
- Add Javadoc for public methods
- Keep methods focused and single-responsibility
- Write unit tests for new features

## 📄 License

This project is open source and available under the MIT License.

## 👤 Author

**Soumya Banerjee**

- Email: [soumyab890@gmail.com](mailto:soumyab890@gmail.com) or [banerjeeworks@gmail.com](mailto:banerjeeworks@gmail.com)
- GitHub: [@banerjeeworks](https://github.com/banerjeeworks)
- Interests: Full Stack Development, Backend Systems, Ktor, Spring Boot, Kotlin, Java

## 📞 Support

For issues, questions, or suggestions:

1. **Open an Issue**: Visit [GitHub Issues](https://github.com/banerjeeworks/library-system-repo/issues)
2. **Start a Discussion**: Visit [GitHub Discussions](https://github.com/banerjeeworks/library-system-repo/discussions)
3. **Email**: banerjeeworks@gmail.com

## 🔗 Additional Resources

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA Guide](https://spring.io/projects/spring-data-jpa)
- [JWT Introduction](https://jwt.io/)
- [Elasticsearch Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/index.html)
- [Prometheus Query Language](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Grafana Dashboard Guide](https://grafana.com/docs/grafana/latest/dashboards/)

---

**Last Updated**: April 27, 2026

**Status**: ✅ Production Ready

