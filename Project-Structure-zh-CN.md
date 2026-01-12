# 项目结构

**🌐 Language: [English](Project-Structure) | 中文**

## 模块概览

```
eden-demo-layer/
├── eden-demo-layer-api           # API 层（对外接口定义）
├── eden-demo-layer-dao           # DAO 层（数据持久化）
├── eden-demo-layer-manager       # Manager 层（通用逻辑、第三方集成）
├── eden-demo-layer-service       # Service 层（核心业务逻辑）
├── eden-demo-layer-web           # Web 层（请求处理）
├── eden-demo-layer-start         # 启动模块（配置与引导）
├── docker/                       # Docker 配置
├── helm/                         # Kubernetes Helm Charts
└── docs/                         # 文档
    ├── zh-CN/                    # 中文文档
    └── en/                       # 英文文档
```

## 模块职责

### eden-demo-layer-api（API 层）

对外提供的**接口定义**，以 JAR 包形式供消费方引用。

```
api/
├── dto/              # 数据传输对象
│   ├── UserRequestDTO.java
│   ├── UserResponseDTO.java
│   ├── UserPageQuery.java
│   ├── RoleRequestDTO.java
│   ├── PermissionRequestDTO.java
│   └── MenuTreeDTO.java
├── UserService.java      # 用户服务接口
├── RoleService.java      # 角色服务接口
├── PermissionService.java # 权限服务接口
└── MenuService.java      # 菜单服务接口
```

**职责**：
- 定义服务接口契约
- 定义 DTO 数据结构
- 供 RPC 消费方引用（Dubbo）

### eden-demo-layer-web（Web 层）

处理传入的 **HTTP 请求**，执行参数校验，并委托给 Service 层。

```
web/
├── constant/         # 常量
│   └── API.java      # API 路径常量
├── UserController.java
├── RoleController.java
├── PermissionController.java
└── MenuController.java
```

**职责**：
- 接收 HTTP 请求
- 参数校验（@Valid）
- 调用 Service 层
- 响应结果封装

### eden-demo-layer-service（Service 层）

包含**核心业务逻辑**实现。

```
service/
├── constant/         # 常量
│   └── RPC.java      # RPC 常量
├── converter/        # 对象转换器
│   ├── UserConvertor.java
│   ├── RoleConvertor.java
│   ├── PermissionConvertor.java
│   └── MenuConvertor.java
├── impl/             # 服务实现
│   ├── UserServiceImpl.java
│   ├── RoleServiceImpl.java
│   ├── PermissionServiceImpl.java
│   └── MenuServiceImpl.java
└── rpc/              # RPC 提供者（Dubbo）
    ├── UserProvider.java
    ├── RoleProvider.java
    ├── PermissionProvider.java
    └── MenuProvider.java
```

**职责**：
- 实现业务逻辑
- 事务管理
- DTO 和 DO 转换
- 调用 Manager 层或 DAO 层

### eden-demo-layer-manager（Manager 层）

处理**通用业务逻辑**、第三方集成和 DAO 组合。

```
manager/
├── dao/              # DAO 组合
│   └── RbacManager.java  # RBAC 关系管理
├── mq/               # 消息队列
│   └── UserConsumer.java
├── job/              # 定时任务
│   └── UserJobHandler.java
└── cache/            # 缓存管理
```

**职责**：
- 组合多个 DAO 进行复杂查询
- 第三方服务集成
- 缓存管理
- 消息队列处理
- 定时任务处理

### eden-demo-layer-dao（DAO 层）

处理**数据持久化**操作。

```
dao/
├── database/
│   ├── dataobject/   # 数据对象（DO）
│   │   ├── UserDO.java
│   │   ├── RoleDO.java
│   │   ├── PermissionDO.java
│   │   ├── MenuDO.java
│   │   ├── UserRoleDO.java
│   │   ├── RolePermissionDO.java
│   │   └── RoleMenuDO.java
│   └── mapper/       # MyBatis Mapper
│       ├── UserMapper.java
│       ├── RoleMapper.java
│       ├── PermissionMapper.java
│       ├── MenuMapper.java
│       ├── UserRoleMapper.java
│       ├── RolePermissionMapper.java
│       └── RoleMenuMapper.java
├── impl/             # DAO 实现
│   ├── UserDAOImpl.java
│   ├── RoleDAOImpl.java
│   ├── PermissionDAOImpl.java
│   ├── MenuDAOImpl.java
│   ├── UserRoleDAOImpl.java
│   ├── RolePermissionDAOImpl.java
│   └── RoleMenuDAOImpl.java
├── UserDAO.java          # DAO 接口
├── RoleDAO.java
├── PermissionDAO.java
├── MenuDAO.java
├── UserRoleDAO.java
├── RolePermissionDAO.java
└── RoleMenuDAO.java
```

