# Git Workflow

**🌐 Language: English | [中文](Git-Workflow-zh-CN)**

In agile development scenarios, traditional GitFlow can be overly complex. This project uses a simplified branch strategy suitable for rapid iteration.

## Branch Model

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

## Branch Types

| Branch Type | Naming Convention | Lifecycle | Description |
|-------------|-------------------|-----------|-------------|
| main | main | Permanent | Production code, always deployable |
| develop | develop | Permanent | Development mainline, feature integration |
| feature | feature/xxx | Temporary | New feature development |
| hotfix | hotfix/xxx | Temporary | Production emergency fixes |
| release | release/x.x.x | Temporary | Release preparation |

## Workflow

### 1. Feature Development

```bash
# Create feature branch from develop
git checkout develop
git pull origin develop
git checkout -b feature/user-management

# Commit after development
git add .
git commit -m "feat: implement user management"

# Push and create PR
git push origin feature/user-management
# Create Pull Request to develop on GitHub/GitLab
```

### 2. Code Review

```mermaid
flowchart LR
    A["Create PR"] --> B["Code Review"]
    B --> C{"Review Passed?"}
    C -->|Yes| D["Merge to develop"]
    C -->|No| E["Modify Code"]
    E --> B
    D --> F["Delete feature branch"]
```

### 3. Version Release

```bash
# Create release branch from develop
git checkout develop
git checkout -b release/1.1.0

# Fix release issues, update version number
git commit -m "chore: bump version to 1.1.0"

# Merge to main and tag
git checkout main
git merge release/1.1.0
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin main --tags

# Merge back to develop
git checkout develop
git merge release/1.1.0
git push origin develop

# Delete release branch
git branch -d release/1.1.0
```

### 4. Hotfix

```bash
# Create hotfix branch from main
git checkout main
git checkout -b hotfix/security-fix

# Fix the issue
git commit -m "fix: security vulnerability"

# Merge to main and tag
git checkout main
git merge hotfix/security-fix
git tag -a v1.1.1 -m "Hotfix v1.1.1"
git push origin main --tags

# Merge to develop
git checkout develop
git merge hotfix/security-fix
git push origin develop

# Delete hotfix branch
git branch -d hotfix/security-fix
```

## Commit Convention

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Type Categories

| Type | Description |
|------|-------------|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation update |
| style | Code formatting (no functional change) |
| refactor | Refactoring (not new feature or fix) |
| perf | Performance optimization |
| test | Test related |
| chore | Build/tool changes |

### Examples

```bash
# New feature
git commit -m "feat(role): add role management"

# Bug fix
git commit -m "fix(user): fix user status update issue"

# Documentation update
git commit -m "docs: update README"

# Refactoring
git commit -m "refactor(service): simplify user service logic"
```

## Protection Rules

### main Branch

- ✅ No direct push
- ✅ Requires Pull Request
- ✅ Requires code review (at least 1 person)
- ✅ Requires CI pass
- ✅ No force push

### develop Branch

- ✅ Requires Pull Request
- ✅ Requires code review
- ✅ Requires CI pass

## Conflict Resolution

```bash
# Update local develop
git checkout develop
git pull origin develop

# Switch to feature branch and rebase
git checkout feature/xxx
git rebase develop

# Continue after resolving conflicts
git add .
git rebase --continue

# Force push (only for personal branches)
git push origin feature/xxx --force-with-lease
```

## Best Practices

1. **Small commits**: Each commit does one thing
2. **Frequent sync**: Regularly pull updates from develop
3. **Timely cleanup**: Delete feature branches after merge
4. **Meaningful commit messages**: Clearly describe changes
5. **Code review**: All code must be reviewed

## Next Steps

- [[FAQ|FAQ]] - Frequently asked questions
- [[Layered Architecture Overview|Layered-Architecture]] - Architecture design
