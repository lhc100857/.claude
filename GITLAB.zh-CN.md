# 推送到 GitLab / GitHub（Claude 治理包）

## 1. 新建空远程仓库

在 GitLab 或 GitHub 创建**空白项目**（不要带 README），复制 SSH 或 HTTPS 地址。

## 2. 本地首次推送

在本目录 **`claude-governance-only`** 根执行（将 `REMOTE_URL` 换成你的地址）：

```bash
git remote add origin REMOTE_URL
git branch -M main
git push -u origin main
```

若默认分支为 `master`，将 `main` 改为 `master`。

## 3. 合并进业务仓库（非子模块）

将 **`docs/`** 与根目录 **`CLAUDE.md`** 复制到目标仓库，按 `docs/cursor-governance/PORTING.zh-CN.md` 处理路径前缀冲突。

## 4. 作为 Git 子模块

在父仓库根：

```bash
git submodule add REMOTE_URL claude-governance-only
git commit -m "Add claude-governance-only submodule"
```

## 5. HTTPS 与令牌

使用 HTTPS 时，GitHub/GitLab 通常需要 **Personal Access Token**，不能用普通登录密码。

## 6. 网络超时

若 `git push` 连接 `github.com:443` 超时，请换网络、配置代理，或改用 **GitLab / 自建 Gitea** 等可访问的远端。
