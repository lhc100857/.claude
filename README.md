# Claude 治理精简包（蜂群 4+1 + 军团 + 桥接）

面向 **Claude Code / Claude 项目知识库 / 任意可读 Markdown 的 Agent**：规则与技能全部在 **`docs/`**，根目录 **`CLAUDE.md`** 为 Claude Code 默认加载的项目指令入口。

## 与 `cursor-governance-only` 的区别

| 项目 | 本包 `claude-governance-only` | 姊妹包 `cursor-governance-only` |
|------|--------------------------------|--------------------------------|
| 规则位置 | `docs/rules/*.md`（由 `.mdc` 转换） | `.cursor/rules/*.mdc` |
| 技能位置 | `docs/skills/...` | `.cursor/skills/...` |
| 落盘 / 多窗口 | `docs/swarm/...` | `.cursor/swarm/...` |
| Cursor 自动规则 | 无（需自行复制或仅用文档） | 有 |

**内容范围**与 Cursor 精简包一致：**不含** `01_项目知识库` / `02_开发与执行` 类领域工程技能。

## 接入方式

- **Claude Code**：将本仓库作为项目根打开，`CLAUDE.md` 会自动参与上下文。
- **Claude.ai 项目**：把 `CLAUDE.md` 核心段落 + 关键 `docs/rules` 节选粘贴到「项目指令」或上传为知识文件。
- **GitLab**：直接浏览 `docs/`；桥接说明见 `docs/cursor-governance/`。

## 推送到 Git

见 **`GITLAB.zh-CN.md`**（同样适用于 GitHub；替换远程 URL 即可）。
