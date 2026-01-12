# Project Structure

**🌐 Language: English | [中文](Project-Structure-zh-CN)**

## Module Overview

```
eden-demo-layer/
├── eden-demo-layer-api           # API layer (external interface definitions)
├── eden-demo-layer-dao           # DAO layer (data persistence)
├── eden-demo-layer-manager       # Manager layer (common logic, third-party integration)
├── eden-demo-layer-service       # Service layer (core business logic)
├── eden-demo-layer-web           # Web layer (request handling)
├── eden-demo-layer-start         # Startup module (configuration & bootstrap)
├── docker/                       # Docker configuration
├── helm/                         # Kubernetes Helm Charts
└── docs/                         # Documentation
    ├── zh-CN/                    # Chinese documentation
    └── en/                       # English documentation
```

## Module Responsibilities

### eden-demo-layer-api (API Layer)

**Interface definitions** provided externally, referenced by consumers as JAR packages.

```
api/
├── dto/              # Data transfer objects
│   ├── UserRequestDTO.java
│   ├── UserResponseDTO.java
│   ├── UserPageQuery.java
│   ├── RoleRequestDTO.java
│   ├── PermissionRequestDTO.java
│   └── MenuTreeDTO.java
├── UserService.java      # User service interface
├── RoleService.java      # Role service interface
├── PermissionService.java # Permission service interface
└── MenuService.java      # Menu service interface
```

**Responsibilities**:
- Define service interface contracts
- Define DTO data structures
- Referenced by RPC consumers (Dubbo)

### eden-demo-layer-web (Web Layer)

Handles incoming **HTTP requests**, performs parameter validation, and delegates to Service layer.

```
web/
├── constant/         # Constants
│   └── API.java      # API path constants
├── UserController.java
├── RoleController.java
├── PermissionController.java
└── MenuController.java
```

**Responsibilities**:
- Receive HTTP requests
- Parameter validation (@Valid)
- Call Service layer
- Response result packaging

### eden-demo-layer-service (Service Layer)

Contains **core business logic** implementation.

```
service/
├── constant/         # Constants
│   └── RPC.java      # RPC constants
├── converter/        # Object converters
│   ├── UserConvertor.java
│   ├── RoleConvertor.java
│   ├── PermissionConvertor.java
│   └── MenuConvertor.java
├── impl/             # Service implementations
│   ├── UserServiceImpl.java
│   ├── RoleServiceImpl.java
│   ├── PermissionServiceImpl.java
│   └── MenuServiceImpl.java
└── rpc/              # RPC providers (Dubbo)
    ├── UserProvider.java
    ├── RoleProvider.java
    ├── PermissionProvider.java
    └── MenuProvider.java
```

**Responsibilities**:
- Implement business logic
- Transaction management
- DTO and DO conversion
- Call Manager layer or DAO layer

### eden-demo-layer-manager (Manager Layer)

Handles **common business logic**, third-party integrations, and DAO composition.

```
manager/
├── dao/              # DAO composition
│   └── RbacManager.java  # RBAC relationship management
├── mq/               # Message queue
│   └── UserConsumer.java
├── job/              # Scheduled tasks
│   └── UserJobHandler.java
└── cache/            # Cache management
```

**Responsibilities**:
- Compose multiple DAOs for complex queries
- Third-party service integration
- Cache management
- Message queue handling
- Scheduled task processing

### eden-demo-layer-dao (DAO Layer)

Handles **data persistence** operations.

```
dao/
├── database/
│   ├── dataobject/   # Data objects (DO)
│   │   ├── UserDO.java
│   │   ├── RoleDO.java
│   │   ├── PermissionDO.java
│   │   ├── MenuDO.java
│   │   ├── UserRoleDO.java
│   │   ├── RolePermissionDO.java
│   │   └── RoleMenuDO.java
│   └── mapper/       # MyBatis Mappers
│       ├── UserMapper.java
│       ├── RoleMapper.java
│       ├── PermissionMapper.java
│       ├── MenuMapper.java
│       ├── UserRoleMapper.java
│       ├── RolePermissionMapper.java
│       └── RoleMenuMapper.java
├── impl/             # DAO implementations
│   ├── UserDAOImpl.java
│   ├── RoleDAOImpl.java
│   ├── PermissionDAOImpl.java
│   ├── MenuDAOImpl.java
│   ├── UserRoleDAOImpl.java
│   ├── RolePermissionDAOImpl.java
│   └── RoleMenuDAOImpl.java
├── UserDAO.java          # DAO interfaces
├── RoleDAO.java
├── PermissionDAO.java
├── MenuDAO.java
├── UserRoleDAO.java
├── RolePermissionDAO.java
└── RoleMenuDAO.java
```

