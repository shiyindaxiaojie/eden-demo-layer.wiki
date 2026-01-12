# Design Principles

**🌐 Language: English | [中文](Design-Principles-zh-CN)**

This document describes the design principles followed in the layered architecture, based on the *Alibaba Java Development Manual*.

---

## Alibaba Layered Architecture Guidelines

### Layer Definitions

According to the Alibaba Java Development Manual:

| Layer | Chinese Name | Responsibility |
|-------|--------------|----------------|
| Web | 开放接口层 | Request handling, parameter validation |
| Service | 业务逻辑层 | Core business logic |
| Manager | 通用业务处理层 | Common logic, third-party integration |
| DAO | 数据持久层 | Data access |

### Manager Layer Guidelines

The Manager layer is a key differentiator from simple three-tier architecture:

```java
// Manager layer responsibilities:

// 1. Third-party service encapsulation
@Service
public class SmsManager {
    public void sendSms(String phone, String content) {
        // Encapsulate third-party SMS SDK
    }
}

// 2. Common logic extraction
@Service
public class RbacManager {
    public List<PermissionDO> getUserPermissions(Long userId) {
        // Complex query involving multiple DAOs
        List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
        List<Long> permissionIds = rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
        return permissionDAO.findByIds(permissionIds);
    }
}

// 3. Cache management
@Service
public class UserCacheManager {
    public UserDO getUser(Long id) {
        // Check cache first, then database
        UserDO user = redisTemplate.opsForValue().get("user:" + id);
        if (user == null) {
            user = userDAO.findById(id);
            redisTemplate.opsForValue().set("user:" + id, user);
        }
        return user;
    }
}
```

---

## Single Responsibility Principle

Each layer has a single, well-defined responsibility:

```java
// ❌ Violates SRP: Controller does too much
@RestController
public class UserController {
    @PostMapping("/users")
    public Result createUser(@RequestBody UserRequestDTO dto) {
        // Parameter validation
        if (dto.getLogin() == null) { ... }
        // Business logic
        if (userDAO.findByLogin(dto.getLogin()) != null) { ... }
        // Data persistence
        userDAO.save(userConvertor.dtoToDataObject(dto));
        // Send notification
        emailService.sendWelcomeEmail(dto.getEmail());
        return Result.buildSuccess();
    }
}

// ✅ Follows SRP: each layer has one responsibility
@RestController
public class UserController {
    @PostMapping("/users")
    public Result createUser(@Valid @RequestBody UserRequestDTO dto) {
        return userService.createUser(dto);  // Only delegates
    }
}

@Service
public class UserServiceImpl implements UserService {
    @Override
    public Result createUser(UserRequestDTO dto) {
        // Only business logic
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, "USER-001");
        userDAO.save(userConvertor.dtoToDataObject(dto));
        return Result.buildSuccess();
    }
}
```

---

## Dependency Direction

Dependencies flow from top to bottom:

```mermaid
flowchart TB
    WEB["Web Layer"]
    SERVICE["Service Layer"]
    MANAGER["Manager Layer"]
    DAO["DAO Layer"]
    
    WEB --> SERVICE
    SERVICE --> MANAGER
    SERVICE --> DAO
    MANAGER --> DAO
    
    style WEB fill:#87CEEB
    style SERVICE fill:#90EE90
    style MANAGER fill:#F0E68C
    style DAO fill:#FFB6C1
```

```java
// ✅ Correct: upper layer depends on lower layer
@Service
public class UserServiceImpl implements UserService {
    private final UserDAO userDAO;        // Service → DAO ✓
    private final RbacManager rbacManager; // Service → Manager ✓
}

// ❌ Wrong: lower layer depends on upper layer
@Repository
public class UserDAOImpl implements UserDAO {
    private final UserService userService;  // DAO → Service ✗
}
```

---

## Interface-Oriented Programming

Define interfaces in API layer, implement in Service layer:

