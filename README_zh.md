# SWF — Scientific Workflow

[English](README.md)

Claude Code 插件，用于管理多项目科研工作流。覆盖从灵感到论文发表的全生命周期，以 Linear 为任务调度中心。

## 安装

**请安装为全局（用户级）插件。** SWF 的命令是跨项目的（`/swf:dashboard`、`/swf:daily`、`/swf:idea` 等），需要在任何目录下都能使用。如果装成项目插件，切换目录后就不可用了。

```bash
# 前置：连接 Linear MCP
claude mcp add --transport http linear-server https://mcp.linear.app/mcp -s user

# 前置：确保 GitHub CLI 已登录
gh auth status

# 1. 添加 marketplace（用完整的 HTTPS 地址，没有 GitHub SSH 密钥的电脑也能用）
claude plugin marketplace add https://github.com/cliffren/swf.git

# 2. 安装插件（marketplace 名来自 marketplace.json：swf-marketplace）
claude plugin install swf@swf-marketplace
```

然后重启 Claude Code，或在其中运行 `/reload-plugins`。第 1-2 步也可以在 Claude Code 内用斜杠命令执行（`/plugin marketplace add https://github.com/cliffren/swf.git`、`/plugin install swf@swf-marketplace`）。安装后运行 `/swf:init-linear` 初始化 Linear 工作区。

### 可选配套插件

同一个 marketplace 里还有两个插件，装上后 `/swf:paper` 和 `/swf:fig` 会按更完整的标准来做。不装也不影响使用 SWF：没装哪个，对应的命令就用 SWF 自带的默认做法。

| 插件 | 配合的命令 | 提供什么 |
|---|---|---|
| `nature-writing` | `/swf:paper` | Nature 系列计算方法论文的写作系统：写大纲前先出论证图，规定每一节必须交代什么，对草稿做逻辑审查 |
| `nfds` | `/swf:fig` | NFDS 图设计系统：图幅尺寸、面板网格、字号、配色、框架图、各类面板、图注 |

两个插件的仓库都是私有的，安装前要满足两条：

1. **访问权限**：你的 GitHub 账号要能读取对应仓库（`cliffren/nature-writing-system` 或 `cliffren/nature-figure-design`），请仓库主人把你加为协作者。
2. **已保存的 HTTPS 登录凭据**：Claude Code 用 HTTPS 拉取代码，过程中不会弹出登录框，所以 git 里必须事先存好 GitHub 的登录凭据。用 GitHub CLI 的话：
   ```bash
   gh auth login
   gh auth setup-git
   ```

然后按需安装其中一个或两个（SWF 0.1.3 及以上会自动识别）：

```bash
claude plugin marketplace update swf-marketplace
claude plugin install nature-writing@swf-marketplace
claude plugin install nfds@swf-marketplace
```

两个插件也可以脱离 SWF 单独使用：直接让 Claude 帮你写或修改论文某一节、设计某张图，它会调用 `nature-writing:write` 或 `nfds:nfds-figure`。以后更新时，先运行 `claude plugin marketplace update swf-marketplace`，再运行 `claude plugin update <插件名>@swf-marketplace`。

## 快速开始

**从零开始一个新项目：**
```
/swf:init-linear                    # 一次性：初始化 Linear 工作区（labels、Ideas、Archive）
/swf:idea "我的研究想法"              # 记录想法，和 Claude 讨论梳理
                                    # 完成评估子任务（文献、可行性、技术选型、design）
/swf:promote                       # 毕业为独立项目（Linear + repo）
cd <project-path>
/swf:load                           # 加载项目上下文（尤其是新 session 时）
/swf:plan-next my-project           # 规划第一批 issues
```

**导入已有项目：**
```
cd ~/Projects/existing-project
/swf:import                         # 分析 repo，推断 Phase，建 Linear 项目，补齐文档
/swf:plan-next existing-project     # 规划当前阶段的 issues
```

**然后就是日常循环：**
```
/swf:load                           # 新 session 开始：加载上下文
/swf:next                           # 领一个任务
# ... 工作 ...
/swf:done                           # 完成，记录摘要
```

**其他编码工具：**

- **Codex：** 参见 [.codex/INSTALL.md](.codex/INSTALL.md) — clone 后 symlink 到 `~/.agents/skills/`
- **Cursor：** 将 `.cursor-plugin/` 和 `skills/` 复制到 Cursor 插件目录
- **OpenCode：** 参见 [.opencode/INSTALL.md](.opencode/INSTALL.md) — 添加到 `opencode.json` 的 plugin 数组

