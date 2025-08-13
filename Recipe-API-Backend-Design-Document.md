<html><body>
<!--StartFragment--><html><head></head><body><h1>Recipe API Backend Design Document</h1>
<h2>Table of Contents</h2>
<ul>
<li><a href="#overview">Overview</a></li>
<li><a href="#architecture">Architecture</a></li>
<li><a href="#database-design">Database Design</a></li>
<li><a href="#authentication-system">Authentication System</a></li>
<li><a href="#api-endpoints">API Endpoints</a></li>
<li><a href="#middleware-layer">Middleware Layer</a></li>
<li><a href="#error-handling">Error Handling</a></li>
<li><a href="#security-considerations">Security Considerations</a></li>
<li><a href="#performance-optimizations">Performance Optimizations</a></li>
<li><a href="#deployment-configuration">Deployment Configuration</a></li>
</ul>
<h2>Overview</h2>
<p>The Recipe API is a comprehensive backend service built for a recipe sharing platform. It enables users to create, discover, save, and rate recipes while maintaining a social aspect through public/private recipe sharing.</p>
<h3>Core Features</h3>
<ul>
<li>User authentication with JWT tokens</li>
<li>Recipe CRUD operations with rich metadata</li>
<li>Social features (save, rate, cook recipes)</li>
<li>Advanced filtering and search capabilities</li>
<li>User dashboard with statistics and activity feeds</li>
<li>Comprehensive pagination system</li>
</ul>
<h3>Technology Stack</h3>
<ul>
<li><strong>Runtime:</strong> Node.js with ES Modules</li>
<li><strong>Framework:</strong> Express.js</li>
<li><strong>Database:</strong> PostgreSQL with Prisma ORM</li>
<li><strong>Authentication:</strong> JWT with bcrypt password hashing</li>
<li><strong>Environment:</strong> dotenv for configuration management</li>
</ul>
<h2>Architecture</h2>
<h3>Project Structure</h3>
<pre><code>backend/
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
</code></pre>
<h3>Architectural Patterns</h3>
<ul>
<li><strong>MVC Pattern:</strong> Clear separation between routes, controllers, and data models</li>
<li><strong>Middleware Pattern:</strong> Layered request processing for auth, validation, and error handling</li>
<li><strong>Repository Pattern:</strong> Prisma ORM acts as data access layer</li>
<li><strong>Factory Pattern:</strong> JWT token generation utilities</li>
</ul>
<h2>Database Design</h2>
<h3>Entity Relationship Model</h3>
<pre><code class="language-mermaid">erDiagram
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
</code></pre>
<h3>Schema Details</h3>
<h4>User Table</h4>
<ul>
<li><strong>Primary Key:</strong> Auto-incrementing integer ID</li>
<li><strong>Unique Constraints:</strong> Email and username</li>
<li><strong>Security:</strong> Password stored as bcrypt hash (12 rounds)</li>
<li><strong>Audit:</strong> Created/updated timestamps</li>
</ul>
<h4>Recipe Table</h4>
<ul>
<li><strong>Content Storage:</strong> JSON fields for flexible ingredients/instructions</li>
<li><strong>Metadata:</strong> Prep time, cook time, servings, difficulty level</li>
<li><strong>Visibility:</strong> Public/private flag for access control</li>
<li><strong>Performance:</strong> Indexed on userId, isPublic, difficulty, createdAt</li>
</ul>
<h4>Relationship Tables</h4>
<ul>
<li><strong>SavedRecipe:</strong> Many-to-many relationship with unique constraint</li>
<li><strong>CookedRecipe:</strong> Includes rating (1-5) and personal notes</li>
<li><strong>Cascade Deletes:</strong> Maintains referential integrity</li>
</ul>
<h3>Data Validation</h3>
<ul>
<li><strong>Difficulty Enum:</strong> EASY, MEDIUM, HARD</li>
<li><strong>Rating Range:</strong> 1-5 integer values</li>
<li><strong>Required Fields:</strong> Enforced at application and database level</li>
<li><strong>Data Types:</strong> Proper typing with Prisma schema validation</li>
</ul>
<h2>Authentication System</h2>
<h3>JWT Implementation</h3>
<h4>Token Structure</h4>
<pre><code class="language-javascript">// Access Token Payload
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
</code></pre>
<h4>Token Lifecycle</h4>
<ol>
<li><strong>Registration/Login:</strong> Generate token pair (access + refresh)</li>
<li><strong>Access Token:</strong> 7-day expiration (configurable)</li>
<li><strong>Refresh Token:</strong> 30-day expiration (configurable)</li>
<li><strong>Token Refresh:</strong> Exchange valid refresh token for new token pair</li>
<li><strong>Logout:</strong> Client-side token deletion (stateless approach)</li>
</ol>
<h3>Authentication Middleware</h3>
<h4>Required Authentication (<code>authenticateToken</code>)</h4>
<ul>
<li>Validates <code>Authorization: Bearer &lt;token&gt;</code> header</li>
<li>Verifies token signature and expiration</li>
<li>Attaches user data to request object</li>
<li>Returns 401 for missing/invalid tokens</li>
</ul>
<h4>Optional Authentication (<code>optionalAuth</code>)</h4>
<ul>
<li>Attempts authentication but allows unauthenticated requests</li>
<li>Used for public endpoints with personalized features</li>
<li>Gracefully handles invalid tokens</li>
</ul>
<h3>Password Security</h3>
<ul>
<li><strong>Hashing:</strong> bcrypt with 12 salt rounds</li>
<li><strong>Validation:</strong> Minimum 6 characters (configurable)</li>
<li><strong>Change Flow:</strong> Requires current password verification</li>
</ul>
<h2>API Endpoints</h2>
<h3>Authentication Routes (<code>/api/auth</code>)</h3>

