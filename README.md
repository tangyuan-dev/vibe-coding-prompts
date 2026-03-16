# 💬 Vibe Coding 高效 Prompt 模板库

编程、调试、代码审查 | 开箱即用

[![Star](https://img.shields.io/github/stars/tangyuan-dev/vibe-coding-prompts?style=social)](https://github.com/tangyuan-dev/vibe-coding-prompts/stargazers)
[![License](https://img.shields.io/github/license/tangyuan-dev/vibe-coding-prompts)](LICENSE)

> 好的 Prompt = 10x 开发效率

## 📁 目录结构

```
vibe-coding-prompts/
├── code-generation/      # 代码生成
│   ├── webapp/
│   ├── api/
│   ├── script/
│   └── plugin/
├── debugging/            # 调试修复
├── code-review/         # 代码审查
├── refactoring/         # 重构优化
├── docs/                # 文档生成
└── prompts/             # 通用模板
```

---

## 🚀 快速开始

### 1. 代码生成

#### Web 应用
```markdown
帮我用 [React/Vue/Svelte] 创建一个 [功能描述]，
要求：
- 响应式设计
- 状态管理
- API 集成

技术栈：Tech stack
```

#### API 服务
```markdown
用 [Node.js/Python/Go] 写一个 RESTful API，
包含：
- CRUD 操作
- 中间件
- 错误处理

详见 [code-generation/api](./code-generation/api)
```

### 2. Bug 修复

```markdown
遇到一个 bug：
[错误信息]
[复现步骤]
[相关代码]

帮我：
1. 分析可能原因
2. 提供修复方案
3. 解释原理
```

### 3. 代码审查

```markdown
请审查这段代码：
[代码片段]

关注点：
- 安全性
- 性能
- 可维护性
- 最佳实践
```

### 4. 重构优化

```markdown
请优化这段代码：
[代码]

目标：
- 提升性能
- 改善可读性
- 消除代码异味
```

---

## 📋 模板索引

### 🖥️ 代码生成

| 场景 | 文件 | 描述 |
|------|------|------|
| Web 应用 | [webapp/fullstack.md](./code-generation/webapp/fullstack.md) | 全栈应用模板 |
| REST API | [api/restful.md](./code-generation/api/restful.md) | REST API 模板 |
| CLI 工具 | [script/cli.md](./code-generation/script/cli.md) | 命令行工具 |
| Chrome 插件 | [plugin/chrome.md](./code-generation/plugin/chrome.md) | 浏览器插件 |

### 🐛 调试修复

| 场景 | 文件 | 描述 |
|------|------|------|
| 通用 Debug | [debug/general.md](./debugging/general.md) | 通用调试 |
| 前端 Debug | [debug/frontend.md](./debugging/frontend.md) | 前端调试 |
| 后端 Debug | [debug/backend.md](./debugging/backend.md) | 后端调试 |

### 🔍 代码审查

| 场景 | 文件 | 描述 |
|------|------|------|
| PR 审查 | [review/pr.md](./code-review/pr.md) | Pull Request 审查 |
| 性能审查 | [review/performance.md](./code-review/performance.md) | 性能审查 |
| 安全审查 | [review/security.md](./code-review/security.md) | 安全审查 |

---

## 💡 使用技巧

1. **精准描述需求** — 明确技术栈、需求、约束
2. **提供上下文** — 附上相关代码或文件结构
3. **分步执行** — 复杂任务拆分成多个小 Prompt
4. **迭代优化** — 根据 AI 输出调整 Prompt

---

## 🤝 贡献

欢迎提交新模板！

1. Fork 本仓库
2. 添加模板到对应目录
3. 提交 PR

详见 [CONTRIBUTING.md](./CONTRIBUTING.md)

---

**⭐ Star 支持，持续更新！**
