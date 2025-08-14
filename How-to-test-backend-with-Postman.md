# Recipe API - Postman Testing Guide

## Prerequisites Setup

### 1. Environment Setup
1. Open Postman
2. Create a new Environment called "Recipe API"
3. Add these variables:
   - `baseURL`: `http://localhost:8080`
   - `accessToken`: (leave empty - will be set automatically)
   - `refreshToken`: (leave empty - will be set automatically)
   - `userId`: (leave empty - will be set automatically)
   - `recipeId`: (leave empty - will be set automatically)

### 2. Collection Setup
1. Create a new Collection called "Recipe API Tests"
2. In Collection settings → Variables, add the same variables as above
3. Set up Collection-level Pre-request Script (optional):
```javascript
// Auto-set Authorization header if accessToken exists
if (pm.environment.get("accessToken")) {
    pm.request.headers.add({
        key: "Authorization",
        value: "Bearer " + pm.environment.get("accessToken")
    });
}
```

---

## Section 1: Health Check & Basic Setup

### Test 1: Health Check
**Purpose**: Verify the server is running

- **Method**: `GET`
- **URL**: `{{baseURL}}/health`
- **Expected Response**: 
```json
{
    "status": "OK",
    "timestamp": "2025-01-XX..."
}
```

---

## Section 2: Authentication Endpoints

### Test 2: User Registration
**Purpose**: Create a new user account

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/auth/register`
- **Headers**: `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "email": "testuser@example.com",
    "password": "password123",
    "firstName": "Test",
    "lastName": "User",
    "username": "testuser"
}
```

**Post-response Script**:
```javascript
if (pm.response.code === 201) {
    const response = pm.response.json();
    pm.environment.set("accessToken", response.data.tokens.accessToken);
    pm.environment.set("refreshToken", response.data.tokens.refreshToken);
    pm.environment.set("userId", response.data.user.id);
}
```

### Test 3: User Login
**Purpose**: Login with existing credentials

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/auth/login`
- **Headers**: `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "email": "testuser@example.com",
    "password": "password123"
}
```

**Post-response Script**:
```javascript
if (pm.response.code === 200) {
    const response = pm.response.json();
    pm.environment.set("accessToken", response.data.tokens.accessToken);
    pm.environment.set("refreshToken", response.data.tokens.refreshToken);
    pm.environment.set("userId", response.data.user.id);
}
```

### Test 4: Get User Profile
**Purpose**: Retrieve authenticated user's profile

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/auth/profile`
- **Headers**: `Authorization: Bearer {{accessToken}}`

### Test 5: Update User Profile
**Purpose**: Update user information

- **Method**: `PUT`
- **URL**: `{{baseURL}}/api/auth/profile`
- **Headers**: 
  - `Authorization: Bearer {{accessToken}}`
  - `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "firstName": "Updated",
    "lastName": "Name"
}
```

### Test 6: Change Password
**Purpose**: Update user password

- **Method**: `PUT`
- **URL**: `{{baseURL}}/api/auth/change-password`
- **Headers**: 
  - `Authorization: Bearer {{accessToken}}`
  - `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "currentPassword": "password123",
    "newPassword": "newpassword123"
}
```

### Test 7: Refresh Token
**Purpose**: Get new access token using refresh token

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/auth/refresh`
- **Headers**: `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "refreshToken": "{{refreshToken}}"
}
```

**Post-response Script**:
```javascript
if (pm.response.code === 200) {
    const response = pm.response.json();
    pm.environment.set("accessToken", response.data.tokens.accessToken);
    pm.environment.set("refreshToken", response.data.tokens.refreshToken);
}
```

### Test 8: Logout
**Purpose**: Logout user

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/auth/logout`
- **Headers**: `Authorization: Bearer {{accessToken}}`

---

## Section 3: Recipe CRUD Operations

### Test 9: Create Recipe
**Purpose**: Create a new recipe

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/recipes`
- **Headers**: 
  - `Authorization: Bearer {{accessToken}}`
  - `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "title": "Test Recipe",
    "description": "A delicious test recipe",
    "prepTime": 15,
    "cookTime": 30,
    "servings": 4,
    "difficulty": "EASY",
    "isPublic": true,
    "ingredients": [
        "2 cups flour",
        "1 cup sugar",
        "3 eggs"
    ],
    "instructions": [
        "Mix dry ingredients",
        "Add wet ingredients",
        "Bake for 30 minutes"
    ]
}
```

**Post-response Script**:
```javascript
if (pm.response.code === 201) {
    const response = pm.response.json();
    pm.environment.set("recipeId", response.data.id);
}
```

### Test 10: Get All Recipes (Public)
**Purpose**: Retrieve all public recipes

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/recipes`
- **Query Parameters** (optional):
  - `page`: `1`
  - `limit`: `10`
  - `sortBy`: `createdAt`
  - `sortOrder`: `desc`
  - `search`: `test`
  - `difficulty`: `EASY`

### Test 11: Get Single Recipe
**Purpose**: Retrieve specific recipe by ID

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}`
- **Headers**: `Authorization: Bearer {{accessToken}}` (optional)

