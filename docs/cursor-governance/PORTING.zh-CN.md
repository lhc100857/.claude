# 将本治理体系移植到任意仓库（Claude 包 · 路径版）

本包**无** `.cursor/` 目录，一律使用 **`docs/rules`**、**`docs/skills`**、**`docs/swarm`**。

## 1. 可选重命名

| 当前 | 说明 |
|------|------|
| `docs/skills/hajimi-dog/` | 可整目录改名为 `docs/skills/agent-skills/` 等，并全局替换引用 |
| `hajimidog-4plus1-swarm.md` | 可改名，须同步替换 `docs/skills` 与 `CLAUDE.md` 内所有锚点 |

## 2. 合并进业务仓库

将本仓库的 **`docs/`** 复制到目标仓库根下的 **`docs/governance/`**（或自定前缀），并在 **`CLAUDE.md`** 中写明实际前缀，避免与业务文档冲突。

## 3. Linter

在**仓库根**执行：

`python docs/skills/hajimi-dog/skills_linter.py`

## 4. 与 Cursor 版双持

- **Cursor**：使用 **`cursor-governance-only`**（`.cursor/rules/*.mdc`）。
- **Claude / 通用 Git**：使用本包（**`docs/` + `CLAUDE.md`**）。

二者语义对齐，路径不同，勿混拷未改路径的片段。
