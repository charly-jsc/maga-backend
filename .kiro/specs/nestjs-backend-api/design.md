# Design Document

## Overview

This design document outlines the architecture and implementation approach for a NestJS backend API that will serve as the foundation for a new product. The system will leverage AWS Cognito for authentication, provide RESTful endpoints for data management, and be containerized for deployment on AWS Lightsail Containers.

The API will follow Domain-Driven Design principles with a modular architecture that promotes scalability, maintainability, and testability. The system will use Prisma as the ORM for database operations, implement abstract interfaces to decouple from specific service implementations, and provide comprehensive validation, error handling, and auto-generated API documentation through Swagger.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    Client[Client Applications] --> LB[AWS Lightsail Load Balancer]
    LB --> Container[NestJS Container]
    Container --> Cognito[AWS Cognito]
    Container --> DB[(Database)]
    Container --> Logs[CloudWatch Logs]
    
    subgraph "NestJS Application"
        Container --> Auth[Auth Module]
        Container --> API[API Modules]
        Container --> Core[Core Module]
    end
```

### Application Architecture

The application will follow a layered architecture pattern:

1. **Presentation Layer**: Controllers handling HTTP requests/responses
2. **Business Logic Layer**: Services containing domain logic
3. **Data Access Layer**: Repositories and entities for data persistence
4. **Infrastructure Layer**: External service integrations (AWS Cognito, database)

### Module Structure

```
src/
├── main.ts                 # Application bootstrap
├── app.module.ts          # Root module
├── config/                # Configuration management
│   ├── database.config.ts
│   ├── auth.config.ts
│   └── app.config.ts
├── common/                # Shared utilities
│   ├── decorators/
│   ├── filters/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── interfaces/            # Abstract interfaces
│   ├── auth.interface.ts
│   ├── database.interface.ts
│   └── user.interface.ts
├── auth/                  # Authentication module
│   ├── auth.module.ts
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── guards/
│   └── implementations/
│       └── cognito-auth.service.ts
├── database/              # Database module
│   ├── database.module.ts
│   ├── prisma.service.ts
│   └── implementations/
│       └── prisma-user.repository.ts
├── users/                 # User management module
│   ├── users.module.ts
│   ├── users.controller.ts
│   ├── users.service.ts
│   ├── entities/
│   └── dto/
└── health/               # Health check module
    ├── health.module.ts
    └── health.controller.ts
```

## Components and Interfaces

### Core Components

#### 1. Abstract Interfaces
- **IAuthService**: Abstract authentication service interface
- **IUserRepository**: Abstract user repository interface
- **IDatabaseService**: Abstract database service interface

#### 2. Authentication Module
- **AuthGuard**: Generic authentication guard using IAuthService
- **AuthService**: Business logic using IAuthService interface
- **CognitoAuthService**: AWS Cognito implementation of IAuthService
- **AuthController**: Provides authentication endpoints and user info

#### 3. Database Module
- **PrismaService**: Prisma client service implementing IDatabaseService
- **PrismaUserRepository**: Prisma implementation of IUserRepository

#### 4. User Management Module
- **UserEntity**: Prisma model representing users
- **UserService**: Business logic using IUserRepository interface
- **UserController**: REST endpoints for user management

#### 5. Configuration Module
- **DatabaseConfig**: Database connection configuration
- **AuthConfig**: Authentication service configuration (supports multiple providers)
- **AppConfig**: General application configuration

#### 6. Common Module
- **ValidationPipe**: Global input validation
- **ExceptionFilter**: Global error handling
- **LoggingInterceptor**: Request/response logging
- **TransformInterceptor**: Response transformation

### Key Interfaces

```typescript
// Abstract authentication service interface
interface IAuthService {
  validateToken(token: string): Promise<IAuthContext>;
  extractUserInfo(token: string): Promise<IUserInfo>;
}

// Abstract user repository interface
interface IUserRepository {
  findById(id: string): Promise<IUser | null>;
  findByAuthId(authId: string): Promise<IUser | null>;
  findByEmail(email: string): Promise<IUser | null>;
  create(userData: CreateUserData): Promise<IUser>;
  update(id: string, userData: UpdateUserData): Promise<IUser>;
  delete(id: string): Promise<void>;
}

// Abstract database service interface
interface IDatabaseService {
  connect(): Promise<void>;
  disconnect(): Promise<void>;
  isHealthy(): Promise<boolean>;
}

// User entity interface
interface IUser {
  id: string;
  authId: string; // Generic auth provider ID (Cognito ID, etc.)
  email: string;
  firstName: string;
  lastName: string;
  createdAt: Date;
  updatedAt: Date;
}

// Authentication context interface
interface IAuthContext {
  userId: string;
  authId: string;
  email: string;
  roles: string[];
}

// User info from auth provider
interface IUserInfo {
  authId: string;
  email: string;
  firstName?: string;
  lastName?: string;
}