### Test 12: Update Recipe
**Purpose**: Update existing recipe

- **Method**: `PUT`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}`
- **Headers**: 
  - `Authorization: Bearer {{accessToken}}`
  - `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "title": "Updated Test Recipe",
    "description": "Updated description",
    "difficulty": "MEDIUM"
}
```

### Test 13: Delete Recipe
**Purpose**: Delete a recipe

- **Method**: `DELETE`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}`
- **Headers**: `Authorization: Bearer {{accessToken}}`

---

## Section 4: Recipe Interactions

### Test 14: Save Recipe
**Purpose**: Bookmark a recipe

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}/save`
- **Headers**: `Authorization: Bearer {{accessToken}}`

### Test 15: Unsave Recipe
**Purpose**: Remove bookmark from recipe

- **Method**: `DELETE`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}/save`
- **Headers**: `Authorization: Bearer {{accessToken}}`

### Test 16: Mark Recipe as Cooked
**Purpose**: Mark recipe as cooked with optional rating

- **Method**: `POST`
- **URL**: `{{baseURL}}/api/recipes/{{recipeId}}/cook`
- **Headers**: 
  - `Authorization: Bearer {{accessToken}}`
  - `Content-Type: application/json`
- **Body** (JSON):
```json
{
    "rating": 5,
    "notes": "Absolutely delicious!"
}
```

### Test 17: Get Saved Recipes
**Purpose**: Retrieve user's saved recipes

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/recipes/saved/list`
- **Headers**: `Authorization: Bearer {{accessToken}}`
- **Query Parameters** (optional):
  - `page`: `1`
  - `limit`: `10`

### Test 18: Get Cooked Recipes
**Purpose**: Retrieve user's cooked recipes

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/recipes/cooked/list`
- **Headers**: `Authorization: Bearer {{accessToken}}`
- **Query Parameters** (optional):
  - `page`: `1`
  - `limit`: `10`

---

## Section 5: Dashboard & User Stats

### Test 19: Get Dashboard
**Purpose**: Get dashboard data for authenticated user

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/dashboard`
- **Headers**: `Authorization: Bearer {{accessToken}}`
- **Query Parameters**: `userId`: `{{userId}}`

### Test 20: Get My Recipes
**Purpose**: Get recipes created by authenticated user

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/my-recipes`
- **Headers**: `Authorization: Bearer {{accessToken}}`
- **Query Parameters**: `userId`: `{{userId}}`

### Test 21: Get User Stats (Authenticated)
**Purpose**: Get stats for current user

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/users/stats`
- **Headers**: `Authorization: Bearer {{accessToken}}`

### Test 22: Get User Stats (By ID)
**Purpose**: Get public stats for specific user

- **Method**: `GET`
- **URL**: `{{baseURL}}/api/users/{{userId}}/stats`

---

## Section 6: Error Testing Scenarios

### Test 23: Invalid Login
- **Method**: `POST`
- **URL**: `{{baseURL}}/api/auth/login`
- **Body**: Invalid credentials
- **Expected**: 401 Unauthorized

### Test 24: Unauthorized Access
- **Method**: `GET`
- **URL**: `{{baseURL}}/api/auth/profile`
- **Headers**: No Authorization header
- **Expected**: 401 Unauthorized

### Test 25: Invalid Recipe ID
- **Method**: `GET`
- **URL**: `{{baseURL}}/api/recipes/999999`
- **Expected**: 404 Not Found

### Test 26: Invalid Data Validation
- **Method**: `POST`
- **URL**: `{{baseURL}}/api/recipes`
- **Headers**: `Authorization: Bearer {{accessToken}}`
- **Body**: Missing required fields
- **Expected**: 400 Bad Request

---

## Testing Flow Recommendations

### 1. Basic Flow
1. Health Check → Register → Login → Create Recipe → Get Recipes

### 2. Complete User Journey
1. Register → Login → Create Recipe → Save Someone's Recipe → Cook Recipe → View Dashboard

### 3. Authentication Flow
1. Register → Logout → Login → Refresh Token → Profile Operations

### 4. Recipe Management Flow
1. Create → Read → Update → Delete (CRUD operations)

---

## Tips for Effective Testing

1. **Run tests in sequence** - Many tests depend on previous ones
2. **Check response status codes** - Each test should verify expected status
3. **Validate response structure** - Ensure JSON structure matches expectations
4. **Test edge cases** - Try invalid inputs, missing fields, unauthorized access
5. **Use environment variables** - Keep your tests dynamic and reusable
6. **Save sample responses** - Use Postman's example feature for documentation

---

## Common Response Codes to Expect

- `200`: Success (GET, PUT)
- `201`: Created (POST)
- `400`: Bad Request (validation errors)
- `401`: Unauthorized (missing/invalid token)
- `403`: Forbidden (insufficient permissions)
- `404`: Not Found (resource doesn't exist)
- `409`: Conflict (duplicate data)
- `500`: Internal Server Error

---

This guide should help you thoroughly test your Recipe API using Postman. Run tests in the suggested order and use the environment variables to maintain state between requests.