**Responsibilities**:
- Define DAO interfaces
- Implement data access logic
- MyBatis Mapper definitions
- Data object (DO) definitions

### eden-demo-layer-start (Startup Module)

Application **startup entry point**, unified configuration management.

```
start/
├── src/main/java/
│   └── LayerApplication.java  # Startup class
└── src/main/resources/
    ├── config/
    │   ├── application.yml       # Main configuration
    │   ├── application-dev.yml   # Development environment
    │   ├── application-test.yml  # Test environment
    │   └── application-prod.yml  # Production environment
    ├── db/
    │   └── changelog/            # Liquibase changelogs
    └── mapper/                   # MyBatis XML mappers
```

## Dependency Relationships

```mermaid
flowchart TB
    START["eden-demo-layer-start<br/>(Startup Entry)"]
    WEB["eden-demo-layer-web<br/>(Web Layer)"]
    SERVICE["eden-demo-layer-service<br/>(Service Layer)"]
    MANAGER["eden-demo-layer-manager<br/>(Manager Layer)"]
    DAO["eden-demo-layer-dao<br/>(DAO Layer)"]
    API["eden-demo-layer-api<br/>(API Layer)"]

    START --> WEB
    START --> SERVICE
    WEB --> SERVICE
    WEB --> API
    SERVICE --> MANAGER
    SERVICE --> DAO
    SERVICE --> API
    MANAGER --> DAO
    DAO --> API

    style START fill:#87CEEB
    style WEB fill:#87CEEB
    style SERVICE fill:#90EE90
    style MANAGER fill:#F0E68C
    style DAO fill:#FFB6C1
    style API fill:#DDA0DD
```

**Key Dependency Principles**:
- Web layer depends on Service layer
- Service layer depends on Manager layer and DAO layer
- Manager layer depends on DAO layer
- All layers can depend on API layer (for DTOs)

## Data Flow

### HTTP Request Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant W as Web Layer
    participant S as Service Layer
    participant M as Manager Layer
    participant D as DAO Layer
    participant DB as Database

    C->>W: HTTP Request
    W->>W: Parameter Validation
    W->>S: Call Service
    S->>S: Business Logic
    
    alt Simple Query
        S->>D: Query Data
        D->>DB: SQL Query
        DB-->>D: Result
        D-->>S: DO
    else Complex Query
        S->>M: Compose Query
        M->>D: Multiple DAO Calls
        D->>DB: SQL Queries
        DB-->>D: Results
        D-->>M: DOs
        M-->>S: Aggregated Result
    end
    
    S->>S: Convert to DTO
    S-->>W: DTO
    W-->>C: HTTP Response
```

### RPC Request Flow

```mermaid
sequenceDiagram
    participant C as RPC Client
    participant P as RPC Provider
    participant S as Service Layer
    participant D as DAO Layer
    participant DB as Database

    C->>P: RPC Call
    P->>S: Delegate to Service
    S->>D: Data Access
    D->>DB: SQL Query
    DB-->>D: Result
    D-->>S: DO
    S->>S: Convert to DTO
    S-->>P: DTO
    P-->>C: RPC Response
```

## Package Naming Convention

| Layer | Package |
|-------|---------|
| API | `org.ylzl.eden.demo.api` |
| Web | `org.ylzl.eden.demo.web` |
| Service | `org.ylzl.eden.demo.service` |
| Manager | `org.ylzl.eden.demo.manager` |
| DAO | `org.ylzl.eden.demo.dao` |

## Next Steps

- [[Layered Architecture Overview|Layered-Architecture]] - Architecture principles
- [[RBAC Implementation|RBAC-Implementation]] - Practical example
- [[Design Principles|Design-Principles]] - Alibaba guidelines
