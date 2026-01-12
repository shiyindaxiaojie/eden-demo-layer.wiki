# 为什么选择分层架构

**🌐 Language: [English](Why-Layered-Architecture) | 中文**

## 解决的问题

### 1. 代码组织

没有架构时，代码容易变成"大泥球"：

```java
// ❌ 没有架构：所有东西混在一起
@RestController
public class UserController {
    @Autowired
    private JdbcTemplate jdbcTemplate;
    
    @PostMapping("/users")
    public String createUser(@RequestBody Map<String, Object> params) {
        // 参数校验
        if (params.get("login") == null) {
            return "error";
        }
        // 业务逻辑
        String sql = "SELECT * FROM user WHERE login = ?";
        List<Map<String, Object>> users = jdbcTemplate.queryForList(sql, params.get("login"));
        if (!users.isEmpty()) {
            return "user exists";
        }
        // 数据持久化
        jdbcTemplate.update("INSERT INTO user (login, email) VALUES (?, ?)", 
            params.get("login"), params.get("email"));
        // 发送邮件
        sendEmail(params.get("email").toString());
        return "success";
    }
}
```

```java
// ✅ 使用分层架构：清晰分离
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
        // 只有业务逻辑
        UserDO existing = userDAO.findByLogin(dto.getLogin());
        ClientAssert.isNull(existing, "USER-001");
        userDAO.save(userConvertor.dtoToDataObject(dto));
        return Result.buildSuccess();
    }
}
```

### 2. 可维护性

| 问题 | 没有架构 | 使用分层架构 |
|------|----------|--------------|
| 查找代码 | 到处搜索 | 去特定层 |
| 修改逻辑 | 可能破坏其他部分 | 只修改相关层 |
| 添加功能 | 复制粘贴代码 | 扩展现有层 |
| 修复 Bug | 难以隔离 | 范围清晰 |

### 3. 团队协作

```
团队 A：Web 层（控制器）
团队 B：Service 层（业务逻辑）
团队 C：DAO 层（数据库）
```

每个团队可以独立工作，接口清晰。

### 4. 可测试性

```java
// 可以独立测试 Service 层
@Test
void should_create_user_when_login_not_exists() {
    // Mock DAO
    when(userDAO.findByLogin("test")).thenReturn(null);
    
    // 测试 Service
    Result result = userService.createUser(dto);
    
    // 验证
    assertEquals(true, result.isSuccess());
    verify(userDAO).save(any());
}
```

---

## 与其他架构对比

### vs. 无架构（单体）

| 方面 | 无架构 | 分层架构 |
|------|--------|----------|
| 初始速度 | 快 | 中等 |
| 长期维护 | 噩梦 | 可管理 |
| 代码复用 | 低 | 高 |
| 测试 | 困难 | 容易 |
| 团队扩展 | 困难 | 容易 |

### vs. COLA 架构

| 方面 | 分层架构 | COLA 架构 |
|------|----------|-----------|
| 复杂度 | 简单 | 复杂 |
| 学习曲线 | 低 | 中高 |
| 设计重点 | 数据模型 | 领域模型 |
| 业务逻辑 | Service 层 | Domain 层 |
| 适用场景 | CRUD 应用 | 复杂领域 |
| DDD 支持 | 否 | 是 |

### vs. 微服务

| 方面 | 分层架构 | 微服务 |
|------|----------|--------|
| 部署 | 单一单元 | 多个服务 |
| 复杂度 | 低 | 高 |
| 基础设施 | 简单 | 复杂（K8s 等） |
| 团队规模 | 小中型 | 大型 |
| 适用场景 | 单一应用 | 大型系统 |

---

## 何时选择分层架构

### ✅ 适合场景

1. **CRUD 密集型应用**
   - 管理后台
   - 内容管理系统
   - 简单业务应用

2. **小中型团队**
   - 2-10 名开发者
   - 职责划分清晰

3. **快速开发需求**
   - 原型
   - MVP
   - 时间敏感项目

4. **简单业务逻辑**
   - 直接的工作流
   - 少量业务规则
   - 数据中心型操作

### ❌ 考虑其他方案

1. **复杂业务领域**
   - 大量业务规则
   - 复杂状态转换
   - → 考虑 COLA/DDD

2. **大规模系统**
   - 多个团队
   - 高扩展性需求
   - → 考虑微服务

3. **事件驱动系统**
   - 实时处理
   - 复杂事件流
   - → 考虑事件溯源

---

## 阿里巴巴 Java 开发手册规范

分层架构遵循《阿里巴巴 Java 开发手册》的建议：

### 层级定义

| 层级 | 职责 | 阿里规范 |
|------|------|----------|
| Web | 请求处理 | Controller 层，参数校验 |
| Service | 业务逻辑 | 业务逻辑层 |
| Manager | 通用逻辑 | 通用业务处理层 |
| DAO | 数据访问 | 数据访问层 |

### Manager 层用途

根据阿里规范，Manager 层用于：

1. **第三方集成**
   - 外部 API 调用
   - SDK 封装

2. **通用逻辑抽取**
   - 共享业务逻辑
   - 跨服务操作

3. **DAO 组合**
   - 涉及多表的复杂查询
   - 数据聚合

4. **缓存管理**
   - 缓存读写逻辑
   - 缓存失效

---

## 迁移路径

### 从无架构到分层

```
步骤 1：抽取控制器（Web 层）
步骤 2：抽取业务逻辑（Service 层）
步骤 3：抽取数据访问（DAO 层）
步骤 4：抽取通用逻辑（Manager 层）
步骤 5：定义接口（API 层）
```

### 从分层到 COLA

如果业务变得复杂：

```
步骤 1：识别限界上下文
步骤 2：抽取领域实体
步骤 3：创建 Gateway 接口
步骤 4：实现 CQRS 模式
步骤 5：添加领域事件
```

---

## 下一步

- [[分层架构概述|Layered-Architecture-zh-CN]] - 架构详情
- [[项目结构|Project-Structure-zh-CN]] - 模块组织
- [[设计原则|Design-Principles-zh-CN]] - 阿里巴巴规范
