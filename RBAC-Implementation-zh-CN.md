# RBAC 实现指南

**🌐 Language: [English](RBAC-Implementation) | 中文**

本文档描述 eden-demo-layer 项目中基于角色的访问控制（RBAC）实现，遵循阿里巴巴 Java 开发手册的分层架构规范。

---

## 概述

RBAC 是一种经典的访问控制模型，通过角色来管理用户权限。本项目实现了完整的 RBAC 系统，包括：

- 用户管理（含状态控制）
- 角色管理
- 权限管理
- 菜单管理
- 关联管理（用户-角色、角色-权限、角色-菜单）

## 架构设计

```mermaid
flowchart TB
    subgraph Web["Web 层"]
        UC[UserController]
        RC[RoleController]
        PC[PermissionController]
        MC[MenuController]
    end

    subgraph Service["Service 层"]
        US[UserServiceImpl]
        RS[RoleServiceImpl]
        PS[PermissionServiceImpl]
        MS[MenuServiceImpl]
    end

    subgraph Manager["Manager 层"]
        RM[RbacManager]
    end

    subgraph DAO["DAO 层"]
        UD[UserDAO]
        RD[RoleDAO]
        PD[PermissionDAO]
        MD[MenuDAO]
        URD[UserRoleDAO]
        RPD[RolePermissionDAO]
        RMD[RoleMenuDAO]
    end

    UC --> US
    RC --> RS
    PC --> PS
    MC --> MS

    US --> RM
    RS --> RM
    PS --> RM
    MS --> RM

    US --> UD
    RS --> RD
    PS --> PD
    MS --> MD

    RM --> URD
    RM --> RPD
    RM --> RMD
```

## 数据模型