Method | Endpoint | Auth Required | Description
-- | -- | -- | --
POST | /register | No | Create new user account
POST | /login | No | Authenticate user
POST | /refresh | No | Refresh access token
POST | /logout | Yes | Logout user
GET | /profile | Yes | Get user profile
PUT | /profile | Yes | Update user profile
PUT | /change-password | Yes | Change password


<h3>Query Parameters</h3>
<h4>Filtering</h4>
<ul>
<li><code>search</code>: Text search in title/description</li>
<li><code>difficulty</code>: Filter by difficulty level</li>
<li><code>minServings</code>/<code>maxServings</code>: Serving range</li>
<li><code>maxPrepTime</code>/<code>maxCookTime</code>: Time constraints</li>
</ul>
<h4>Sorting</h4>
<ul>
<li><code>sortBy</code>: Field to sort by (createdAt, title, prepTime, etc.)</li>
<li><code>sortOrder</code>: asc or desc</li>
</ul>
<h4>Pagination</h4>
<ul>
<li><code>page</code>: Page number (default: 1)</li>
<li><code>limit</code>: Items per page (default: 12, max: 100)</li>
</ul>
<h2>Middleware Layer</h2>
<h3>Authentication Middleware</h3>
<ul>
<li><strong>Token Validation:</strong> JWT signature and expiration verification</li>
<li><strong>User Context:</strong> Attaches user information to request</li>
<li><strong>Error Handling:</strong> Standardized authentication error responses</li>
</ul>
<h3>Validation Middleware</h3>
<ul>
<li><strong>ID Validation:</strong> Ensures numeric IDs for recipes and users</li>
<li><strong>Type Conversion:</strong> Parses string IDs to integers</li>
<li><strong>Error Responses:</strong> Consistent validation error format</li>
</ul>
<h3>Error Handling Middleware</h3>
<ul>
<li><strong>Prisma Errors:</strong> Database-specific error mapping</li>
<li><strong>Validation Errors:</strong> Input validation error formatting</li>
<li><strong>Generic Errors:</strong> Catch-all error handler</li>
<li><strong>Environment-Aware:</strong> Detailed errors in development only</li>
</ul>
<h2>Error Handling</h2>
<h3>Error Response Format</h3>
<pre><code class="language-javascript">{
  success: false,
  error: "User-friendly error message",
  details: "Detailed error info (development only)"
}
</code></pre>
<h3>Error Categories</h3>
<h4>Authentication Errors (401)</h4>
<ul>
<li>Missing or invalid tokens</li>
<li>Expired tokens</li>
<li>Invalid credentials</li>
</ul>
<h4>Authorization Errors (403)</h4>
<ul>
<li>Insufficient permissions</li>
<li>Resource ownership violations</li>
<li>Private resource access attempts</li>
</ul>
<h4>Validation Errors (400)</h4>
<ul>
<li>Invalid input data</li>
<li>Missing required fields</li>
<li>Type conversion failures</li>
</ul>
<h4>Not Found Errors (404)</h4>
<ul>
<li>Non-existent resources</li>
<li>Deleted resources</li>
</ul>
<h4>Conflict Errors (409)</h4>
<ul>
<li>Duplicate entries (email, username)</li>
<li>Constraint violations</li>
</ul>
<h4>Database Errors</h4>
<ul>
<li><strong>P2002:</strong> Unique constraint violation → 409 Conflict</li>
<li><strong>P2025:</strong> Record not found → 404 Not Found</li>
<li><strong>Other Prisma errors:</strong> → 500 Internal Server Error</li>
</ul>
<h2>Security Considerations</h2>
<h3>Data Protection</h3>
<ul>
<li><strong>Password Storage:</strong> bcrypt hashing with salt rounds</li>
<li><strong>JWT Secrets:</strong> Environment variable configuration</li>
<li><strong>SQL Injection:</strong> Prisma ORM parameterized queries</li>
<li><strong>Input Validation:</strong> Type checking and sanitization</li>
</ul>
<h3>Access Control</h3>
<ul>
<li><strong>Resource Ownership:</strong> Users can only modify their own data</li>
<li><strong>Privacy Levels:</strong> Public/private recipe visibility</li>
<li><strong>Token Validation:</strong> Comprehensive JWT verification</li>
<li><strong>CORS Configuration:</strong> Cross-origin request handling</li>
</ul>
<h3>Security Headers</h3>
<ul>
<li><strong>Environment Variables:</strong> Sensitive data in .env files</li>
<li><strong>Error Information:</strong> Limited error details in production</li>
<li><strong>Token Expiration:</strong> Reasonable token lifespans</li>
</ul>
<h2>Performance Optimizations</h2>
<h3>Database Optimizations</h3>
<ul>
<li>
<p><strong>Indexing Strategy:</strong></p>
<ul>
<li>Primary keys (auto-indexed)</li>
<li>Foreign keys (userId, recipeId)</li>
<li>Query fields (isPublic, difficulty, createdAt)</li>
<li>Unique constraints (email, username)</li>
</ul>
</li>
<li>
<p><strong>Query Optimization:</strong></p>
<ul>
<li>Selective field retrieval with Prisma <code>select</code></li>
<li>Efficient counting with <code>_count</code></li>
<li>Concurrent queries with <code>Promise.all</code></li>
<li>Proper JOIN operations through Prisma includes</li>
</ul>
</li>
</ul>
<h3>Caching Strategy</h3>
<ul>
<li><strong>Prisma Connection Pooling:</strong> Singleton database client</li>
<li><strong>Query Result Optimization:</strong> Minimal data selection</li>
<li><strong>Pagination:</strong> Limit query result sizes</li>
</ul>
<h3>Response Optimization</h3>
<ul>
<li><strong>Data Transformation:</strong> Clean response objects</li>
<li><strong>Pagination Metadata:</strong> Efficient page calculation</li>
<li><strong>Relationship Loading:</strong> Strategic data inclusion</li>
</ul>
<h2>Deployment Configuration</h2>
<h3>Environment Variables</h3>
<pre><code class="language-bash"># Database
DATABASE_URL="postgresql://..."
DIRECT_URL="postgresql://..."

