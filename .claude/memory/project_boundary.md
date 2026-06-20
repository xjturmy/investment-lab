---
name: 项目工作边界
description: 允许操作范围、禁止事项、敏感文件处理规则
type: project
---

# 项目工作边界

## 工作目录范围
所有文件操作（Read/Edit/Write/Bash/Grep）**仅限于**：
```
/Users/gongyong/Desktop/Keyi/preson/
```

- ✅ 允许访问此目录及其子树的所有文件
- ❌ 不访问其他子目录（office/ / test/ 等）或项目外路径
- ❌ 不跨越 preson 边界操作

## 敏感文件处理

### 严格禁止读取/显示
- `.config/credentials.md` - 包含理杏仁账号凭证
- `.config/.lixinger_token` - Token 文件
- 任何含 `password`、`token`、`secret` 的文件

**规则**：即使文件存在，也不读取、不展示、不外传其内容

### 可读但需谨慎
- `.config/companies.csv` - 可读，但不修改
- 其他配置文件 - 可读，使用前确认

## 允许的操作

### ✅ 可自由执行
- 创建/编辑项目管理文档（.md 文件）
- 运行 Python 脚本（`.tools/` 目录）
- 读取和分析数据文件（`.csv` / `.json`）
- 查看日志和临时文件（`.temp/logs/`）
- Git 操作（commit / log / branch，但不 force-push 到 main）

### ⚠️ 需要用户确认
- 删除或移动历史数据文件
- 修改脚本核心逻辑（影响数据格式）
- 执行联网写入操作（推送、上传）
- 更改 `.config/` 配置文件
- Git 强制推送（force-push）

### ❌ 禁止操作
- 访问敏感凭证（见上方）
- 跨越项目边界
- 未授权的破坏性操作

## 文件分类

```
preson/
├── .tools/              ← 脚本工具（可执行、可修改）
├── .config/             ← 配置文件（敏感！只读）
├── 01_knowledge/        ← 知识库（可编辑）
├── 02_companies/        ← 公司档案（数据宝贵，谨慎操作）
├── 03_macro/            ← 宏观数据（可编辑）
├── .archive/            ← 历史文件（通常只读）
├── .temp/               ← 临时文件（可清理）
└── 项目文档 (*.md)      ← 文档（主要编辑对象）
```

## Git 操作规则

- ✅ 允许：`git status`, `git log`, `git diff`, `git add`, `git commit`, `git branch`
- ⚠️ 需确认：`git push`, `git reset`, `git rebase`
- ❌ 禁止：`git push --force`, `git reset --hard` 到其他用户分支

## 若遇到不确定的操作

**停下来确认**，提问示例：
- "删除这个历史文件安全吗？"
- "我要修改脚本，会影响数据格式吗？"
- "这个操作涉及跨越项目边界，确认吗？"

---

**原则**：宁可多问，不要冒险。用户工作成果宝贵。