```java
// API layer: interface definition
public interface UserService {
    Result createUser(UserRequestDTO dto);
    SingleResult<UserResponseDTO> getUserById(Long id);
}

// Service layer: implementation
@Service
public class UserServiceImpl implements UserService {
    @Override
    public Result createUser(UserRequestDTO dto) {
        // Implementation
    }
}

// Benefits:
// 1. RPC consumers only need API jar
// 2. Easy to mock for testing
// 3. Clear contract definition
```

---

## DTO Design Guidelines

### Request DTO

```java
@Data
public class UserRequestDTO implements Serializable {
    
    @NotBlank(message = "Login cannot be empty")
    @Size(min = 3, max = 20, message = "Login must be 3-20 characters")
    private String login;
    
    @NotBlank(message = "Email cannot be empty")
    @Email(message = "Invalid email format")
    private String email;
    
    @NotBlank(message = "Password cannot be empty")
    @Size(min = 6, max = 20, message = "Password must be 6-20 characters")
    private String password;
}
```

### Response DTO

```java
@Data
public class UserResponseDTO implements Serializable {
    
    private Long id;
    private String login;
    private String email;
    private Integer status;
    private LocalDateTime createdDate;
    
    // Never expose sensitive data like password
}
```

### Query DTO

```java
@Data
public class UserPageQuery extends PageQuery {
    
    private String login;      // Optional filter
    private String email;      // Optional filter
    private Integer status;    // Optional filter
}
```

---

## Data Object (DO) Design

```java
@Data
@TableName("demo_user")
public class UserDO implements Serializable {
    
    @TableId(type = IdType.AUTO)
    private Long id;
    
    private String login;
    private String email;
    private String password;
    private Integer status;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdDate;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime lastModifiedDate;
}
```

---

## Object Conversion

Use MapStruct for DTO ↔ DO conversion:

```java
@Mapper(componentModel = "spring",
    nullValueCheckStrategy = NullValueCheckStrategy.ALWAYS,
    nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
public interface UserConvertor {
    
    // DTO → DO
    UserDO dtoToDataObject(UserRequestDTO dto);
    
    // DO → DTO
    UserResponseDTO dataObjectToVO(UserDO dataObject);
    
    // List conversion
    List<UserResponseDTO> dataObjectListToVOList(List<UserDO> dataObjects);
    
    // Update DO from DTO
    void updateDataObjectFromDTO(UserRequestDTO dto, @MappingTarget UserDO dataObject);
}
```

---

## Error Handling

### Error Code Convention

```java
// Format: MODULE-CODE
public interface UserErrorCode {
    String USER_NOT_FOUND = "USER-404";
    String USER_LOGIN_EXISTS = "USER-001";
    String USER_EMAIL_EXISTS = "USER-002";
    String USER_LOCKED = "USER-003";
}
```

### Business Assertion

```java
@Service
public class UserServiceImpl implements UserService {
    
    @Override
    public Result createUser(UserRequestDTO dto) {
        // Use ClientAssert for business validation
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, UserErrorCode.USER_LOGIN_EXISTS, 
            "Login already exists");
        
        // Continue with creation...
    }
    
    @Override
    public SingleResult<UserResponseDTO> getUserById(Long id) {
        UserDO user = userDAO.findById(id);
        ClientAssert.notNull(user, UserErrorCode.USER_NOT_FOUND, 
            "User not found");
        
        return SingleResult.build(userConvertor.dataObjectToVO(user));
    }
}
```

---

## Transaction Management

```java
@Service
public class RoleServiceImpl implements RoleService {
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public Result removeRole(Long id) {
        // All operations in one transaction
        rbacManager.deleteRoleRelations(id);  // Delete relations
        roleDAO.deleteById(id);                // Delete role
        return Result.buildSuccess();
    }
}
```

---

## Next Steps

- [[Layered Architecture Overview|Layered-Architecture]] - Architecture details
- [[Project Structure|Project-Structure]] - Module organization
- [[RBAC Implementation|RBAC-Implementation]] - Practical example
