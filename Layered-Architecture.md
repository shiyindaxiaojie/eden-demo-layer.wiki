# Layered Architecture Overview

**🌐 Language: English | [中文](Layered-Architecture-zh-CN)**

## What is Layered Architecture

Layered Architecture is a classic software architecture pattern recommended by the *Alibaba Java Development Manual*. It organizes code by separating concerns into distinct layers, where each layer has specific responsibilities and dependencies flow from top to bottom.

| Characteristic | Description |
|----------------|-------------|
| Data-Model Oriented | Design starts from data model, not domain model |
| Top-Down Dependencies | Upper layers depend on lower layers |
| Simple and Intuitive | Easy to understand and implement |
| Suitable for CRUD | Ideal for data-centric applications |

## Core Principles

### 1. Separation of Concerns

Each layer has a single, well-defined responsibility:

```
HTTP Request → Web → Service → Manager → DAO → Database
                ↓
            API (DTO)
```

### 2. Top-Down Dependencies

Upper layers depend on lower layers, but lower layers should not depend on upper layers:

```java
// ✅ Correct: Service depends on DAO
@Service
public class UserServiceImpl implements UserService {
    private final UserDAO userDAO;  // Service → DAO
}

// ❌ Wrong: DAO depends on Service
@Repository
public class UserDAOImpl implements UserDAO {
    private final UserService userService;  // DAO → Service (violation!)
}
```

### 3. Layer Responsibilities

| Layer | Responsibility | Examples |
|-------|----------------|----------|
| Web | Request handling, parameter validation | Controllers |
| Service | Core business logic | Business services |
| Manager | Common logic, third-party integration | Cache, MQ, DAO composition |
| DAO | Data persistence | Database operations |
| API | Interface definitions | DTOs, Service interfaces |

---

## Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["External Clients"]
        direction LR
        HTTP["HTTP Client"]
        RPC_C["RPC Client"]
        MQ_C["MQ Consumer"]
        JOB["Job Scheduler"]
    end

    subgraph Web["Web Layer"]
        WL["eden-demo-layer-web<br/>Request handling, validation"]
    end

    subgraph Service["Service Layer"]
        SL["eden-demo-layer-service<br/>Core business logic"]
    end

    subgraph Manager["Manager Layer"]
        ML["eden-demo-layer-manager<br/>Common logic, third-party integration"]
    end

    subgraph DAO["DAO Layer"]
        DL["eden-demo-layer-dao<br/>Data persistence"]
    end

    subgraph API["API Layer"]
        AL["eden-demo-layer-api<br/>Interface definitions, DTOs"]
    end

    subgraph Storage["Data Storage"]
        direction LR
        MYSQL[("MySQL")]
        REDIS[("Redis")]
        ES[("Elasticsearch")]
    end

    HTTP --> Web
    RPC_C --> Service
    MQ_C --> Manager
    JOB --> Manager

    Web --> Service
    Service --> Manager
    Service --> DAO
    Manager --> DAO
    DAO --> Storage

    Service -.-> API
    Web -.-> API

    style WL fill:#87CEEB
    style SL fill:#90EE90
    style ML fill:#F0E68C
    style DL fill:#FFB6C1
    style AL fill:#DDA0DD
```

---

## Layer Details

### Web Layer

Handles incoming HTTP requests, performs parameter validation, and delegates to Service layer.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
    
    private final UserService userService;
    
    @PostMapping
    public Result createUser(@Valid @RequestBody UserRequestDTO dto) {
        return userService.createUser(dto);
    }
    
    @GetMapping("/{id}")
    public SingleResult<UserResponseDTO> getUserById(@PathVariable Long id) {
        return userService.getUserById(id);
    }
}
```

### Service Layer

Contains core business logic. This is where business rules are implemented.

```java
@Service
public class UserServiceImpl implements UserService {
    
    private final UserDAO userDAO;
    private final UserConvertor userConvertor;
    
    @Override
    public Result createUser(UserRequestDTO dto) {
        // Business validation
        UserDO existingUser = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existingUser, "USER-001", "Login already exists");
        
        // Create and save
        UserDO userDO = userConvertor.dtoToDataObject(dto);
        userDAO.save(userDO);
        
        return Result.buildSuccess();
    }
}
```

### Manager Layer

Handles common business logic, third-party integrations, and DAO composition.

```java
@Service
public class RbacManager {
    
    private final UserRoleDAO userRoleDAO;
    private final RolePermissionDAO rolePermissionDAO;
    private final PermissionDAO permissionDAO;
    
    // Compose multiple DAOs for complex queries
    public List<PermissionDO> getUserPermissions(Long userId) {
        List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
        if (roleIds.isEmpty()) {
            return Collections.emptyList();
        }
        List<Long> permissionIds = rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
        return permissionDAO.findByIds(permissionIds);
    }
}
```

### DAO Layer

Handles data persistence operations.

```java
@Repository
public class UserDAOImpl implements UserDAO {
    
    private final UserMapper userMapper;
    
    @Override
    public UserDO findById(Long id) {
        return userMapper.selectById(id);
    }
    
    @Override
    public boolean save(UserDO dataObject) {
        return userMapper.insert(dataObject) > 0;
    }
}
```

### API Layer

Defines service interfaces and DTOs for external consumption.

```java
// Service interface
public interface UserService {
    Result createUser(UserRequestDTO dto);
    SingleResult<UserResponseDTO> getUserById(Long id);
}

// DTO
@Data
public class UserRequestDTO implements Serializable {
    @NotBlank(message = "Login cannot be empty")
    private String login;
    
    @Email(message = "Invalid email format")
    private String email;
}
```

---

## Comparison with COLA

| Aspect | Layered Architecture | COLA Architecture |
|--------|---------------------|-------------------|
| Design Focus | Data-model oriented | Domain-model oriented |
| Complexity | Simple | Complex |
| Learning Curve | Low | Medium-High |
| Business Logic | Service layer | Domain layer |
| Data Access | DAO directly | Gateway (anti-corruption layer) |
| Suitable For | CRUD applications | Complex business domains |

---

## When to Use

**✅ Recommended for:**
- Simple CRUD applications
- Data-centric systems
- Small to medium projects
- Teams new to architecture patterns
- Rapid prototyping

**❌ Consider COLA for:**
- Complex business domains
- Long-term maintained systems
- Large teams
- Systems requiring high extensibility

---

## Next Steps

- [[Project Structure|Project-Structure]] - Module details
- [[Design Principles|Design-Principles]] - Alibaba guidelines
- [[RBAC Implementation|RBAC-Implementation]] - Practical example
