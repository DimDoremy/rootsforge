# rootsforge

> 基于 [Roots.io](https://roots.io/) 技术栈的 WordPress 建站 harness engineering 包。
> A reusable skills pack for building WordPress sites with **Bedrock + Acorn + Sage + [wp-packages.org](https://wp-packages.org/) + Laravel**, with per-step Pest HTTP + browser testing.

## 这是什么 / What this is

`rootsforge` 是一个**可引入的 skill 包**（与 [lerdrail](../lerdrail) / [agentforge](../agentforge) 同形态的纯 markdown 包），指导 agent 用 Roots 现代化 WordPress 技术栈做建站的 harness engineering。它不是库、不是 `composer require` 的包——是一组 lerdrail 式 skill（`SKILL.md` + `references/`），全局预配置后导入到任意项目，指导 agent 完成建站流程。

技术栈基线：**Bedrock**（Composer 管理的 WP 脚手架，PHP 8.3+）+ **Acorn 3.x**（把 Laravel 容器/服务提供者/Blade 带进 WP）+ **Sage**（主题，Blade + Vite + Tailwind）+ **wp-packages.org** 生态包。

## 核心能力

1. **按需起项目** —— agent 调用 `composer create-project roots/bedrock` 建项目（技能包不含 template，由 AI 现场用 composer 创建）。
2. **存储选型** —— agent 询问目标服务器规格（vCPU/RAM/磁盘/已有服务），按决策表推荐 MariaDB+Redis/Valkey 或其他存储组合，**最终由用户确认**。
3. **每步测试** —— 每个建站步骤对应 Pest **HTTP 测试（全覆盖每条路由）+ Browser 测试（关键页：首页/表单/结算等）**。
4. **设计问卷** —— 主题用 Sage 制作；设计风格由技能内置问卷子流程询问用户，调用 [`ui-ux-pro-max`](https://github.com/…) 生成设计系统并落地到 Sage。
5. **路由表 + 组件表** —— 与用户沟通站点页面/功能后，生成 `ROUTE.md`（路由表）+ `COMPONENTS.md`（组件表）两份独立 md 到项目根，用户手动修改驱动 vibe 工程。

## 包含哪些 skill

| Skill | 主管 |
|---|---|
| [`rootsforge-workflow`](rootsforge-workflow/SKILL.md) | 建站全生命周期编排 + 生成 ROUTE.md/COMPONENTS.md 规约 |
| [`bedrock-acorn`](bedrock-acorn/SKILL.md) | 项目结构、Acorn/Laravel 服务提供者、wp-packages、起项目 |
| [`sage-theme`](sage-theme/SKILL.md) | Sage 主题结构、Blade 组件、Vite/Tailwind 构建 |
| [`theme-design`](theme-design/SKILL.md) | 设计问卷子流程 + ui-ux-pro-max 桥接到 Sage |
| [`storage-tiers`](storage-tiers/SKILL.md) | 按服务器性能选 MariaDB+Redis/Valkey 或其他 |
| [`testing-gates`](testing-gates/SKILL.md) | Pest HTTP（全覆盖）+ Browser（关键页）测试闸 |

每个 `SKILL.md` 的 front-matter `description` 以 "Use when…" 开头，是 dispatcher 的路由键；正文保持简短，详情推到 `references/*.md` 按需加载（控 token，与 lerdrail/agentforge 同构）。

## 如何使用 / How to use

**推荐：用 [`npx skills`](https://github.com/vercel-labs/skills) / `bunx skills`（跨 ZCode / Claude Code / Codex / Cursor 等 70+ agent）：**

```bash
# 全局：装一次，所有项目可用
npx skills add DimDoremy/rootsforge --global
# 或用 bun
bunx skills add DimDoremy/rootsforge --global

# 项目本地
npx skills add DimDoremy/rootsforge

# 单个 skill
npx skills add DimDoremy/rootsforge --skill sage-theme --global
```

完整安装选项见 [`INSTALL.md`](INSTALL.md)；手动 git clone 方式亦见该文档。

装好后，agent 会在你建站时匹配 `rootsforge-workflow`，按生命周期推进（问需求 → 起项目 → 存储选型 → 设计问卷 → 生成路由/组件表 → 实现页面 → 测试闸 → 部署）。

## 建站生命周期（rootsforge-workflow 编排）

```
1. 问需求      agent 与用户沟通站点类型/页面/功能
2. 起项目      composer create-project roots/bedrock
3. 存储选型    agent 问服务器规格 → storage-tiers 决策表 → 用户确认
4. 设计问卷    theme-design 内置问卷 → ui-ux-pro-max --design-system --persist
              → design-system/MASTER.md → Sage CSS tokens / Blade 布局
5. 生成规约    → ROUTE.md + COMPONENTS.md 落项目根（用户可手改驱动 vibe）
6. 实现页面    按 ROUTE.md 路由 + COMPONENTS.md 组件 → Sage Blade 实现
7. 测试闸      每步 HTTP 全覆盖 + 关键页 Browser
8. 质量闸      预提交检查
9. 部署        Trellis 或用户既有 CI
```

## 项目布局

```
rootsforge/
├── README.md            ← 你在这里
├── INSTALL.md
├── rootsforge-workflow/   # 编排器
├── bedrock-acorn/         # 项目结构 + Acorn
├── sage-theme/            # 主题 + Blade + Vite
├── theme-design/          # 设计问卷 + ui-ux 桥接
├── storage-tiers/         # 存储选型
└── testing-gates/         # Pest HTTP + Browser
```

## 前置依赖

- 一个能加载 Agent Skills 的 agent（ZCode / Claude Code / …）
- `theme-design` 调用的 [`ui-ux-pro-max`](…) skill 需另装 + python3（生成设计系统）
- 目标项目侧：PHP 8.3+、Composer、Node（Vite 构建）

## 许可证

MIT — 见 [`LICENSE`](LICENSE)。
