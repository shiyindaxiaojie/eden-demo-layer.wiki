# 设计原则

**🌐 Language: [English](Design-Principles) | 中文**

本文档描述分层架构遵循的设计原则，基于《阿里巴巴 Java 开发手册》。

---

## 阿里巴巴分层架构规范

### 层级定义

根据《阿里巴巴 Java 开发手册》：

| 层级 | 中文名称 | 职责 |
|------|----------|------|
| Web | 开放接口层 | 请求处理、参数校验 |
| Service | 业务逻辑层 | 核心业务逻辑 |
| Manager | 通用业务处理层 | 通用逻辑、第三方集成 |
| DAO | 数据持久层 | 数据访问 |

### Manager 层规范

Manager 层是区别于简单三层架构的关键：

```java
// Manager 层职责：

// 1. 第三方服务封装
@Service
public class SmsManager {
    public void sendSms(String phone, String content) {
        // 封装第三方短信 SDK
    }
}

// 2. 通用逻辑抽取
@Service
public class RbacManager {
    public List<PermissionDO> getUserPermissions(Long userId) {
        // 涉及多个 DAO 的复杂查询
        List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
        List<Long> permissionIds = rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
        return permissionDAO.findByIds(permissionIds);
    }
}

// 3. 缓存管理
@Service
public class UserCacheManager {
    public UserDO getUser(Long id) {
        // 先查缓存，再查数据库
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

## 单一职责原则

每一层都有单一、明确的职责：

```java
// ❌ 违反 SRP：Controller 做太多事
@RestController
public class UserController {
    @PostMapping("/users")
    public Result createUser(@RequestBody UserRequestDTO dto) {
        // 参数校验
        if (dto.getLogin() == null) { ... }
        // 业务逻辑
        if (userDAO.findByLogin(dto.getLogin()) != null) { ... }
        // 数据持久化
        userDAO.save(userConvertor.dtoToDataObject(dto));
        // 发送通知
        emailService.sendWelcomeEmail(dto.getEmail());
        return Result.buildSuccess();
    }
}

// ✅ 遵循 SRP：每层只有一个职责
@RestController
public class UserController {
    @PostMapping("/users")
    public Result createUser(@Valid @RequestBody UserRequestDTO dto) {
        return userService.createUser(dto);  // 只做委托
    }
}

@Service
public class UserServiceImpl implements UserService {
    @Override
    public Result createUser(UserRequestDTO dto) {
        // 只有业务逻辑
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, "USER-001");
        userDAO.save(userConvertor.dtoToDataObject(dto));
        return Result.buildSuccess();
    }
}
```

---

## 依赖方向

依赖从上到下流动：

```mermaid
flowchart TB
    WEB["Web 层"]
    SERVICE["Service 层"]
    MANAGER["Manager 层"]
    DAO["DAO 层"]
    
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
// ✅ 正确：上层依赖下层
@Service
public class UserServiceImpl implements UserService {
    private final UserDAO userDAO;        // Service → DAO ✓
    private final RbacManager rbacManager; // Service → Manager ✓
}

// ❌ 错误：下层依赖上层
@Repository
public class UserDAOImpl implements UserDAO {
    private final UserService userService;  // DAO → Service ✗
}
```

---

## 面向接口编程

在 API 层定义接口，在 Service 层实现：

```java
// API 层：接口定义
public interface UserService {
    Result createUser(UserRequestDTO dto);
    SingleResult<UserResponseDTO> getUserById(Long id);
}

// Service 层：实现
@Service
public class UserServiceImpl implements UserService {
    @Override
    public Result createUser(UserRequestDTO dto) {
        // 实现
    }
}

// 好处：
// 1. RPC 消费者只需要 API jar
// 2. 便于测试时 mock
// 3. 清晰的契约定义
```

---

## DTO 设计规范

### 请求 DTO

```java
@Data
public class UserRequestDTO implements Serializable {
    
    @NotBlank(message = "登录名不能为空")
    @Size(min = 3, max = 20, message = "登录名长度 3-20")
    private String login;
    
    @NotBlank(message = "邮箱不能为空")
    @Email(message = "邮箱格式不正确")
    private String email;
    
    @NotBlank(message = "密码不能为空")
    @Size(min = 6, max = 20, message = "密码长度 6-20")
    private String password;
}
```

### 响应 DTO

```java
@Data
public class UserResponseDTO implements Serializable {
    
    private Long id;
    private String login;
    private String email;
    private Integer status;
    private LocalDateTime createdDate;
    
    // 永远不要暴露敏感数据如密码
}
```

### 查询 DTO

```java
@Data
public class UserPageQuery extends PageQuery {
    
    private String login;      // 可选过滤条件
    private String email;      // 可选过滤条件
    private Integer status;    // 可选过滤条件
}
```

---

## 数据对象（DO）设计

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

## 对象转换

使用 MapStruct 进行 DTO ↔ DO 转换：

```java
@Mapper(componentModel = "spring",
    nullValueCheckStrategy = NullValueCheckStrategy.ALWAYS,
    nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
public interface UserConvertor {
    
    // DTO → DO
    UserDO dtoToDataObject(UserRequestDTO dto);
    
    // DO → DTO
    UserResponseDTO dataObjectToVO(UserDO dataObject);
    
    // 列表转换
    List<UserResponseDTO> dataObjectListToVOList(List<UserDO> dataObjects);
    
    // 从 DTO 更新 DO
    void updateDataObjectFromDTO(UserRequestDTO dto, @MappingTarget UserDO dataObject);
}
```

---

## 错误处理

### 错误码规范

```java
// 格式：模块-编码
public interface UserErrorCode {
    String USER_NOT_FOUND = "USER-404";
    String USER_LOGIN_EXISTS = "USER-001";
    String USER_EMAIL_EXISTS = "USER-002";
    String USER_LOCKED = "USER-003";
}
```

### 业务断言

```java
@Service
public class UserServiceImpl implements UserService {
    
    @Override
    public Result createUser(UserRequestDTO dto) {
        // 使用 ClientAssert 进行业务校验
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, UserErrorCode.USER_LOGIN_EXISTS, 
            "登录名已存在");
        
        // 继续创建...
    }
    
    @Override
    public SingleResult<UserResponseDTO> getUserById(Long id) {
        UserDO user = userDAO.findById(id);
        ClientAssert.notNull(user, UserErrorCode.USER_NOT_FOUND, 
            "用户不存在");
        
        return SingleResult.build(userConvertor.dataObjectToVO(user));
    }
}
```

---

## 事务管理

```java
@Service
public class RoleServiceImpl implements RoleService {
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public Result removeRole(Long id) {
        // 所有操作在一个事务中
        rbacManager.deleteRoleRelations(id);  // 删除关联
        roleDAO.deleteById(id);                // 删除角色
        return Result.buildSuccess();
    }
}
```

---

## 下一步

- [[分层架构概述|Layered-Architecture-zh-CN]] - 架构详情
- [[项目结构|Project-Structure-zh-CN]] - 模块组织
- [[RBAC 实现|RBAC-Implementation-zh-CN]] - 实践示例
