---
tags:
  - 人工智能
---
# AI-graphify安装和使用

## 介绍

`Graphify` 把代码和文档整理成可查询的知识图谱，辅助理解模块关系、调用链和陌生项目。代码用本地 `AST` 解析，文档/图片的语义分析可能走 `AI` 助手或模型，注意数据去向。

节点为函数、类、文件，关系分 `EXTRACTED`（源码直接提取）和 `INFERRED`（解析器推断）。图谱只是索引，不能替代源码，`INFERRED` 和动态调用必须回源码核实。适合长期维护、跨模块依赖多的项目；`Vue` 动态组件、`Java` 反射等运行时机制可能扫不到。

## 安装

需要 `Python` 3.11.5–3.14，用 `uv` 安装。PyPI 包名是 `graphifyy`，命令名是 `graphify`：

::: code-group

```shell [标准版]
uv tool install graphifyy
graphify --version
```

```shell [中文分词版]
uv tool install "graphifyy[chinese]"
graphify --version
```

:::

装技能（装完重启助手）：

::: code-group

```shell [Claude Code]
graphify install --project
```

```shell [Codex]
graphify install --platform codex --project
```

```shell [OpenCode]
graphify install --platform opencode --project
```

```shell [Trae]
graphify install --platform trae --project
```

```shell [agents]
graphify install --platform agents --project
```

:::

`--project` 只装到当前项目，`Codex` 中可直接用 `$graphify install --platform agents --project`。`Windows` 与 `WSL` 是独立环境，需分别安装。找不到命令时执行 `uv tool update-shell` 并重开终端。

## 仅分析代码

只需本地代码结构、不分析文档和媒体时，在终端执行：

```shell
# 只提取代码结构，不分析文档和媒体
graphify extract . --code-only
# 只做聚类，不生成标签
graphify cluster-only . --no-label
```

## 设置扫描范围

项目根目录创建 `.graphifyignore`，按需调整：

::: code-group

```gitignore [.graphifyignore]
node_modules/
dist/
build/
coverage/
.venv/
venv/
__pycache__/
models/
outputs/
assets/generated/
graphify-out/
.env
.env.*
*.log
*.safetensors
*.gguf
*.wav
*.mp3
*.mp4
```

:::

也支持 `.gitignore` 和 `--exclude`；首次扫描后核对纳入的文件，别只靠忽略规则保证安全。

## 使用

在项目根目录的助手对话中执行 `/graphify .`，`Codex` 用 `$graphify` 选择技能。

产物：

| 文件 | 用途 |
| --- | --- |
| `graph.html` | 浏览器交互查看图谱 |
| `GRAPH_REPORT.md` | 核心节点、分组和建议问题 |
| `graph.json` | 供查询的图数据 |

终端查询：

| 命令 | 用途 |
| --- | --- |
| `graphify query "authentication database"` | 查找相关子图 |
| `graphify explain "AuthModule"` | 查看节点关系 |
| `graphify path "AuthModule" "Database"` | 寻找两节点间路径 |
| `graphify affected "AuthModule" --depth 3` | 分析潜在影响范围 |
| `graphify cycles` | 检查循环依赖 |
| `graphify god-nodes --top 5` | 查看高连接度节点 |

查询用具体的函数、类或文件名；图谱可能遗漏动态调用，影响分析不等于完整调用者清单。`graphify query "auth token" --budget 1500` 控制返回上下文预算，太小会截断。

### 更新知识图谱

::: code-group

```shell [终端]
graphify update .
```

:::

文档或图片变化在助手中用 `/graphify . --update`。`graphify hook install` / `graphify hook status` 可在提交、切换分支、合并、`rebase` 后自动更新代码图谱（先检查已有 `hooks`）。

## 更新.gitignore
图谱产物可在 `.gitignore` 中只共享结果、把构建状态留在本地

::: code-group

```gitignore [.gitignore]
# Graphify: share results, keep build state local
/graphify-out/*
!/graphify-out/graph.json
!/graphify-out/graph.html
!/graphify-out/GRAPH_REPORT.md
```

:::

## 使用建议

把规则写进项目根目录的 `AGENTS.md`，让 `agent` 自动遵守：

::: code-group

```markdown [AGENTS.md]
## Graphify 使用规则

- 跨模块需求分析、架构理解和重构前，优先查询 `Graphify`。
- 用图谱定位源码，不把图谱当成源码的替代品。
- 修改前必须阅读相关源码，验证实际调用关系。
- 小型局部修改无需强制查询图谱。
- 图谱过期或查询失败时，回退到常规代码检索。
- 需求规范和验收标准仍以 `OpenSpec` 为准。
- 每次迭代完成后按需更新图谱。
```

:::

先在熟悉的项目试点，对比有无图谱的耗时、`Token` 和遗漏依赖，再决定是否推广。`CLI` + `Skill` 通常够用，只有其他客户端需要统一查询接口时才装 [MCP 支持](https://docs.graphify.com/)。

## 参考

1. [Graphify 官方仓库](https://github.com/Graphify-Labs/graphify)
2. [Graphify CLI 快速开始](https://docs.graphify.com/open-source/quickstart)
3. [Graphify 官方中文 README](https://github.com/Graphify-Labs/graphify/blob/v8/docs/translations/README.zh-CN.md)