// API response interface
interface IApiResponse<T> {
  success: boolean;
  data?: T;
  message?: string;
  errors?: string[];
}
```

## Data Models

### Database Schema

#### Prisma Schema
```prisma
model User {
  id        String   @id @default(cuid())
  authId    String   @unique @map("auth_id") // Generic auth provider ID
  email     String   @unique
  firstName String   @map("first_name")
  lastName  String   @map("last_name")
  isActive  Boolean  @default(true) @map("is_active")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  @@map("users")
  @@index([authId])
  @@index([email])
}
```

### Entity Relationships

```mermaid
erDiagram
    User {
        string id PK
        string auth_id UK
        string email UK
        string first_name
        string last_name
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }
```

### DTOs (Data Transfer Objects)

#### CreateUserDto
```typescript
export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(2)
  firstName: string;

  @IsString()
  @MinLength(2)
  lastName: string;
}
```

#### UpdateUserDto
```typescript
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  @MinLength(2)
  firstName?: string;

  @IsOptional()
  @IsString()
  @MinLength(2)
  lastName?: string;

  @IsOptional()
  @IsBoolean()
  isActive?: boolean;
}
```

## Error Handling

### Error Response Structure

All API errors will follow a consistent structure:

```typescript
interface ErrorResponse {
  success: false;
  message: string;
  statusCode: number;
  timestamp: string;
  path: string;
  errors?: ValidationError[];
}
```

### Error Categories

1. **Validation Errors (400)**: Input validation failures
2. **Authentication Errors (401)**: Invalid or missing Cognito tokens
3. **Authorization Errors (403)**: Insufficient permissions
4. **Not Found Errors (404)**: Resource not found
5. **Server Errors (500)**: Internal application errors

### Global Exception Filter

```typescript
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    // Handle different exception types
    // Log errors appropriately
    // Return structured error responses
  }
}
```

## Testing Strategy

### Testing Pyramid

1. **Unit Tests (70%)**
   - Service layer business logic
   - Utility functions
   - DTOs and validation

2. **Integration Tests (20%)**
   - Controller endpoints
   - Database operations
   - AWS Cognito integration

3. **End-to-End Tests (10%)**
   - Complete user workflows
   - API contract validation

### Testing Tools

- **Jest**: Primary testing framework
- **Supertest**: HTTP endpoint testing
- **Test Containers**: Database testing with Docker
- **AWS SDK Mocks**: Mocking AWS services

### Test Structure

```
test/
├── unit/
│   ├── services/
│   ├── controllers/
│   └── utils/
├── integration/
│   ├── auth/
│   ├── users/
│   └── database/
└── e2e/
    ├── auth.e2e-spec.ts
    └── users.e2e-spec.ts
```

## Security Considerations

### Authentication Flow

1. Client obtains JWT token from auth provider (e.g., AWS Cognito)
2. Client includes token in Authorization header
3. AuthGuard uses IAuthService implementation to validate token
4. User context extracted from token claims via IAuthService
5. Request proceeds with authenticated user context

This abstraction allows switching between different auth providers (Cognito, Auth0, Firebase, etc.) without changing the core application logic.

### Security Measures

- **JWT Token Validation**: All protected endpoints validate tokens via IAuthService
- **Input Validation**: Comprehensive validation using class-validator
- **SQL Injection Prevention**: Prisma's type-safe queries and parameterization
- **CORS Configuration**: Proper cross-origin resource sharing setup
- **Rate Limiting**: Request throttling to prevent abuse
- **Helmet Integration**: Security headers middleware

## Deployment Architecture

### Docker Configuration

#### Multi-stage Dockerfile
```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage
FROM node:18-alpine AS production
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "run", "start:prod"]
```

### AWS Lightsail Container Service

#### Container Configuration
- **CPU**: 0.25 vCPU
- **Memory**: 512 MB
- **Scale**: 1-3 instances (auto-scaling)
- **Health Check**: `/health` endpoint
- **Environment Variables**: Injected via Lightsail configuration

#### Environment Variables
```
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://...
AUTH_PROVIDER=cognito
AWS_COGNITO_USER_POOL_ID=...
AWS_COGNITO_CLIENT_ID=...
AWS_REGION=...
```

### Monitoring and Logging

- **Health Checks**: `/health` and `/health/ready` endpoints
- **Structured Logging**: JSON format for CloudWatch integration
- **Metrics**: Custom application metrics
- **Error Tracking**: Comprehensive error logging and alerting

## API Documentation

### Swagger Configuration

The API will provide comprehensive documentation through Swagger/OpenAPI:

- **Interactive Documentation**: Available at `/api/docs`
- **OpenAPI Spec**: Available at `/api/docs-json`
- **Authentication**: JWT token support in Swagger UI (provider-agnostic)
- **Schema Generation**: Automatic DTO to schema conversion

### Documentation Features

- Request/response examples
- Authentication requirements
- Error response documentation
- Model schemas with validation rules
- Try-it-out functionality with JWT token support