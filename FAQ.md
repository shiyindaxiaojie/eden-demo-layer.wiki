# FAQ

**🌐 Language: English | [中文](FAQ-zh-CN)**

---

## Architecture Related

### Q: What's the difference between Layered Architecture and COLA?

| Aspect | Layered Architecture | COLA |
|--------|---------------------|------|
| Design Philosophy | Data-model oriented | Domain-model oriented |
| Complexity | Simple, easy to learn | Medium, requires DDD knowledge |
| Suitable Scenarios | Simple CRUD, rapid development | Complex business, long-term maintenance |
| Layer Count | 4-6 layers | 6 layers (Hexagonal) |
| Core Concept | Separation of concerns | Domain-driven design |

### Q: When should I use Layered Architecture?

Recommended scenarios:
- Business logic is relatively simple
- Team is familiar with traditional MVC pattern
- Project needs rapid development
- Maintenance cycle is short to medium

Not recommended:
- Complex business rules
- Frequent requirement changes
- Need for high testability
- Large team collaboration

### Q: What's the learning curve?

Very low. If you're familiar with Spring MVC, you can get started in 1-2 days.

---

## Layer Related

### Q: What's the difference between Service and Manager layers?

| Layer | Responsibility | Example |
|-------|----------------|---------|
| Service | Core business logic, transactions | User registration flow |
| Manager | Third-party integration, DAO composition, caching | RBAC permission aggregation |

```java
// Service: business logic
@Service
public class UserServiceImpl implements UserService {
    @Transactional
    public Result createUser(UserRequestDTO dto) {
        // Business validation
        // Call DAO to save
    }
}

// Manager: DAO composition
@Service
public class RbacManager {
    public List<PermissionDO> getUserPermissions(Long userId) {
        // Combine multiple DAOs
        List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
        return rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
    }
}
```

### Q: Can Web layer directly call DAO?

Not recommended. Follow the dependency chain:

```
Web → Service → Manager → DAO
```

Reasons:
1. Maintain clear layer boundaries
2. Business logic should be in Service layer
3. Easier to add cross-cutting concerns (transactions, caching)

### Q: When should I use Manager layer?

Use Manager when:
- Need to combine multiple DAO operations
- Need to integrate third-party services
- Need to add caching logic
- Need to reuse logic across multiple Services

---

## Code Related

### Q: How to convert between DTO and DO?

Use Convertor classes with MapStruct:

```java
@Mapper(componentModel = "spring")
public interface UserConvertor {
    UserDO toDataObject(UserRequestDTO dto);
    UserResponseDTO toResponse(UserDO dataObject);
    List<UserResponseDTO> toResponseList(List<UserDO> dataObjects);
}
```

### Q: How to handle parameter validation?

Use JSR-303 annotations in DTO:

```java
@Data
public class RoleRequestDTO {
    @NotBlank(message = "Role code cannot be empty")
    @Pattern(regexp = "^[A-Z][A-Z0-9_]{1,29}$")
    private String code;
    
    @NotBlank(message = "Role name cannot be empty")
    @Size(min = 2, max = 50)
    private String name;
}

// Controller
@PostMapping("/roles")
public Result createRole(@Valid @RequestBody RoleRequestDTO dto) {
    return roleService.createRole(dto);
}
```

### Q: How to handle business exceptions?

Use assertion utilities:

```java
// Check condition and throw exception
ClientAssert.notNull(user, "USER-001", "User not found");
ClientAssert.isTrue(user.getStatus() == 1, "USER-002", "User is disabled");
```

---

## Database Related

### Q: How to manage database schema changes?

Use Liquibase for version control:

```xml
<changeSet id="20240101-1" author="developer">
    <createTable tableName="demo_role">
        <column name="id" type="bigint" autoIncrement="true">
            <constraints primaryKey="true"/>
        </column>
        <column name="code" type="varchar(30)">
            <constraints nullable="false" unique="true"/>
        </column>
    </createTable>
</changeSet>
```

### Q: How to handle pagination?

Use MyBatis-Plus Page:

```java
// DAO
public Page<UserDO> findByPage(UserPageQuery query) {
    Page<UserDO> page = new Page<>(query.getPageIndex(), query.getPageSize());
    return userMapper.selectPage(page, buildQueryWrapper(query));
}

// Service
public PageResult<UserResponseDTO> listUserByPage(UserPageQuery query) {
    Page<UserDO> page = userDAO.findByPage(query);
    return PageResult.build(
        userConvertor.toResponseList(page.getRecords()),
        page.getTotal(),
        query.getPageSize()
    );
}
```

---

## Testing Related

### Q: How to write unit tests?

Use JUnit 5 + Mockito:

```java
@ExtendWith(MockitoExtension.class)
class RoleServiceImplTest {
    
    @Mock
    private RoleDAO roleDAO;
    
    @InjectMocks
    private RoleServiceImpl roleService;
    
    @Test
    void should_create_role_successfully() {
        // Given
        RoleRequestDTO dto = new RoleRequestDTO();
        dto.setCode("ADMIN");
        dto.setName("Administrator");
        
        when(roleDAO.findByCode("ADMIN")).thenReturn(null);
        when(roleDAO.save(any())).thenReturn(true);
        
        // When
        Result result = roleService.createRole(dto);
        
        // Then
        assertTrue(result.isSuccess());
        verify(roleDAO).save(any());
    }
}
```

### Q: How to write integration tests?

Use Spring Boot Test with H2:

```java
@SpringBootTest
@AutoConfigureMockMvc
class RoleControllerIntegrationTest {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    void should_create_role_via_api() throws Exception {
        mockMvc.perform(post("/api/roles")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"code\":\"ADMIN\",\"name\":\"Administrator\"}"))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.success").value(true));
    }
}
```

---

## Performance Related

### Q: Does layered architecture affect performance?

Minimal impact. Main overhead:
- Object conversion (DTO ↔ DO): microsecond level
- Layer calls: method call overhead is negligible

Real bottlenecks are in IO (database, network).

### Q: How to optimize query performance?

1. Use appropriate indexes
2. Avoid N+1 queries (use batch queries)
3. Add caching in Manager layer
4. Use pagination for large datasets

---

## Next Steps

- [[Why Layered Architecture|Why-Layered-Architecture]] - Understand the rationale
- [[Layered Architecture Overview|Layered-Architecture]] - Architecture details
- [[RBAC Implementation|RBAC-Implementation]] - Practical example
