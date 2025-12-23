# Cursor Rules 规则库

这是一个包含各种编程语言和框架的 Cursor 项目规则文件集合。这些规则可以帮助 Cursor AI 更好地理解您的项目并提供更准确的代码建议。

## 📁 目录结构

```
cursor-rules/
├── languages/          # 编程语言规则
│   ├── python.mdc
│   ├── javascript.mdc
│   ├── typescript.mdc
│   ├── java.mdc
│   ├── go.mdc
│   └── rust.mdc
├── frameworks/         # 框架规则
│   ├── react.mdc
│   ├── vue.mdc
│   ├── django.mdc
│   ├── fastapi.mdc
│   ├── spring-boot.mdc
│   └── nextjs.mdc
└── tools/             # 工具和最佳实践
    ├── git.mdc
    ├── docker.mdc
    └── testing.mdc
```

## 🚀 如何使用

### 方法 1: 手动复制（推荐）

1. 浏览此仓库，找到您需要的规则文件
2. 在您的项目根目录创建 `.cursor/rules` 目录：
   ```bash
   mkdir -p .cursor/rules
   ```
3. 将需要的 `.mdc` 文件复制到该目录
4. Cursor 会自动加载这些规则

### 方法 2: 克隆整个仓库

1. 克隆此仓库：
   ```bash
   git clone https://github.com/YOUR_USERNAME/cursor-rules.git
   ```
2. 将需要的规则文件复制到您项目的 `.cursor/rules` 目录

### 方法 3: 使用 Git Submodule

```bash
cd your-project
git submodule add https://github.com/YOUR_USERNAME/cursor-rules.git .cursor-rules-repo
ln -s ../.cursor-rules-repo/languages/python.mdc .cursor/rules/python.mdc
```

## 📝 规则文件格式

每个 `.mdc` 文件遵循以下格式：

```mdc
---
description: "规则描述"
globs: "适用的文件模式，如 **/*.py"
alwaysApply: false
---

# 规则标题

规则的具体内容...
```

### 字段说明：

- `description`: 规则的简短描述
- `globs`: 规则适用的文件模式（支持 glob 语法）
- `alwaysApply`: 
  - `true`: 规则始终应用于所有文件
  - `false`: 规则仅应用于匹配 globs 模式的文件

## 🎯 规则分类

### 编程语言规则 (languages/)
包含特定编程语言的编码规范、最佳实践和常见模式。

### 框架规则 (frameworks/)
针对流行框架的特定规则，包括项目结构、命名约定和框架特有的最佳实践。

### 工具规则 (tools/)
开发工具和流程相关的规则，如 Git 提交规范、Docker 最佳实践等。

## 🤝 贡献指南

欢迎贡献新的规则或改进现有规则！

1. Fork 此仓库
2. 创建您的特性分支 (`git checkout -b feature/new-rule`)
3. 提交您的更改 (`git commit -m 'Add new rule for XXX'`)
4. 推送到分支 (`git push origin feature/new-rule`)
5. 创建 Pull Request

### 贡献规则时请确保：

- 规则文件格式正确
- 包含清晰的描述和示例
- 遵循现有的目录结构
- 规则内容准确且有实用价值

## 📚 参考资源

- [Cursor 官方文档 - Rules](https://docs.cursor.com/context/rules)
- [Cursor 官方文档中文版](https://docs.cursor.com/zh/context/rules)

## 📄 许可证

MIT License

## 🌟 致谢

灵感来源于 [flyeric0212/cursor-rules](https://github.com/flyeric0212/cursor-rules)

