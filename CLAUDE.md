# Claude 项目指令 · 蜂群 + 军团治理包

本仓库为 **4+1 蜂群（L2）** 与 **军团（L3）** 的 **Claude / 通用 Markdown** 移植版：规则与技能均在 **`docs/`** 下，**不依赖** Cursor 的 `.cursor/rules/*.mdc` 自动注入。

## 阅读顺序（新会话优先）

1. **`docs/rules/hajimidog-4plus1-swarm.md`** — 强制条款（统帅、Task/诚实边界、写码回合 R3+R4、R4 实测、形状保持等）。
2. **`docs/rules/hajimidog-legion.md`** — 仅在用户要「军团 / L3 / 多部门」时启用。
3. **`docs/skills/hajimi-dog/00_全局索引/SKILL.md`** — 技能索引与链条；按需 `Read` 子文件，勿一次读全。

## 与 Cursor 版的差异（须遵守）

- **无原生 Sub-agent Task 时**：适用规则中的 **「诚实边界」** — 在**同一回复内用分节标题**标明 R1/R2/R3/R4/+1，**禁止同一段混扮多角**；写码回合仍须给出 **R3 实现边界** 与 **R4 可执行验收表**，并由统帅（你当前对话中的主助手）做 **PASS / FAIL** 自检说明。
- 文内若仍出现 **「`.mdc`」** 字样，在本包中 **默认等同** 指 `docs/rules/hajimidog-4plus1-swarm.md`（蜂群）或上下文所指的 `docs/rules/hajimidog-legion.md`（军团）。
- **落盘**：`docs/swarm/RECENT-DECISIONS.md`、`docs/swarm/decisions/`；军团见 `docs/swarm/legion/`（运行时可建）。
- **多窗口人工蜂群**：`docs/swarm/multi-window/QUICKSTART.zh-CN.md` 与 `scripts/New-SwarmRound.ps1`。

## 外部 cursor_skills 包

仅在用户**明确**提到外来包/移植时，再读 **`docs/skills/external-cursor-pack-bridge/SKILL.md`** 与 **`docs/skills/hajimi-dog/03_AI行为准则/15_外部Cursor技能包桥接索引.md`**。

## Linter

在仓库根执行：`python docs/skills/hajimi-dog/skills_linter.py`

## 姊妹仓库

若团队使用 Cursor，可同时维护 **`cursor-governance-only`**（含 `.cursor/`）；两包语义对齐，路径不同。