# JWT Configuration
JWT_SECRET="your-secret-key"
JWT_EXPIRES_IN="7d"
JWT_REFRESH_EXPIRES_IN="30d"

# Server Configuration
PORT="8080"
NODE_ENV="production"
</code></pre>
<h3>Health Check Endpoint</h3>
<ul>
<li><strong>Endpoint:</strong> <code>GET /health</code></li>
<li><strong>Response:</strong> Server status and timestamp</li>
<li><strong>Usage:</strong> Load balancer and monitoring integration</li>
</ul>
<h3>Logging Configuration</h3>
<ul>
<li><strong>Development:</strong> Full query logging with Prisma</li>
<li><strong>Production:</strong> Error-only logging for performance</li>
<li><strong>Error Tracking:</strong> Comprehensive error logging</li>
</ul>
<h2>API Response Formats</h2>
<h3>Success Response</h3>
<pre><code class="language-javascript">{
  success: true,
  message: "Operation successful",
  data: { /* response data */ }
}
</code></pre>
<h3>Paginated Response</h3>
<pre><code class="language-javascript">{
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
</code></pre>
<h3>Error Response</h3>
<pre><code class="language-javascript">{
  success: false,
  error: "Error description"
}
</code></pre>
<p>This design document provides a comprehensive overview of the Recipe API backend architecture, covering all major components from database design to API endpoints and security considerations. The system is designed for scalability, maintainability, and security while providing a rich feature set for recipe sharing and management.</p></body></html><!--EndFragment-->
</body>
</html># Recipe API Backend Design Document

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