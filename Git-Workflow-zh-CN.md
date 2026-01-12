# Git 分支管理

**🌐 Language: [English](Git-Workflow) | 中文**

在敏捷开发场景下，传统 GitFlow 显得过于复杂。本项目采用简化的分支策略，适合快速迭代。

## 分支模型

```mermaid
gitGraph
    commit id: "init" tag: "v1.0.0"
    branch develop
    checkout develop
    commit id: "dev-1"
    branch feature/rbac
    checkout feature/rbac
    commit id: "rbac-1"
    commit id: "rbac-2"
    checkout develop
    merge feature/rbac id: "merge-rbac"
    branch feature/menu
    checkout feature/menu
    commit id: "menu-1"
    checkout develop
    commit id: "dev-2"
    checkout feature/menu
    commit id: "menu-2"
    checkout develop
    merge feature/menu id: "merge-menu"
    checkout main
    merge develop id: "release" tag: "v1.1.0"
    checkout develop
    commit id: "dev-3"
    checkout main
    branch hotfix/security
    commit id: "fix-1"
    checkout main
    merge hotfix/security tag: "v1.1.1"
    checkout develop
    merge hotfix/security
```

## 分支类型

| 分支类型 | 命名规范 | 生命周期 | 说明 |
|----------|----------|----------|------|
| main | main | 永久 | 生产代码，始终可部署 |
| develop | develop | 永久 | 开发主线，集成功能 |
| feature | feature/xxx | 临时 | 新功能开发 |
| hotfix | hotfix/xxx | 临时 | 生产紧急修复 |
| release | release/x.x.x | 临时 | 版本发布准备 |

## 工作流程

### 1. 功能开发

```bash
# 从 develop 创建功能分支
git checkout develop
git pull origin develop
git checkout -b feature/user-management

# 开发完成后提交
git add .
git commit -m "feat: implement user management"

# 推送并创建 PR
git push origin feature/user-management
# 在 GitHub/GitLab 创建 Pull Request 到 develop
```

### 2. 代码审查

```mermaid
flowchart LR
    A["创建 PR"] --> B["代码审查"]
    B --> C{"审查通过?"}
    C -->|是| D["合并到 develop"]
    C -->|否| E["修改代码"]
    E --> B
    D --> F["删除功能分支"]
```

### 3. 版本发布

```bash
# 从 develop 创建发布分支
git checkout develop
git checkout -b release/1.1.0

# 修复发布问题、更新版本号
git commit -m "chore: bump version to 1.1.0"

# 合并到 main 并打标签
git checkout main
git merge release/1.1.0
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin main --tags

# 合并回 develop
git checkout develop
git merge release/1.1.0
git push origin develop

# 删除发布分支
git branch -d release/1.1.0
```

### 4. 热修复

```bash
# 从 main 创建热修复分支
git checkout main
git checkout -b hotfix/security-fix

# 修复问题
git commit -m "fix: security vulnerability"

# 合并到 main 并打标签
git checkout main
git merge hotfix/security-fix
git tag -a v1.1.1 -m "Hotfix v1.1.1"
git push origin main --tags

# 合并到 develop
git checkout develop
git merge hotfix/security-fix
git push origin develop

# 删除热修复分支
git branch -d hotfix/security-fix
```

## 提交规范

### Commit Message 格式

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type 类型

| 类型 | 说明 |
|------|------|
| feat | 新功能 |
| fix | Bug 修复 |
| docs | 文档更新 |
| style | 代码格式（不影响功能） |
| refactor | 重构（不是新功能或修复） |
| perf | 性能优化 |
| test | 测试相关 |
| chore | 构建/工具变动 |

### 示例

```bash
# 新功能
git commit -m "feat(role): add role management"

# Bug 修复
git commit -m "fix(user): fix user status update issue"

# 文档更新
git commit -m "docs: update README"

# 重构
git commit -m "refactor(service): simplify user service logic"
```

## 保护规则

### main 分支

- ✅ 禁止直接推送
- ✅ 需要 Pull Request
- ✅ 需要代码审查（至少 1 人）
- ✅ 需要 CI 通过
- ✅ 禁止强制推送

### develop 分支

- ✅ 需要 Pull Request
- ✅ 需要代码审查
- ✅ 需要 CI 通过

## 冲突解决

```bash
# 更新本地 develop
git checkout develop
git pull origin develop

# 切换到功能分支并 rebase
git checkout feature/xxx
git rebase develop

# 解决冲突后继续
git add .
git rebase --continue

# 强制推送（仅限个人分支）
git push origin feature/xxx --force-with-lease
```

## 最佳实践

1. **小步提交**：每个提交只做一件事
2. **频繁同步**：经常从 develop 拉取更新
3. **及时清理**：合并后删除功能分支
4. **有意义的提交信息**：清晰描述变更内容
5. **代码审查**：所有代码必须经过审查

## 下一步

- [[常见问题|FAQ-zh-CN]] - 常见问题解答
- [[分层架构概述|Layered-Architecture-zh-CN]] - 架构设计
