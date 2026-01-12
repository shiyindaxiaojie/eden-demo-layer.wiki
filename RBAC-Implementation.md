# RBAC Implementation

**🌐 Language: English | [中文](RBAC-Implementation-zh-CN)**

This document describes the Role-Based Access Control (RBAC) implementation in eden-demo-layer, following the Alibaba Java Development Manual layered architecture.

---

## Overview

RBAC is a classic access control model that manages user permissions through roles. This project implements a complete RBAC system including:

- User Management (with status control)
- Role Management
- Permission Management
- Menu Management
- Association Management (User-Role, Role-Permission, Role-Menu)

## Architecture

```mermaid
flowchart TB
    subgraph Web["Web Layer"]
        UC[UserController]
        RC[RoleController]
        PC[PermissionController]
        MC[MenuController]
    end

    subgraph Service["Service Layer"]
        US[UserServiceImpl]
        RS[RoleServiceImpl]
        PS[PermissionServiceImpl]
        MS[MenuServiceImpl]
    end

    subgraph Manager["Manager Layer"]
        RM[RbacManager]
    end

    subgraph DAO["DAO Layer"]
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

## Data Model

### Entity Relationship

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

### Database Tables

| Table | Description |
|-------|-------------|
| demo_user | User information |
| demo_role | Role definitions |
| demo_permission | Permission definitions |
| demo_menu | Menu structure |
| demo_user_role | User-Role associations |
| demo_role_permission | Role-Permission associations |
| demo_role_menu | Role-Menu associations |

## API Reference

### Role Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/roles | Create role |
| PUT | /api/roles/{id} | Update role |
| DELETE | /api/roles/{id} | Delete role |
| GET | /api/roles/{id} | Get role by ID |
| GET | /api/roles | List roles (paginated) |
| PUT | /api/roles/{id}/enable | Enable role |
| PUT | /api/roles/{id}/disable | Disable role |
| PUT | /api/roles/{id}/permissions | Assign permissions |
| GET | /api/roles/{id}/permissions | Get role permissions |
| PUT | /api/roles/{id}/menus | Assign menus |
| GET | /api/roles/{id}/menus | Get role menus |

### Permission Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/permissions | Create permission |
| PUT | /api/permissions/{id} | Update permission |
| DELETE | /api/permissions/{id} | Delete permission |
| GET | /api/permissions/{id} | Get permission by ID |
| GET | /api/permissions | List permissions (paginated) |
| GET | /api/permissions/tree | Get permission tree |

### Menu Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/menus | Create menu |
| PUT | /api/menus/{id} | Update menu |
| DELETE | /api/menus/{id} | Delete menu |
| GET | /api/menus/{id} | Get menu by ID |
| GET | /api/menus/tree | Get menu tree |
| PUT | /api/menus/{id}/show | Show menu |
| PUT | /api/menus/{id}/hide | Hide menu |

### User RBAC Extensions

| Method | Endpoint | Description |
|--------|----------|-------------|
| PUT | /api/users/{id}/activate | Activate user |
| PUT | /api/users/{id}/lock | Lock user |
| PUT | /api/users/{id}/unlock | Unlock user |
| PUT | /api/users/{id}/disable | Disable user |
| PUT | /api/users/{id}/roles | Assign roles |
| GET | /api/users/{id}/roles | Get user roles |
| GET | /api/users/{id}/permissions | Get user permissions |
| GET | /api/users/{id}/menus | Get user menus |

## Code Examples

### Creating a Role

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
    // Check code uniqueness
    RoleDO existing = roleDAO.findByCode(dto.getCode());
    ClientAssert.isNull(existing, "ROLE-001", "Role code already exists");
    
    // Convert and save
    RoleDO roleDO = roleConvertor.toDataObject(dto);
    roleDO.setStatus(1);
    roleDO.setCreatedDate(LocalDateTime.now());
    roleDAO.save(roleDO);
    
    return Result.buildSuccess();
}
```

### Assigning Permissions to Role

```java
// Service
@Override
@Transactional
public Result assignPermissions(Long roleId, List<Long> permissionIds) {
    // Verify role exists
    RoleDO role = roleDAO.findById(roleId);
    ClientAssert.notNull(role, "ROLE-002", "Role not found");
    
    // Delegate to Manager
    rbacManager.assignPermissionsToRole(roleId, permissionIds);
    
    return Result.buildSuccess();
}

// Manager
public boolean assignPermissionsToRole(Long roleId, List<Long> permissionIds) {
    // Clear existing associations
    rolePermissionDAO.deleteByRoleId(roleId);
    
    // Create new associations
    if (CollectionUtils.isNotEmpty(permissionIds)) {
        rolePermissionDAO.saveAll(roleId, permissionIds);
    }
    return true;
}
```

### Getting User Permissions (Aggregated)

```java
// Manager
public List<PermissionDO> getUserPermissions(Long userId) {
    // Get user's roles
    List<Long> roleIds = userRoleDAO.findRoleIdsByUserId(userId);
    if (CollectionUtils.isEmpty(roleIds)) {
        return Collections.emptyList();
    }
    
    // Get permissions from all roles (deduplicated)
    List<Long> permissionIds = rolePermissionDAO.findPermissionIdsByRoleIds(roleIds);
    if (CollectionUtils.isEmpty(permissionIds)) {
        return Collections.emptyList();
    }
    
    return permissionDAO.findByIds(permissionIds.stream().distinct().collect(Collectors.toList()));
}
```

## Layer Responsibilities

| Layer | Responsibility | Example |
|-------|----------------|---------|
| Web | Request routing, parameter validation | `@Valid @RequestBody` |
| Service | Business logic, transactions | Role code uniqueness check |
| Manager | Cross-DAO operations, caching | Permission aggregation |
| DAO | Database operations | MyBatis mapper calls |

## Best Practices

1. **Cascade Deletion**: When deleting a role, also delete all associations
2. **Code Uniqueness**: Role and permission codes must be unique
3. **Tree Structure**: Menus and permissions support parent-child hierarchy
4. **Status Management**: Roles and menus support enable/disable status
5. **Permission Aggregation**: User permissions are aggregated from all assigned roles

## Next Steps

- [[Layered Architecture Overview|Layered-Architecture]] - Understand the architecture
- [[Project Structure|Project-Structure]] - Module details
- [[FAQ|FAQ]] - Common questions