**职责**：
- 定义 DAO 接口
- 实现数据访问逻辑
- MyBatis Mapper 定义
- 数据对象（DO）定义

### eden-demo-layer-start（启动模块）

应用**启动入口**，统一管理配置。

```
start/
├── src/main/java/
│   └── LayerApplication.java  # 启动类
└── src/main/resources/
    ├── config/
    │   ├── application.yml       # 主配置
    │   ├── application-dev.yml   # 开发环境
    │   ├── application-test.yml  # 测试环境
    │   └── application-prod.yml  # 生产环境
    ├── db/
    │   └── changelog/            # Liquibase 变更日志
    └── mapper/                   # MyBatis XML 映射文件
```

## 依赖关系

```mermaid
flowchart TB
    START["eden-demo-layer-start<br/>(启动入口)"]
    WEB["eden-demo-layer-web<br/>(Web 层)"]
    SERVICE["eden-demo-layer-service<br/>(Service 层)"]
    MANAGER["eden-demo-layer-manager<br/>(Manager 层)"]
    DAO["eden-demo-layer-dao<br/>(DAO 层)"]
    API["eden-demo-layer-api<br/>(API 层)"]

    START --> WEB
    START --> SERVICE
    WEB --> SERVICE
    WEB --> API
    SERVICE --> MANAGER
    SERVICE --> DAO
    SERVICE --> API
    MANAGER --> DAO
    DAO --> API

    style START fill:#87CEEB
    style WEB fill:#87CEEB
    style SERVICE fill:#90EE90
    style MANAGER fill:#F0E68C
    style DAO fill:#FFB6C1
    style API fill:#DDA0DD
```

**关键依赖原则**：
- Web 层依赖 Service 层
- Service 层依赖 Manager 层和 DAO 层
- Manager 层依赖 DAO 层
- 所有层都可以依赖 API 层（用于 DTO）

## 数据流

### HTTP 请求流程

```mermaid
sequenceDiagram
    participant C as 客户端
    participant W as Web 层
    participant S as Service 层
    participant M as Manager 层
    participant D as DAO 层
    participant DB as 数据库

    C->>W: HTTP 请求
    W->>W: 参数校验
    W->>S: 调用 Service
    S->>S: 业务逻辑
    
    alt 简单查询
        S->>D: 查询数据
        D->>DB: SQL 查询
        DB-->>D: 结果
        D-->>S: DO
    else 复杂查询
        S->>M: 组合查询
        M->>D: 多个 DAO 调用
        D->>DB: SQL 查询
        DB-->>D: 结果
        D-->>M: DO
        M-->>S: 聚合结果
    end
    
    S->>S: 转换为 DTO
    S-->>W: DTO
    W-->>C: HTTP 响应
```

### RPC 请求流程

```mermaid
sequenceDiagram
    participant C as RPC 客户端
    participant P as RPC 提供者
    participant S as Service 层
    participant D as DAO 层
    participant DB as 数据库

    C->>P: RPC 调用
    P->>S: 委托给 Service
    S->>D: 数据访问
    D->>DB: SQL 查询
    DB-->>D: 结果
    D-->>S: DO
    S->>S: 转换为 DTO
    S-->>P: DTO
    P-->>C: RPC 响应
```

## 包命名规范

| 层级 | 包名 |
|------|------|
| API | `org.ylzl.eden.demo.api` |
| Web | `org.ylzl.eden.demo.web` |
| Service | `org.ylzl.eden.demo.service` |
| Manager | `org.ylzl.eden.demo.manager` |
| DAO | `org.ylzl.eden.demo.dao` |

## 下一步

- [[分层架构概述|Layered-Architecture-zh-CN]] - 架构原则
- [[RBAC 实现|RBAC-Implementation-zh-CN]] - 实践示例
- [[设计原则|Design-Principles-zh-CN]] - 阿里巴巴规范
