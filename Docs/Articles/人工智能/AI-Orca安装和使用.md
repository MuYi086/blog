---
tags:
  - 人工智能
---
# AI-Orca安装和使用

## 介绍

`Orca` 是 `Stably` 开源的 `Agent`（智能体）开发环境，把 `Git worktree`（分支的独立目录）、`Agent` 会话、终端、浏览器和代码差异（`Diff`）放到一个工作区。可并行运行 `Codex`、`OpenCode` 等 `Agent`，各自使用自己的账号和模型；同一仓库能开多个工作区，跨 `Agent` 的任务依赖用 `Orchestration`（多智能体编排）。

流程：**添加仓库 → 创建工作区 → 启动 `Agent` → 查看 `Diff` → 提交或清理**。

## 安装

从 [GitHub Releases](https://github.com/stablyai/orca/releases/latest) 下载对应平台的安装包即可。

安装后在准备运行 `Agent` 的环境确认工具可用：

```shell
git --version
codex --version
opencode --version
```

`WSL Host` 项目要在对应发行版里验证。

### 字号

| 区域 | 设置 |
| --- | --- |
| 侧栏、标签页、按钮 | `Settings → General → UI Zoom` |
| `Chat` 回复和代码 | `Settings → Chat → Appearance`：`Text size` / `Code text size`（先关 `Match terminal interface`） |
| `CLI` 输出 | `Settings → Terminal` 字体 |

## 工作区与会话

`Git worktree` 给分支提供独立检出目录，同一仓库的多个 `worktree` 可同时编辑各自文件、跑各自服务；同一分支通常只能在一个 `worktree` 检出。

1. 左侧 **`Add Repo`**（添加仓库）选本地 `Git` 仓库。
2. 点仓库旁 `+` 填名称，`Start from`（起始点）选分支或提交；未提交修改不会带入新 `worktree`。
3. 选已配置的 `Agent` 或普通终端；支持结构化聊天的可选 `Chat`（对话模式），也可用原生 `CLI`（命令行）。

工作区内查看：

```shell
git branch --show-current      # 当前分支
git rev-parse --show-toplevel  # 当前工作区根目录
git rev-parse --git-common-dir # 共享的 .git 目录（主仓库）
git worktree list              # 列出同仓库所有 worktree
```

在 `Diff`（改动对比）里检查，`Annotate AI Diff`（行级批注）可把意见发给 `Agent`；可在 `Orca` 提交推送，也可关联 `GitHub Issue`/`PR`。清理 `worktree` 前先确认要保留的提交和本地修改。

## 项目级环境初始化

仓库根目录的 `orca.yaml` 用 `scripts.setup` 配置依赖安装命令；`setupAgentStartupPolicy: wait-for-setup` 让 `Agent` 等初始化（`Setup`）完成再启动。`.worktreeinclude` 列出从主检出目录复制到新 `worktree` 的 `Git` 忽略文件，各工作区保留独立副本。两个配置文件示例（来自 `pos-ui`）：

::: code-group

```yaml [orca.yaml]
# 为每个 worktree 按锁文件独立安装依赖
scripts:
  setup: pnpm install --frozen-lockfile
```

```text [.worktreeinclude]
# 仅复制主工作区已有且被 Git 忽略的本地开发覆盖文件
env/.env.local
env/.env.inner.local
```

:::

`Settings → Repository` 选 `Setup` 的执行策略与命令来源，`Windows` 原生 `Setup` 按 `.cmd` 语法执行。另有：

| 配置 | 用途 |
| --- | --- |
| `worktree.sharedDirectories`（共享目录） | 用链接复用主检出目录的 `Git` 忽略目录，改动影响共享源 |
| `Settings → Repository → Worktree Shared Paths` | 个人级带入路径，复制还是链接取决于平台 |

`Setup` 读新 `worktree` 的 `orca.yaml`；复制/共享规则取自注册的主检出目录，创建时应用一次。各工作区按需独立装依赖、分配端口和外部服务资源。

## `Orca CLI` 与 `Skills`

`Orca CLI` 随桌面应用提供，在 `Settings → General → Orca CLI` 注册。先按环境确认命令可用：

```shell
Get-Command orca     # Windows PowerShell
command -v orca      # macOS Shell
command -v orca-ide  # Linux 外部 Shell（避开 GNOME 同名读屏器）
```

`Orca` 管理的终端里直接用 `orca`，后文以它为例。

必须掌握的 `CLI`：

| 命令 | 功能 |
| --- | --- |
| `orca status --json` | 检查运行状态 |
| `orca worktree ps --json` | 查看工作区 |
| `orca worktree current --json` | 查看当前工作区（需在目标工作区执行） |
| `orca terminal list --json` | 查看终端 |
| `orca terminal read --json` | 读取终端内容 |
| `orca agent installed --json` | 可启动的 `Agent` 和 `ID` |
| `orca agent list --json` | 已运行的 `Agent` |
| `orca skills get orca-cli` | 获取当前版本操作指南 |
| `orca skills get orchestration --full` | 获取编排操作指南 |

装技能（按 `Agent` 分别安装）：

::: code-group

```shell [Codex]
orca skills install --skill orca-cli --skill orchestration --agent codex
```

```shell [OpenCode]
orca skills install --skill orca-cli --skill orchestration --agent opencode
```

:::

装完检查：

```shell
orca skills installed --json
```

`orca-cli` 操作工作区、终端和内置浏览器；`orchestration` 跟踪有依赖的任务和 `Worker`（执行者）。教程命令与本机不一致时，先看 `skills get` 和 `--help`。

## `Orchestration` 编排

跨 `Agent` 协同时，一个 `Coordinator`（协调者）负责拆任务、定依赖、调度 `Worker`（执行者）并汇总结果。独立搜索/分析用 `Agent` 自带的 `Subagent`，整体移交用 `Handoff`。

```mermaid
flowchart TD
    A[需求] --> B[创建 Run 登记协作上下文]
    B --> C[Coordinator 建 Task 定依赖]
    C --> D[启动 Worker 产生 Dispatch]
    D --> E[Worker 执行并回报结果]
    E --> F{需要决策?}
    F -->|是| G[Decision Gate 等待决策]
    G --> C
    F -->|否| H[汇总结果]
```

`Run` 是一次协作（存任务和消息），每次派发产生一个 `Dispatch`，`Worker` 用 `Dispatch ID` + `Task ID` 回报；接口或公共类型待定时走 `Decision Gate`。

命令主线：

```shell
orca orchestration run-create          # 建 Run
orca orchestration task-create         # 建 Task
orca orchestration worker-start        # 启动 Worker
orca orchestration task-list --json    # 查状态
```

旧版 `orchestration run` 已退役，入口随版本变化，看 `orca skills get orchestration --full`。

编排实践:
```html
使用 Orca 原生 orchestration Skill 完成本次任务，不要仅使用 Codex 内部 Subagent。

你作为 Coordinator，先检查 Orca CLI 状态，并读取当前版本的完整 orchestration 指南。

创建一个受监督的 Run，启动两个 Worker：

- Worker A：使用 OpenCode，检查项目的技能分类、索引和重复技能。
- Worker B：使用 Codex，检查技能结构、测试用例及知识来源是否符合项目规范。

两个 Worker 均执行只读分析，可以并行进行。不要修改项目文件。

要求每个 Worker 使用 Orca 原生任务状态和消息机制汇报结果，包括任务 ID、完成状态、证据文件路径及遗留问题。

由你负责监督执行过程，处理 Worker 提问，并在两个任务都完成后汇总结果。

如果当前 Orca 版本不支持原生编排，报告实际阻塞原因，不要假装已启动 Worker，也不要未经允许改用内部 Subagent。

本轮最多两个 Worker，不允许嵌套派发，不允许提交、推送或安装依赖。
```

## 内置浏览器与 `Design Mode`

`Design Mode`（设计模式）下，浏览器标签页归属当前 `worktree`。点 **`Annotate`**（标注）选元素，可把 `HTML`、计算样式和截图发给 `Agent`，有开发映射时附带源码位置。

```shell
orca goto <url>   # 打开网页
orca snapshot     # 可访问性快照
orca screenshot   # 截图
```

## 定时自动化

在测试工作区创建任务。`--disabled` 先停用，避免未验证的提示词直接进入定时运行：

```powershell
orca automations create `
  --name "Daily project review" `
  --trigger weekdays `
  --time 18:00 `
  --prompt "检查当前项目的Git变更、OpenSpec任务进度与测试状态。只读分析并输出问题报告，不修改文件、不提交、不推送。" `
  --provider codex `
  --workspace active `
  --disabled `
  --json
```

查到 `ID` 后用实际 `ID` 替换占位符，试运行并查看记录：

```shell
orca automations list --json                       # 任务列表和 ID
orca automations run "AUTOMATION_ID" --json        # 手动触发一次
orca automations runs --id "AUTOMATION_ID" --json  # 执行记录
```

确认结果后再启用：

```shell
orca automations edit "AUTOMATION_ID" --enabled --json
```

也可在 **`Automations`**（自动化）页建任务，设置触发时间、`Agent`、提示词和目标（仓库或现有工作区），用 **`Run now`**（立即运行）验证。本地任务受睡眠、关机、权限等待和额度影响；长时间运行可用常开的 `Orca Server`。

:::warning
`orca`回答内容无法通过滚轮滚动，但是`pageUp`和`pageDown`正常

在`.codex`配置文件`config.toml`中增加`alternate_screen`配置
```shell
# auto 自动判断，默认值
# always 始终使用备用屏幕
# never 禁用备用屏幕，保留终端原生滚动历史
[tui]
alternate_screen = "never"
```
:::

## 参考

1. [官网](https://orca.dev/) · [GitHub](https://github.com/stablyai/orca) · [Releases](https://github.com/stablyai/orca/releases/latest)
2. [安装](https://orca.dev/docs/install) · [`orca-ide` 命令](https://orca.dev/docs/install#the-cli-command-is-orca-ide) · [首次上手](https://orca.dev/docs/first-session) · [设置](https://orca.dev/docs/settings)
3. [`Codex` 接入](https://orca.dev/docs/agents/codex) · [支持的 `Agent`](https://orca.dev/docs/agents/supported) · [`WSL Hosts`](https://orca.dev/docs/wsl-hosts)
4. [`Worktrees`](https://orca.dev/docs/model/worktrees) · [`orca.yaml`](https://orca.dev/docs/model/orca-yaml) · [行级批注](https://orca.dev/docs/review/annotate-ai-diff) · [`GitHub Issues`/`PR`](https://orca.dev/docs/review/github)
5. [`CLI` 概览](https://orca.dev/docs/cli/overview) · [`CLI` 参考](https://orca.dev/docs/cli/reference) · [`Skills`](https://orca.dev/docs/cli/skills) · [`Orchestration`](https://orca.dev/docs/cli/orchestration)
6. [`Design Mode`](https://orca.dev/docs/browser/design-mode) · [浏览器 `CLI`](https://orca.dev/docs/cli/overview#browser-automation) · [`Automations`](https://orca.dev/docs/cli/automations) · [`Remote Servers`](https://orca.dev/docs/remote-servers)
