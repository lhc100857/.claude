---
name: cursor-governance-docs-mirror
description: 治理文档的人类可读镜像与移植说明（Claude 包内路径已对齐 docs/）。
---

# 治理文档镜像（`docs/cursor-governance`）

本目录为 **桥接与移植** 说明，便于在 GitLab 浏览。

## 与本包的关系

- **权威规则**：`docs/rules/hajimidog-4plus1-swarm.md`、`docs/rules/hajimidog-legion.md`
- **技能树入口**：`docs/skills/hajimi-dog/00_全局索引/SKILL.md`
- **桥接**：`docs/skills/external-cursor-pack-bridge/SKILL.md` 与本目录下 `external-pack-bridge/`

若你从 **`cursor-governance-only`**（Cursor 专用，路径为 `.cursor/`）同步内容到本仓库，请做一次 **路径替换**（`.cursor/` → `docs/` 等），或仅以本 **`claude-governance-only`** 仓库为单一事实源。