## 核心理念

**一个科研项目的生命周期：**

```
想法 → 评估 → 立项 → 开发 → 验证 → 深入分析 → 做图 → 写论文 → 投稿 → 发表
```

**SWF 做什么：** 管理"做什么"——哪个项目、哪个阶段、哪个任务、什么时候做。

**SWF 不做什么：** 不管"怎么写代码"——具体开发流程交给 Superpowers 等开发类插件。

**跨 session 零交接：**

```
Session A: 做任务 → /swf:done → 摘要写进 Linear，代码 commit 到 git → 关掉走人
Session B: /swf:load → 从 Linear + git 恢复全部上下文 → 直接继续
```

不需要手动交接、不需要写笔记、不需要想"上次做到哪了"。状态全在 Linear 和 git 里，不依赖 session 记忆。

**SWF 与 Superpowers 的配合：**

```
/swf:next       → 从 Linear 领一个任务
                    ↓
                  Superpowers 执行开发（brainstorm → plan → TDD → review）
                    ↓
/swf:done       → 记录完成，标 Done
```

## 项目生命周期

### Phase 0：Ideas 漏斗

所有想法先进 Ideas Project 评估，通过后才建独立项目。

```
/swf:idea "单细胞可扩展分析"
│  → 在 Ideas Project 建主 issue
│  → 自动建 5 个评估 sub-issues：
│     文献调研、可行性评估、技术选型、design.md 初稿、框架图
│
├─ 评估通过 → /swf:promote
│     → 交互式选择想法、确定项目简称
│     → 建 Linear Project + Phase 1~8 Milestones
│     → 建 GitHub repo + 标准目录 + CLAUDE.md
│     → 归档 Ideas issue
│
└─ 评估否决 → 归档，留记录
```

已有项目用 `/swf:import` 导入：自动分析 repo 推断当前 Phase，建 Linear Project，补齐缺失文档，不动已有文件。

### Phase 1~8：独立项目推进

每个正式项目有 8 个 Phase，对应 Linear Project 中的 8 个 Milestones：

| Phase | 阶段 | 主要工作 |
|-------|------|---------|
| 1 | 数据准备与开发 | 写代码、搭建系统 |
| 2 | 验证与 Benchmark | 标准化对比实验 |
| 3 | 深入验证 | Case study / Feature demo |
| 4 | Figure 组装 | Publication-quality 图表 |
| 5 | 论文写作 | 按 section 撰写 |
| 6 | 投稿准备 | 声明、材料、检查清单 |
| 7 | 投稿后 | 审稿、修回 |
| 8 | 发表 | 校对、推广 |

**Phase 不是严格线性的。** Methods 初稿在 Phase 1 末就能写，等实验的间隙可以做图。`/swf:plan-next` 会主动建议可提前做的任务。

## 全部 Skills（16 个）

Skills 分为两个作用域：

- **全局命令** — 在任何目录下运行，通过 Linear 跨项目操作
- **项目命令** — 在项目 repo 目录内运行（`cd <project-path>`），操作本地文件和该项目的 Linear issues

### 全局命令（在任何目录下运行）

| 命令 | 说明 |
|------|------|
| `/swf:init-linear` | 一次性 Linear 工作区初始化：labels、Ideas 项目、Archive 项目 |
| `/swf:idea <name>` | 新想法进 Ideas 漏斗，建评估 sub-issues |
| `/swf:promote` | 交互式选择想法，建独立 Project + repo |
| `/swf:import` | 导入已有项目，分析 repo 推断 Phase，补齐文档 |
| `/swf:dashboard [project]` | 跨项目仪表盘，或单项目详情 |
| `/swf:daily [type-label]` | 跨项目今日待办，可按 label 过滤 |
| `/swf:archive [project]` | 显示额度使用并归档 Done/Canceled issues |

> **关于归档：** Linear 免费版限制 250 个活跃 issue。由于 Linear MCP 不支持归档或删除操作，`/swf:archive` 会先将 Done/Canceled issues 导出为 Archive 项目的 Documents 备份，再引导你在 Linear 网页上手动删除原 issues 释放额度。

### 项目命令（在项目 repo 目录内运行）

**任务执行：**