### 实体关系

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : has
    ROLE ||--o{ ROLE_PERMISSION : has
    PERMISSION ||--o{ ROLE_PERMISSION : has
    ROLE ||--o{ ROLE_MENU : has
    MENU ||--o{ ROLE_MENU : has
    MENU ||--o{ MENU : parent

    USER {
        bigint id PK
        string login
        string email
        string password
        int status
    }
    
    ROLE {
        bigint id PK
        string code UK
        string name
        int status
        int sort
    }
    
    PERMISSION {
        bigint id PK
        string code UK
        string name
        int type
        bigint parent_id
    }
    
    MENU {
        bigint id PK
        string name
        string path
        string icon
        bigint parent_id
        int status
    }
```

### 数据库表

| 表名 | 说明 |
|------|------|
| demo_user | 用户信息 |
| demo_role | 角色定义 |
| demo_permission | 权限定义 |
| demo_menu | 菜单结构 |
| demo_user_role | 用户-角色关联 |
| demo_role_permission | 角色-权限关联 |
| demo_role_menu | 角色-菜单关联 |

## API 接口

### 角色管理

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/roles | 创建角色 |
| PUT | /api/roles/{id} | 更新角色 |
| DELETE | /api/roles/{id} | 删除角色 |
| GET | /api/roles/{id} | 获取角色详情 |
| GET | /api/roles | 分页查询角色 |
| PUT | /api/roles/{id}/enable | 启用角色 |
| PUT | /api/roles/{id}/disable | 禁用角色 |
| PUT | /api/roles/{id}/permissions | 分配权限 |
| GET | /api/roles/{id}/permissions | 获取角色权限 |
| PUT | /api/roles/{id}/menus | 分配菜单 |
| GET | /api/roles/{id}/menus | 获取角色菜单 |

### 权限管理

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/permissions | 创建权限 |
| PUT | /api/permissions/{id} | 更新权限 |
| DELETE | /api/permissions/{id} | 删除权限 |
| GET | /api/permissions/{id} | 获取权限详情 |
| GET | /api/permissions | 分页查询权限 |
| GET | /api/permissions/tree | 获取权限树 |

### 菜单管理

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/menus | 创建菜单 |
| PUT | /api/menus/{id} | 更新菜单 |
| DELETE | /api/menus/{id} | 删除菜单 |
| GET | /api/menus/{id} | 获取菜单详情 |
| GET | /api/menus/tree | 获取菜单树 |
| PUT | /api/menus/{id}/show | 显示菜单 |
| PUT | /api/menus/{id}/hide | 隐藏菜单 |

### 用户 RBAC 扩展

| 方法 | 路径 | 说明 |
|------|------|------|
| PUT | /api/users/{id}/activate | 激活用户 |
| PUT | /api/users/{id}/lock | 锁定用户 |
| PUT | /api/users/{id}/unlock | 解锁用户 |
| PUT | /api/users/{id}/disable | 禁用用户 |
| PUT | /api/users/{id}/roles | 分配角色 |
| GET | /api/users/{id}/roles | 获取用户角色 |
| GET | /api/users/{id}/permissions | 获取用户权限 |
| GET | /api/users/{id}/menus | 获取用户菜单 |

## 代码示例

### 创建角色

```java
// Controller
@PostMapping("/roles")
public Result createRole(@Valid @RequestBody RoleRequestDTO dto) {
    return roleService.createRole(dto);
}

// Service
@Override
@Transactional
public Result createRole(RoleRequestDTO dto) {
    // 检查编码唯一性
    RoleDO existing = roleDAO.findByCode(dto.getCode());
    ClientAssert.isNull(existing, "ROLE-001", "角色编码已存在");
    
    // 转换并保存
    RoleDO roleDO = roleConvertor.toDataObject(dto);
    roleDO.setStatus(1);
    roleDO.setCreatedDate(LocalDateTime.now());
    roleDAO.save(roleDO);
    
    return Result.buildSuccess();
}
```

### 为角色分配权限

```java
// Service
@Override
@Transactional
public Result assignPermissions(Long roleId, List<Long> permissionIds) {
    // 验证角色存在
    RoleDO role = roleDAO.findById(roleId);
    ClientAssert.notNull(role, "ROLE-002", "角色不存在");
    
    // 委托给 Manager
    rbacManager.assignPermissionsToRole(roleId, permissionIds);
    
    return Result.buildSuccess();
}

// Manager
public boolean assignPermissionsToRole(Long roleId, List<Long> permissionIds) {
    // 清除现有关联
    rolePermissionDAO.deleteByRoleId(roleId);
    
    // 创建新关联
    if (CollectionUtils.isNotEmpty(permissionIds)) {
        rolePermissionDAO.saveAll(roleId, permissionIds);
    }
    return true;
}
```

### 获取用户权限（聚合）

```java
// Manager
public List<PermissionDO> getUserPermissions(Long userId) {
    // 获取用户的角色
    List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
    if (CollectionUtils.isEmpty(roleIds)) {
        return Collections.emptyList();
    }
    
    // 获取所有角色的权限（去重）
    List<Long> permissionIds = rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
    if (CollectionUtils.isEmpty(permissionIds)) {
        return Collections.emptyList();
    }
    
    return permissionDAO.findByIds(permissionIds.stream().distinct().collect(Collectors.toList()));
}
```

## 分层职责

| 层级 | 职责 | 示例 |
|------|------|------|
| Web | 请求路由、参数校验 | `@Valid @RequestBody` |
| Service | 业务逻辑、事务管理 | 角色编码唯一性检查 |
| Manager | 跨 DAO 操作、缓存 | 权限聚合 |
| DAO | 数据库操作 | MyBatis Mapper 调用 |

## 最佳实践

1. **级联删除**：删除角色时同时删除所有关联关系
2. **编码唯一**：角色和权限编码必须唯一
3. **树形结构**：菜单和权限支持父子层级
4. **状态管理**：角色和菜单支持启用/禁用状态
5. **权限聚合**：用户权限从所有分配的角色聚合而来

## 下一步

- [[分层架构概述|Layered-Architecture-zh-CN]] - 理解架构设计
- [[项目结构|Project-Structure-zh-CN]] - 模块详情
- [[常见问题|FAQ-zh-CN]] - 常见问题解答
