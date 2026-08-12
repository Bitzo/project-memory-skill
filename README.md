# Project Memory

让 AI 不必在每次会话中重新认识代码库。

Project Memory 是一套跨 AI 编程工具的项目记忆工作流。它帮助 Codex、Claude Code 等代理在开始开发前读取可靠上下文，在完成工作后记录改动、验证结果和遗留风险。

## 解决的问题

- 新会话不了解项目结构、产品目标和既有约定。
- AI 重复实现已有能力，或误改用户尚未提交的代码。
- 文档、源码和实际验证状态逐渐不一致。
- “代码写完”“类型检查通过”“真机或生产可用”经常被混为一谈。
- Codex 使用 `AGENTS.md`，Claude Code 使用 `CLAUDE.md`，不同工具缺少统一的项目事实来源。

## 工作方式

Skill 会检查以下入口和项目文档：

```text
AGENTS.md
CLAUDE.md
docs/README.md
docs/PROJECT.md
docs/DEVELOPMENT.md
docs/PROGRESS.md
docs/DECISIONS.md
```

- 普通开发任务中发现文件缺失时，先询问是否初始化。
- 用户明确说“初始化项目”“初始化项目记忆”“init”或“init project”时，直接初始化。
- 只创建缺失文件，不覆盖已有项目文档。
- 已有其他文档体系时，优先适配而不是创建第二套事实来源。
- 每次实现后记录目标、完成内容、验证和遗留事项。

## 安装

### Codex

将 Skill 目录复制到个人 Codex Skills 目录：

```bash
git clone https://github.com/Bitzo/project-memory-skill.git
cp -R project-memory/skills/project-memory-workflow ~/.codex/skills/
```

重新打开 Codex 会话后即可通过 `$project-memory-workflow` 显式使用，也可以由匹配的请求自动触发。

### Claude Code

将同一个 Skill 复制到项目或个人 Claude Skills 目录；具体目录以当前 Claude Code 版本支持的 Skill 发现规则为准。初始化后的项目可同时保留：

- `AGENTS.md`：OpenAI/Codex 入口。
- `CLAUDE.md`：Claude Code 入口。
- `docs/`：双方共享的项目事实来源。

## 使用示例

```text
初始化项目
```

```text
使用 $project-memory-workflow 为当前仓库建立项目记忆。
```

```text
检查当前项目是否缺少 AI 协作说明和项目进度文档。
```

## 仓库结构

```text
project-memory/
├── AGENTS.md
├── CLAUDE.md
├── docs/
└── skills/
    └── project-memory-workflow/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
```

## 状态

当前版本定位为早期可用版本。建议先在不同语言、框架和仓库结构中试用，再根据真实表现收紧触发条件和初始化模板。

## License

[MIT](LICENSE)