| 命令 | 说明 |
|------|------|
| `/swf:load` | 读 CLAUDE.md + design.md + Linear + git log，汇报当前状态 |
| `/swf:next [label]` | 领下一个 Todo issue，标 In Progress，开始执行 |
| `/swf:done [issue-id]` | 写完成摘要，标 Done，提示下一步 |
| `/swf:plan-next <project>` | 读 design.md + 当前进度，规划当前和可提前做的 issues |

**实验：**

| 命令 | 说明 |
|------|------|
| `/swf:exp new <title>` | 建实验记录（区分 benchmark/case），自动捕获环境和参数 |
| `/swf:exp log <id>` | 跑完后填结果、写结论 |
| `/swf:exp compare [id...]` | 多实验对比表 |
| `/swf:exp collect` | 汇总所有结果，标注对应论文 Figure，发现缺口 |

**图表：**

| 命令 | 说明 |
|------|------|
| `/swf:fig framework <描述>` | 通过 draw.io MCP（或 Figma MCP）创建框架图 |
| `/swf:fig plot <描述>` | 写 matplotlib/seaborn 画图代码（可复现，提交到 git） |
| `/swf:fig assemble` | 盘点子图，在 Linear 建手动拼装任务，生成 figure legends |
| `/swf:fig legend [fig编号]` | 写 figure legend（Nature 格式，自动检查 error bars/n 值/统计量） |
| `/swf:fig list` | 列出所有图表及状态 |

**文档：**

| 命令 | 说明 |
|------|------|
| `/swf:adr <title>` | 写架构决策记录（自动编号，只增不改） |
| `/swf:update-design` | 根据最近 ADR/实验/代码变更，更新 design.md |
| `/swf:paper [section]` | 生成论文 outline 或起草指定 section |
| `/swf:paper declarations` | 自动收集作者贡献、基金、数据/代码可用性等声明 |
| `/swf:paper checklist` | 投稿前逐项检查（参考 Nature 系列要求） |

## 实验管理详解

实验按类型隔离存放，使用不同模板：

```
docs/experiments/
├── benchmark/              ← Phase 2: 标准化对比
│   └── bench-001-xxx.md       公平对比、统计显著性、可复现
└── case/                   ← Phase 3: 深入分析
    └── case-001-xxx.md        生物学背景、故事线、领域洞察
```

| | Benchmark | Case Study |
|--|-----------|------------|
| 编号 | `bench-NNN` | `case-NNN` |
| 核心问题 | 比 baseline 好吗？ | 能发现什么 insight？ |
| 独有字段 | 对比方法表、公平性控制 | 生物学背景、故事线 |
| 结果格式 | 均值±标准差 | 关键发现 + 叙事 |

实验记录进 git（`docs/experiments/`），配置进 git（`configs/`），产出不进 git（`results/`）。

## 论文写作详解

### Section 与写作时机

| 顺序 | Section | 命令 | 最早可写 | 数据来源 |
|------|---------|------|---------|---------|
| 1 | Methods 核心设计 | `/swf:paper methods-core` | Phase 1 末 | design.md |
| 2 | Results Benchmark | `/swf:paper results-benchmark` | Phase 2 后 | 实验记录 |
| 3 | Results Case | `/swf:paper results-case` | Phase 3 后 | 实验记录 |
| 4 | Methods 实现细节 | `/swf:paper methods-detail` | Phase 2 后 | design.md + ADRs + configs |
| 5 | Introduction | `/swf:paper intro` | Phase 2~3 间隙 | 文献调研 |
| 6 | Discussion | `/swf:paper discussion` | Results 后 | 全部实验 |
| 7 | Abstract | `/swf:paper abstract` | 最后 | 全文 |
| 8 | Supplementary | `/swf:paper supp` | 同步 | 补充内容 |

### 投稿准备

`/swf:paper declarations` 自动收集：
- Author contributions（每人具体贡献）
- Competing interests、Funding（基金+编号）
- Data/Code availability（repo URL + license + version）
- Ethics、Acknowledgments

`/swf:paper checklist` 逐项检查：
- 正文各 section 完整性
- Figure legend 是否定义了 error bars 和 n 值
- 统计检验是否标注了单/双尾
- 数据是否上传公共仓库
- Cover letter、Reporting summary 等文件

## 日常使用

### Agent 自动化模式

**批量执行（推荐）：**
```bash
# 你规划和审核，agent 执行
/swf:plan-next my-project          # 规划一批 issues
# 检查计划，确认
"把这批任务都做了"                    # Agent 逐个执行
# 去睡觉，第二天回来看结果
```

