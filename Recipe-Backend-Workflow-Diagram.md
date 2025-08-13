```mermaid
graph TD
    %% Client Request Entry Point
    Client[Client Request] --> Server[Express Server]
    
    %% Middleware Layer
    Server --> CORS[CORS Middleware]
    CORS --> JSON[JSON Parser Middleware]
    JSON --> Router[Route Matching]
    
    %% Route Classification
    Router --> AuthRoute{Auth Route?}
    Router --> RecipeRoute{Recipe Route?}
    Router --> DashboardRoute{Dashboard Route?}
    Router --> UserRoute{User Route?}
    
    %% Authentication Flow
    AuthRoute -->|Yes| AuthController[Auth Controller]
    AuthController --> RegLogin{Register/Login?}
    RegLogin -->|Register| ValidateReg[Validate Registration Data]
    RegLogin -->|Login| ValidateLogin[Validate Login Credentials]
    ValidateReg --> HashPass[Hash Password with bcrypt]
    ValidateLogin --> CheckCreds[Check Credentials vs DB]
    HashPass --> CreateUser[Create User in DB]
    CheckCreds --> GenTokens[Generate JWT Token Pair]
    CreateUser --> GenTokens
    GenTokens --> AuthSuccess[Return Success + Tokens]
    
    %% Recipe Flow - Public Access
    RecipeRoute -->|Yes| AuthMiddleware{Auth Required?}
    AuthMiddleware -->|Optional Auth| OptionalAuth[Optional Auth Middleware]
    AuthMiddleware -->|Required Auth| RequiredAuth[Authenticate Token Middleware]
    
    OptionalAuth --> ValidateToken{Token Present?}
    ValidateToken -->|Yes| VerifyJWT[Verify JWT Token]
    ValidateToken -->|No| PublicAccess[Set user = null]
    VerifyJWT --> AttachUser[Attach User to Request]
    PublicAccess --> RecipeController[Recipe Controller]
    AttachUser --> RecipeController
    
    %% Required Auth Flow
    RequiredAuth --> CheckToken{Token Present?}
    CheckToken -->|No| Auth401[Return 401 Unauthorized]
    CheckToken -->|Yes| VerifyRequired[Verify JWT Token]
    VerifyRequired -->|Invalid| Auth401
    VerifyRequired -->|Valid| AttachUserReq[Attach User to Request]
    AttachUserReq --> RecipeController
    
    %% Recipe Operations
    RecipeController --> RecipeOp{Operation Type?}
    RecipeOp -->|GET All| FilterQuery[Build Filters from Query]
    RecipeOp -->|GET One| ValidateID[Validate Recipe ID]
    RecipeOp -->|CREATE| ValidateRecipe[Validate Recipe Data]
    RecipeOp -->|UPDATE| CheckOwnership[Check Recipe Ownership]
    RecipeOp -->|DELETE| CheckOwnership
    RecipeOp -->|SAVE| CheckRecipeAccess[Check Recipe Access]
    RecipeOp -->|COOK| CheckRecipeAccess
    
    FilterQuery --> QueryDB[Query Database with Prisma]
    ValidateID --> QueryDB
    ValidateRecipe --> CreateInDB[Create Recipe in DB]
    CheckOwnership --> UpdateDB[Update/Delete in DB]
    CheckRecipeAccess --> InteractionDB[Create Interaction Record]
    
    QueryDB --> FormatResponse[Format Response Data]
    CreateInDB --> FormatResponse
    UpdateDB --> FormatResponse
    InteractionDB --> FormatResponse
    
    %% Dashboard Flow
    DashboardRoute -->|Yes| DashAuth[Authenticate Token]
    DashAuth --> DashController[Dashboard Controller]
    DashController --> StatsQuery[Query User Stats]
    StatsQuery --> RecentActivity[Query Recent Activity]
    RecentActivity --> DashResponse[Format Dashboard Response]
    
    %% User Stats Flow  
    UserRoute -->|Yes| UserAuth[Authenticate Token]
    UserAuth --> UserController[User Controller]
    UserController --> UserStats[Query User Statistics]
    UserStats --> UserResponse[Format User Response]
    
    %% Database Operations
    QueryDB --> Prisma[Prisma ORM]
    CreateInDB --> Prisma
    UpdateDB --> Prisma
    InteractionDB --> Prisma
    StatsQuery --> Prisma
    RecentActivity --> Prisma
    UserStats --> Prisma
    
    Prisma --> PostgreSQL[(PostgreSQL Database)]
    
    %% Response Formatting
    FormatResponse --> SuccessHelper[Success Response Helper]
    DashResponse --> SuccessHelper
    UserResponse --> SuccessHelper
    AuthSuccess --> SuccessHelper
    
    SuccessHelper --> FinalResponse[Final JSON Response]
    
    %% Error Handling
    Auth401 --> ErrorHandler[Error Handler Middleware]
    Prisma -->|Database Error| ErrorHandler
    ValidateReg -->|Validation Error| ErrorHandler
    ValidateLogin -->|Invalid Creds| ErrorHandler
    ValidateRecipe -->|Invalid Data| ErrorHandler
    CheckOwnership -->|Access Denied| ErrorHandler
    
    ErrorHandler --> ErrorResponse[Format Error Response]
    ErrorResponse --> FinalResponse
    
    %% Final Response
    FinalResponse --> Client
    
    %% Styling
    classDef middleware fill:#e1f5fe
    classDef controller fill:#f3e5f5
    classDef database fill:#e8f5e8
    classDef error fill:#ffebee
    classDef success fill:#e8f5e8
    
    class CORS,JSON,OptionalAuth,RequiredAuth,AuthMiddleware middleware
    class AuthController,RecipeController,DashController,UserController controller
    class Prisma,PostgreSQL database
    class ErrorHandler,ErrorResponse error
    class SuccessHelper,FinalResponse success
```