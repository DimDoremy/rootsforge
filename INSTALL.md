# Installing rootsforge

`rootsforge` 是 6 个 skill 组成的纯 markdown 包。两种安装方式，**`npx/bunx skills` 为推荐路径**（跨 ZCode / Claude Code / Codex / Cursor 等 70+ agent）。

## 方式 A — `npx skills` / `bunx skills`（推荐）

[`npx skills`](https://github.com/vercel-labs/skills) 是开放的 agent-skills 安装器（"npm for AI agents"），自动检测你的 coding agent 并把 skill 装到正确位置。

### 全局（所有项目可用）

```bash
# 用 npx
npx skills add DimDoremy/rootsforge --global
# 或用 bun
bunx skills add DimDoremy/rootsforge --global
```

把全部 6 个 skill 装到用户级 skills 目录（如 `~/.zcode/skills/`），之后每个新项目都能用。

### 项目本地（仅当前项目）

```bash
# 在你的 Bedrock 项目根目录
npx skills add DimDoremy/rootsforge
```

装到项目的 skills 目录（如 `.zcode/skills/`）并写一个 `skills-lock.json`，队友拉代码后能得到同一套。把这个 lockfile 提交。

### 只装单个 skill

```bash
npx skills add DimDoremy/rootsforge --skill sage-theme --global
```

可装的 skill：`rootsforge-workflow`、`bedrock-acorn`、`sage-theme`、`theme-design`、`storage-tiers`、`testing-gates`。不安装只列出：

```bash
npx skills add DimDoremy/rootsforge --list
```

### 管理已装 skill

```bash
npx skills list                 # 已装哪些（加 -g 看全局）
npx skills update               # 拉最新
npx skills remove sage-theme -g # 移除一个
```

> 默认是软链接进 agent 的 skills 目录。加 `--copy` 改为复制文件（便于你直接改）。

> 注：`npx/bunx skills` 靠递归扫描 `SKILL.md` 发现 skill，**不**需要 manifest。每个 skill 目录的 `SKILL.md` 都会被发现。

## 方式 B — git clone

```bash
mkdir -p .zcode/skills
cd .zcode/skills
git clone https://github.com/DimDoremy/rootsforge.git
# 或平铺进 .zcode/skills/：
# cp -r rootsforge/* . && rm -rf rootsforge
```

然后提交 skill 文件，无需额外配置。

## 前置依赖

- 一个能加载 Agent Skills 的 agent（ZCode / Claude Code / …）
- `theme-design` 调用的 `ui-ux-pro-max` skill 需另装 + python3（生成设计系统）
- 目标项目侧：PHP 8.3+、Composer、Node（Vite 构建）

## 排错

| 现象 | 处理 |
|---|---|
| `npx skills add` 发现少于 6 个 skill | 某个 skill 的 `description` 过长/过复杂会被发现逻辑跳过——保持 description 简短（细节放 SKILL.md 正文）。本仓库已处理；复现请反馈。 |
| skill 装了但 agent 不触发 | agent 按 `description`（"Use when…"）匹配；确认你的任务表述与触发词对齐。 |
| 想要文件副本而非软链接 | `add` 时加 `--copy`。 |
| `theme-design` 调 ui-ux-pro-max 报错 | 确认宿主已装 ui-ux-pro-max skill 且有 python3；详见 `theme-design/references/ui-ux-bridge.md`。 |