Agent 逐个领取任务、执行、在 Linear issue 上写完成摘要评论、继续下一个。你可以放着过夜——每个任务都会有评论记录做了什么。

**为什么能行：** 每个 issue 有明确的验收标准和 design.md 引用，agent 不需要反复确认就能独立完成。

**全自动（理论可行，不推荐）：**
```bash
/loop "检查当前项目：有 Todo issue 就用 /swf:next 领一个或一批来做，没有就用 /swf:plan-next 规划下一批，然后继续"
```

技术上可行，但你会失去对设计决策、Phase 转换、实验结果判断的控制。最佳实践是：**人控制方向和节奏，agent 负责批量执行。**

### 早上开始工作（全局 — 在任何目录下）

```bash
/swf:dashboard               # 跨项目进度仪表盘
/swf:daily                # 今天做什么？
/swf:daily writing        # 周一写作日，按 label 过滤
```

### 进入某个项目（项目内 — 先 cd 到 repo）

```bash
cd <project-path>
/swf:load                 # 项目到哪了、正在做什么
/swf:next dev             # 领一个 dev 任务
# ...用 superpowers 开发...
/swf:done                 # 完成、记录、看下一个
```

### 阶段性操作

```bash
# 全局
/swf:idea "新研究方向"     # 记录新想法
/swf:dashboard               # 查看所有项目
/swf:archive              # 清理 Done issues

# 项目内（在 repo 目录里）
/swf:plan-next my-project      # 规划下一批 issues
/swf:adr "改用 sparse"    # 记录架构决策
/swf:update-design               # 同步更新设计文档
```

### 多项目并行

```
/swf:dashboard
→ | 项目      | Phase   | 进行中 | 待办 |
  | Project A | Phase 3 | 1     | 3   |
  | Project B | Phase 1 | 2     | 5   |
  | Project C | Phase 5 | 0     | 4   |
```

`/swf:daily` 按 label 跨项目聚合同类工作，减少上下文切换。

## 项目 Repo 标准结构

`/swf:promote` 和 `/swf:import` 生成/补齐以下结构：

```
project-root/
├── CLAUDE.md                     # Agent 工作指南
├── .gitignore                    # 排除 results/ 和数据文件
├── docs/
│   ├── design.md                 # 架构设计（仅通过 /swf:update-design 修改）
│   ├── adr/                      # 架构决策记录（只增不改）
│   ├── experiments/
│   │   ├── benchmark/            # Phase 2 实验记录
│   │   └── case/                 # Phase 3 实验记录
│   └── paper/                    # 论文 outline 和各 section draft
├── src/
├── tests/
├── configs/                      # 实验配置文件（进 git）
└── results/                      # 实验产出（不进 git）
```

## Linear 配置

### 为什么用 Linear

Linear 不只是一个任务数据库，而是一个交互式控制中心：

- **可视化项目和任务看板** — 所有项目的 issues 一目了然
- **自由编辑和创建任务** — 随时在网页或手机上添加任务、调整优先级、修改描述
- **从 Linear 端直接分配任务给 agent** — 在 Linear 界面将 issue 发送给 Claude Code 等编码工具
- **多设备访问** — 网页、桌面、手机 App 全同步

SWF 命令和 Linear 自身的 UI 是同一套工作流的两个互补入口。更多功能可探索 [Linear 官方文档](https://linear.app/docs)。

### 结构

- **Ideas Project** — 立项评估漏斗（全局，长期存在）
- **独立 Project** — 每个正式项目一个，包含 Phase 1~8 Milestones
- GitHub repo URL 记录在 Project 描述中

### Label 体系

```
type（任务类型）             executor（执行者）
├── dev       编码开发       ├── agent:claude   Claude Code 处理
├── experiment 实验运行      ├── agent:codex    Codex 处理
├── writing    文档/论文     └── manual         需要手动操作
├── figures    图表制作
└── admin      提交/沟通/杂务
```

### 状态流

`Backlog → Todo → In Progress → Done`

## 依赖

- **Linear MCP** — `claude mcp add --transport http linear-server https://mcp.linear.app/mcp -s user`
- **GitHub CLI** — `gh`，用于创建 repo
- **Git** — 版本控制
- **Superpowers 插件**（推荐） — 开发执行流程
- **draw.io MCP**（推荐） — `claude mcp add -s user drawio -- npx @next-ai-drawio/mcp-server@latest`
- **Figma MCP**（可选） — Claude Code 内置 Figma 集成
