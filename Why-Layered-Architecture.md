# Why Layered Architecture

**🌐 Language: English | [中文](Why-Layered-Architecture-zh-CN)**

## Problems Solved

### 1. Code Organization

Without architecture, code tends to become a "big ball of mud":

```java
// ❌ Without architecture: everything mixed together
@RestController
public class UserController {
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @PostMapping("/users")
    public String createUser(@RequestBody Map<String, Object> params) {
        // Parameter validation
        if (params.get("login") == null) {
            return "error";
        }
        // Business logic
        String sql = "SELECT * FROM user WHERE login = ?";
        List<Map<String, Object>> users = jdbcTemplate.queryForList(sql, params.get("login"));
        if (!users.isEmpty()) {
            return "user exists";
        }
        // Data persistence
        jdbcTemplate.update("INSERT INTO user (login, email) VALUES (?, ?)", 
            params.get("login"), params.get("email"));
        // Send email
        sendEmail(params.get("email").toString());
        return "success";
    }
}
```

```java
// ✅ With layered architecture: clear separation
@RestController
public class UserController {
    private final UserService userService;
    
    @PostMapping("/users")
    public Result createUser(@Valid @RequestBody UserRequestDTO dto) {
        return userService.createUser(dto);
    }
}

@Service
public class UserServiceImpl implements UserService {
    private final UserDAO userDAO;
    
    @Override
    public Result createUser(UserRequestDTO dto) {
        // Business logic only
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, "USER-001");
        userDAO.save(userConvertor.dtoToDataObject(dto));
        return Result.buildSuccess();
    }
}
```

### 2. Maintainability

| Problem | Without Architecture | With Layered Architecture |
|---------|---------------------|---------------------------|
| Find code | Search everywhere | Go to specific layer |
| Change logic | Risk breaking other parts | Change only relevant layer |
| Add feature | Copy-paste code | Extend existing layer |
| Fix bug | Hard to isolate | Clear scope |

### 3. Team Collaboration

```
Team A: Web layer (Controllers)
Team B: Service layer (Business logic)
Team C: DAO layer (Database)
```

Each team can work independently with clear interfaces.

### 4. Testability

```java
// Easy to test Service layer independently
@Test
void should_create_user_when_login_not_exists() {
    // Mock DAO
    when(userDAO.findByLogin("test")).thenReturn(null);
    
    // Test Service
    Result result = userService.createUser(dto);
    
    // Verify
    assertEquals(true, result.isSuccess());
    verify(userDAO).save(any());
}
```

---

## Comparison with Other Architectures

### vs. No Architecture (Monolithic)

| Aspect | No Architecture | Layered Architecture |
|--------|-----------------|---------------------|
| Initial Speed | Fast | Medium |
| Long-term Maintenance | Nightmare | Manageable |
| Code Reuse | Low | High |
| Testing | Difficult | Easy |
| Team Scaling | Hard | Easy |

### vs. COLA Architecture

| Aspect | Layered Architecture | COLA Architecture |
|--------|---------------------|-------------------|
| Complexity | Simple | Complex |
| Learning Curve | Low | Medium-High |
| Design Focus | Data-model | Domain-model |
| Business Logic | Service layer | Domain layer |
| Suitable For | CRUD apps | Complex domains |
| DDD Support | No | Yes |

### vs. Microservices

| Aspect | Layered Architecture | Microservices |
|--------|---------------------|---------------|
| Deployment | Single unit | Multiple services |
| Complexity | Low | High |
| Infrastructure | Simple | Complex (K8s, etc.) |
| Team Size | Small-Medium | Large |
| Suitable For | Single application | Large systems |

---

## When to Choose Layered Architecture

### ✅ Good Fit

1. **CRUD-heavy applications**
   - Admin panels
   - Content management systems
   - Simple business applications

2. **Small to medium teams**
   - 2-10 developers
   - Clear responsibility division

3. **Rapid development needs**
   - Prototypes
   - MVPs
   - Time-sensitive projects

4. **Simple business logic**
   - Straightforward workflows
   - Few business rules
   - Data-centric operations

### ❌ Consider Alternatives

1. **Complex business domains**
   - Many business rules
   - Complex state transitions
   - → Consider COLA/DDD

2. **Large-scale systems**
   - Multiple teams
   - High scalability needs
   - → Consider Microservices

3. **Event-driven systems**
   - Real-time processing
   - Complex event flows
   - → Consider Event Sourcing

---

## Alibaba Java Development Manual Guidelines

The layered architecture follows the *Alibaba Java Development Manual* recommendations:

### Layer Definitions

| Layer | Responsibility | Alibaba Guideline |
|-------|----------------|-------------------|
| Web | Request handling | Controller layer, parameter validation |
| Service | Business logic | Business logic layer |
| Manager | Common logic | General business processing layer |
| DAO | Data access | Data access layer |

### Manager Layer Purpose

According to Alibaba guidelines, Manager layer is for:

1. **Third-party integration**
   - External API calls
   - SDK encapsulation

2. **Common logic extraction**
   - Shared business logic
   - Cross-service operations

3. **DAO composition**
   - Complex queries involving multiple tables
   - Data aggregation

4. **Cache management**
   - Cache read/write logic
   - Cache invalidation

---

## Migration Path

### From No Architecture to Layered

```
Step 1: Extract Controllers (Web layer)
Step 2: Extract Business Logic (Service layer)
Step 3: Extract Data Access (DAO layer)
Step 4: Extract Common Logic (Manager layer)
Step 5: Define Interfaces (API layer)
```

### From Layered to COLA

If your business grows complex:

```
Step 1: Identify bounded contexts
Step 2: Extract domain entities
Step 3: Create Gateway interfaces
Step 4: Implement CQRS pattern
Step 5: Add domain events
```

---

## Next Steps

- [[Layered Architecture Overview|Layered-Architecture]] - Architecture details
- [[Project Structure|Project-Structure]] - Module organization
- [[Design Principles|Design-Principles]] - Alibaba guidelines
