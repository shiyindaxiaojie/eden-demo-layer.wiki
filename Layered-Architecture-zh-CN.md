# 分层架构概述

**🌐 Language: [English](Layered-Architecture) | 中文**

## 什么是分层架构

分层架构是《阿里巴巴 Java 开发手册》推荐的经典软件架构模式。它通过将代码按职责分离到不同的层次来组织代码，每一层都有特定的职责，依赖关系从上到下流动。

| 特点 | 说明 |
|------|------|
| 数据模型导向 | 从数据模型开始设计，而非领域模型 |
| 自上而下依赖 | 上层依赖下层 |
| 简单直观 | 易于理解和实现 |
| 适合 CRUD | 适用于数据中心型应用 |

## 核心原则

### 1. 关注点分离

每一层都有单一、明确的职责：

```
HTTP 请求 → Web → Service → Manager → DAO → 数据库
              ↓
           API (DTO)
```

### 2. 自上而下依赖

上层依赖下层，但下层不应该依赖上层：

```java
// ✅ 正确：Service 依赖 DAO
@Service
public class UserServiceImpl implements UserService {
    private final UserDAO userDAO;  // Service → DAO
}

// ❌ 错误：DAO 依赖 Service
@Repository
public class UserDAOImpl implements UserDAO {
    private final UserService userService;  // DAO → Service（违规！）
}
```

### 3. 层级职责

| 层级 | 职责 | 示例 |
|------|------|------|
| Web | 请求处理、参数校验 | 控制器 |
| Service | 核心业务逻辑 | 业务服务 |
| Manager | 通用逻辑、第三方集成 | 缓存、MQ、DAO 组合 |
| DAO | 数据持久化 | 数据库操作 |
| API | 接口定义 | DTO、Service 接口 |

---

## 架构图

```mermaid
flowchart TB
    subgraph Clients["外部客户端"]
        direction LR
        HTTP["HTTP 客户端"]
        RPC_C["RPC 客户端"]
        MQ_C["MQ 消费者"]
        JOB["定时任务"]
    end

    subgraph Web["Web 层"]
        WL["eden-demo-layer-web<br/>请求处理、参数校验"]
    end

    subgraph Service["Service 层"]
        SL["eden-demo-layer-service<br/>核心业务逻辑"]
    end

    subgraph Manager["Manager 层"]
        ML["eden-demo-layer-manager<br/>通用逻辑、第三方集成"]
    end

    subgraph DAO["DAO 层"]
        DL["eden-demo-layer-dao<br/>数据持久化"]
    end

    subgraph API["API 层"]
        AL["eden-demo-layer-api<br/>接口定义、DTO"]
    end

    subgraph Storage["数据存储"]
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

## 层级详解

### Web 层

处理传入的 HTTP 请求，执行参数校验，并委托给 Service 层。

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

### Service 层

包含核心业务逻辑。这是实现业务规则的地方。

```java
@Service
public class UserServiceImpl implements UserService {
    
    private final UserDAO userDAO;
    private final UserConvertor userConvertor;
    
    @Override
    public Result createUser(UserRequestDTO dto) {
        // 业务校验
        UserDO existingUser = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existingUser, "USER-001", "登录名已存在");
        
        // 创建并保存
        UserDO userDO = userConvertor.dtoToDataObject(dto);
        userDAO.save(userDO);
        
        return Result.buildSuccess();
    }
}
```

### Manager 层

处理通用业务逻辑、第三方集成和 DAO 组合。

```java
@Service
public class RbacManager {
    
    private final UserRoleDAO userRoleDAO;
    private final RolePermissionDAO rolePermissionDAO;
    private final PermissionDAO permissionDAO;
    
    // 组合多个 DAO 进行复杂查询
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

### DAO 层

处理数据持久化操作。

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

### API 层

定义服务接口和 DTO，供外部消费。

```java
// 服务接口
public interface UserService {
    Result createUser(UserRequestDTO dto);
    SingleResult<UserResponseDTO> getUserById(Long id);
}

// DTO
@Data
public class UserRequestDTO implements Serializable {
    @NotBlank(message = "登录名不能为空")
    private String login;
    
    @Email(message = "邮箱格式不正确")
    private String email;
}
```

---

## 与 COLA 架构对比

| 方面 | 分层架构 | COLA 架构 |
|------|----------|-----------|
| 设计重点 | 数据模型导向 | 领域模型导向 |
| 复杂度 | 简单 | 复杂 |
| 学习曲线 | 低 | 中高 |
| 业务逻辑 | Service 层 | Domain 层 |
| 数据访问 | 直接 DAO | Gateway（防腐层） |
| 适用场景 | CRUD 应用 | 复杂业务领域 |

---

## 适用场景

**✅ 推荐使用：**
- 简单的 CRUD 应用
- 数据中心型系统
- 中小型项目
- 刚接触架构模式的团队
- 快速原型开发

**❌ 考虑使用 COLA：**
- 复杂业务领域
- 长期维护的系统
- 大型团队
- 需要高扩展性的系统

---

## 下一步

- [[项目结构|Project-Structure-zh-CN]] - 模块详情
- [[设计原则|Design-Principles-zh-CN]] - 阿里巴巴规范
- [[RBAC 实现|RBAC-Implementation-zh-CN]] - 实践示例
