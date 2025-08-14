# Recipe API Backend Design Document

## Table of Contents
- [[Overview](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#overview)](#overview)
- [[Architecture](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#architecture)](#architecture)
- [[Database Design](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#database-design)](#database-design)
- [[Authentication System](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#authentication-system)](#authentication-system)
- [[API Endpoints](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#api-endpoints)](#api-endpoints)
- [[Middleware Layer](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#middleware-layer)](#middleware-layer)
- [[Error Handling](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#error-handling)](#error-handling)
- [[Security Considerations](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#security-considerations)](#security-considerations)
- [[Performance Optimizations](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#performance-optimizations)](#performance-optimizations)
- [[Deployment Configuration](https://github.com/Little-Friendly/CookMate/wiki/Recipe-API-Backend-Design-Document/_edit#deployment-configuration)](#deployment-configuration)

## Overview

The Recipe API is a comprehensive backend service built for a recipe sharing platform. It enables users to create, discover, save, and rate recipes while maintaining a social aspect through public/private recipe sharing.

### Core Features
- User authentication with JWT tokens
- Recipe CRUD operations with rich metadata
- Social features (save, rate, cook recipes)
- Advanced filtering and search capabilities
- User dashboard with statistics and activity feeds
- Comprehensive pagination system

### Technology Stack
- **Runtime:** Node.js with ES Modules
- **Framework:** Express.js
- **Database:** PostgreSQL with Prisma ORM
- **Authentication:** JWT with bcrypt password hashing
- **Environment:** dotenv for configuration management

## Architecture

### Project Structure
```
backend/
├── server.js                 # Application entry point
├── config/
│   ├── database.js          # Prisma client configuration
│   └── jwt.js               # JWT utilities
├── controllers/             # Business logic handlers
│   ├── authController.js
│   ├── recipeController.js
│   ├── dashboardController.js
│   └── userController.js
├── middleware/              # Request processing layers
│   ├── auth.js
│   ├── validation.js
│   └── errorHandler.js
├── routes/                  # API route definitions
│   ├── index.js
│   ├── auth.js
│   ├── recipes.js
│   ├── dashboard.js
│   └── users.js
├── utils/                   # Helper functions
│   ├── queryHelpers.js
│   └── responseHelpers.js
├── constants/               # Application constants
│   └── index.js
└── prisma/
    └── schema.prisma        # Database schema
```

### Architectural Patterns
- **MVC Pattern:** Clear separation between routes, controllers, and data models
- **Middleware Pattern:** Layered request processing for auth, validation, and error handling
- **Repository Pattern:** Prisma ORM acts as data access layer
- **Factory Pattern:** JWT token generation utilities

## Database Design

### Entity Relationship Model

```mermaid
erDiagram
    User ||--o{ Recipe : creates
    User ||--o{ SavedRecipe : saves
    User ||--o{ CookedRecipe : cooks
    Recipe ||--o{ SavedRecipe : "saved by"
    Recipe ||--o{ CookedRecipe : "cooked by"

    User {
        int id PK
        string email UK
        string username UK
        string passwordHash
        string firstName
        string lastName
        datetime createdAt
        datetime updatedAt
    }

    Recipe {
        int id PK
        string title
        string description
        string imageUrl
        int prepTime
        int cookTime
        int servings
        enum difficulty
        boolean isPublic
        json ingredients
        json instructions
        datetime createdAt
        datetime updatedAt
        int userId FK
    }

    SavedRecipe {
        int id PK
        datetime savedAt
        int userId FK
        int recipeId FK
    }

    CookedRecipe {
        int id PK
        int rating
        string notes
        datetime cookedAt
        int userId FK
        int recipeId FK
    }
```

### Schema Details

#### User Table
- **Primary Key:** Auto-incrementing integer ID
- **Unique Constraints:** Email and username
- **Security:** Password stored as bcrypt hash (12 rounds)
- **Audit:** Created/updated timestamps

#### Recipe Table
- **Content Storage:** JSON fields for flexible ingredients/instructions
- **Metadata:** Prep time, cook time, servings, difficulty level
- **Visibility:** Public/private flag for access control
- **Performance:** Indexed on userId, isPublic, difficulty, createdAt

#### Relationship Tables
- **SavedRecipe:** Many-to-many relationship with unique constraint
- **CookedRecipe:** Includes rating (1-5) and personal notes
- **Cascade Deletes:** Maintains referential integrity

### Data Validation
- **Difficulty Enum:** EASY, MEDIUM, HARD
- **Rating Range:** 1-5 integer values
- **Required Fields:** Enforced at application and database level
- **Data Types:** Proper typing with Prisma schema validation

## Authentication System

### JWT Implementation

#### Token Structure
```javascript
// Access Token Payload
{
  userId: number,
  username: string,
  email: string,
  exp: timestamp,
  iss: "recipe-api",
  aud: "recipe-app"
}

// Refresh Token Payload (minimal)
{
  userId: number,
  exp: timestamp,
  iss: "recipe-api",
  aud: "recipe-app"
}
```

#### Token Lifecycle
1. **Registration/Login:** Generate token pair (access + refresh)
2. **Access Token:** 7-day expiration (configurable)
3. **Refresh Token:** 30-day expiration (configurable)
4. **Token Refresh:** Exchange valid refresh token for new token pair
5. **Logout:** Client-side token deletion (stateless approach)

### Authentication Middleware

#### Required Authentication (`authenticateToken`)
- Validates `Authorization: Bearer <token>` header
- Verifies token signature and expiration
- Attaches user data to request object
- Returns 401 for missing/invalid tokens

#### Optional Authentication (`optionalAuth`)
- Attempts authentication but allows unauthenticated requests
- Used for public endpoints with personalized features
- Gracefully handles invalid tokens

### Password Security
- **Hashing:** bcrypt with 12 salt rounds
- **Validation:** Minimum 6 characters (configurable)
- **Change Flow:** Requires current password verification

## API Endpoints

### Authentication Routes (`/api/auth`)

| Method | Endpoint | Auth Required | Description |
|--------|----------|---------------|-------------|
| POST | `/register` | No | Create new user account |
| POST | `/login` | No | Authenticate user |
| POST | `/refresh` | No | Refresh access token |
| POST | `/logout` | Yes | Logout user |
| GET | `/profile` | Yes | Get user profile |
| PUT | `/profile` | Yes | Update user profile |
| PUT | `/change-password` | Yes | Change password |

### Recipe Routes (`/api/recipes`)

#### Public Endpoints
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/` | Optional | List all public recipes |
| GET | `/:id` | Optional | Get single recipe |

#### Protected Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/` | Create new recipe |
| PUT | `/:id` | Update own recipe |
| DELETE | `/:id` | Delete own recipe |
| POST | `/:id/save` | Save recipe to collection |
| DELETE | `/:id/save` | Remove from saved |
| POST | `/:id/cook` | Mark recipe as cooked |
| GET | `/saved/list` | Get saved recipes |
| GET | `/cooked/list` | Get cooked recipes |

### Dashboard Routes (`/api/`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/dashboard` | Get dashboard data |
| GET | `/my-recipes` | Get user's created recipes |

### User Routes (`/api/users`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/stats` | Get current user stats |
| GET | `/:userId/stats` | Get specific user stats |

### Query Parameters

#### Filtering
- `search`: Text search in title/description
- `difficulty`: Filter by difficulty level
- `minServings`/`maxServings`: Serving range
- `maxPrepTime`/`maxCookTime`: Time constraints

#### Sorting
- `sortBy`: Field to sort by (createdAt, title, prepTime, etc.)
- `sortOrder`: asc or desc

#### Pagination
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 12, max: 100)

## Middleware Layer

### Authentication Middleware
- **Token Validation:** JWT signature and expiration verification
- **User Context:** Attaches user information to request
- **Error Handling:** Standardized authentication error responses

### Validation Middleware
- **ID Validation:** Ensures numeric IDs for recipes and users
- **Type Conversion:** Parses string IDs to integers
- **Error Responses:** Consistent validation error format

### Error Handling Middleware
- **Prisma Errors:** Database-specific error mapping
- **Validation Errors:** Input validation error formatting
- **Generic Errors:** Catch-all error handler
- **Environment-Aware:** Detailed errors in development only

## Error Handling

### Error Response Format
```javascript
{
  success: false,
  error: "User-friendly error message",
  details: "Detailed error info (development only)"
}
```

### Error Categories

#### Authentication Errors (401)
- Missing or invalid tokens
- Expired tokens
- Invalid credentials

#### Authorization Errors (403)
- Insufficient permissions
- Resource ownership violations
- Private resource access attempts

#### Validation Errors (400)
- Invalid input data
- Missing required fields
- Type conversion failures

#### Not Found Errors (404)
- Non-existent resources
- Deleted resources

#### Conflict Errors (409)
- Duplicate entries (email, username)
- Constraint violations

#### Database Errors
- **P2002:** Unique constraint violation → 409 Conflict
- **P2025:** Record not found → 404 Not Found
- **Other Prisma errors:** → 500 Internal Server Error

## Security Considerations

### Data Protection
- **Password Storage:** bcrypt hashing with salt rounds
- **JWT Secrets:** Environment variable configuration
- **SQL Injection:** Prisma ORM parameterized queries
- **Input Validation:** Type checking and sanitization

### Access Control
- **Resource Ownership:** Users can only modify their own data
- **Privacy Levels:** Public/private recipe visibility
- **Token Validation:** Comprehensive JWT verification
- **CORS Configuration:** Cross-origin request handling

### Security Headers
- **Environment Variables:** Sensitive data in .env files
- **Error Information:** Limited error details in production
- **Token Expiration:** Reasonable token lifespans

## Performance Optimizations

### Database Optimizations
- **Indexing Strategy:**
  - Primary keys (auto-indexed)
  - Foreign keys (userId, recipeId)
  - Query fields (isPublic, difficulty, createdAt)
  - Unique constraints (email, username)

- **Query Optimization:**
  - Selective field retrieval with Prisma `select`
  - Efficient counting with `_count`
  - Concurrent queries with `Promise.all`
  - Proper JOIN operations through Prisma includes

### Caching Strategy
- **Prisma Connection Pooling:** Singleton database client
- **Query Result Optimization:** Minimal data selection
- **Pagination:** Limit query result sizes

### Response Optimization
- **Data Transformation:** Clean response objects
- **Pagination Metadata:** Efficient page calculation
- **Relationship Loading:** Strategic data inclusion

## Deployment Configuration

### Environment Variables
```bash
# Database
DATABASE_URL="postgresql://..."
DIRECT_URL="postgresql://..."

# JWT Configuration
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN="7d"
JWT_REFRESH_EXPIRES_IN="30d"

# Server Configuration
PORT="8080"
NODE_ENV="production"
```

### Health Check Endpoint
- **Endpoint:** `GET /health`
- **Response:** Server status and timestamp
- **Usage:** Load balancer and monitoring integration

### Logging Configuration
- **Development:** Full query logging with Prisma
- **Production:** Error-only logging for performance
- **Error Tracking:** Comprehensive error logging

## API Response Formats

### Success Response
```javascript
{
  success: true,
  message: "Operation successful",
  data: { /* response data */ }
}
```

### Paginated Response
```javascript
{
  success: true,
  message: "Success",
  data: {
    items: [/* array of items */],
    pagination: {
      currentPage: 1,
      totalPages: 10,
      totalItems: 100,
      itemsPerPage: 12,
      hasNextPage: true,
      hasPreviousPage: false
    }
  }
}
```

### Error Response
```javascript
{
  success: false,
  error: "Error description"
}
```

This design document provides a comprehensive overview of the Recipe API backend architecture, covering all major components from database design to API endpoints and security considerations. The system is designed for scalability, maintainability, and security while providing a rich feature set for recipe sharing and management.