# 常见问题

**🌐 Language: [English](FAQ) | 中文**

---

## 架构相关

### Q: 分层架构和 COLA 有什么区别？

| 方面 | 分层架构 | COLA |
|------|----------|------|
| 设计理念 | 面向数据模型 | 面向领域模型 |
| 复杂度 | 简单，易学 | 中等，需要 DDD 知识 |
| 适用场景 | 简单 CRUD，快速开发 | 复杂业务，长期维护 |
| 层数 | 4-6 层 | 6 层（六边形） |
| 核心概念 | 关注点分离 | 领域驱动设计 |

### Q: 什么时候应该使用分层架构？

推荐场景：
- 业务逻辑相对简单
- 团队熟悉传统 MVC 模式
- 项目需要快速开发
- 维护周期短到中等

不推荐：
- 复杂业务规则
- 需求频繁变更
- 需要高可测试性
- 大型团队协作

### Q: 学习曲线如何？

非常低。如果熟悉 Spring MVC，1-2 天即可上手。

---

## 分层相关

### Q: Service 层和 Manager 层有什么区别？

| 层级 | 职责 | 示例 |
|------|------|------|
| Service | 核心业务逻辑、事务 | 用户注册流程 |
| Manager | 第三方集成、DAO 组合、缓存 | RBAC 权限聚合 |

```java
// Service：业务逻辑
@Service
public class UserServiceImpl implements UserService {
    @Transactional
    public Result createUser(UserRequestDTO dto) {
        // 业务校验
        // 调用 DAO 保存
    }
}

// Manager：DAO 组合
@Service
public class RbacManager {
    public List<PermissionDO> getUserPermissions(Long userId) {
        // 组合多个 DAO
        List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
        return rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
    }
}
```

### Q: Web 层可以直接调用 DAO 吗？

不推荐。遵循依赖链：

```
Web → Service → Manager → DAO
```

原因：
1. 保持清晰的层级边界
2. 业务逻辑应该在 Service 层
3. 更容易添加横切关注点（事务、缓存）

### Q: 什么时候应该使用 Manager 层？

使用 Manager 的场景：
- 需要组合多个 DAO 操作
- 需要集成第三方服务
- 需要添加缓存逻辑
- 需要在多个 Service 间复用逻辑

---

## 代码相关

### Q: 如何在 DTO 和 DO 之间转换？

使用 MapStruct 的 Convertor 类：

```java
@Mapper(componentModel = "spring")
public interface UserConvertor {
    UserDO toDataObject(UserRequestDTO dto);
    UserResponseDTO toResponse(UserDO dataObject);
    List<UserResponseDTO> toResponseList(List<UserDO> dataObjects);
}
```

### Q: 如何处理参数校验？

在 DTO 中使用 JSR-303 注解：

```java
@Data
public class RoleRequestDTO {
    @NotBlank(message = "角色编码不能为空")
    @Pattern(regexp = "^[A-Z][A-Z0-9_]{1,29}$")
    private String code;
    
    @NotBlank(message = "角色名称不能为空")
    @Size(min = 2, max = 50)
    private String name;
}

// Controller
@PostMapping("/roles")
public Result createRole(@Valid @RequestBody RoleRequestDTO dto) {
    return roleService.createRole(dto);
}
```

### Q: 如何处理业务异常？

使用断言工具：

```java
// 检查条件并抛出异常
ClientAssert.notNull(user, "USER-001", "用户不存在");
ClientAssert.isTrue(user.getStatus() == 1, "USER-002", "用户已禁用");
```

---

## 数据库相关

### Q: 如何管理数据库 Schema 变更？

使用 Liquibase 进行版本控制：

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

### Q: 如何处理分页？

使用 MyBatis-Plus Page：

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

## 测试相关

### Q: 如何编写单元测试？

使用 JUnit 5 + Mockito：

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
        dto.setName("管理员");
        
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

---

## 性能相关

### Q: 分层架构会影响性能吗？

影响很小。主要开销：
- 对象转换（DTO ↔ DO）：微秒级
- 分层调用：方法调用开销可忽略

真正的瓶颈在 IO（数据库、网络）。

### Q: 如何优化查询性能？

1. 使用适当的索引
2. 避免 N+1 查询（使用批量查询）
3. 在 Manager 层添加缓存
4. 大数据集使用分页

---

## 下一步

- [[为什么选择分层架构|Why-Layered-Architecture-zh-CN]] - 理解设计理念
- [[分层架构概述|Layered-Architecture-zh-CN]] - 架构详情
- [[RBAC 实现指南|RBAC-Implementation-zh-CN]] - 实践示例
