# Repository Guidelines

## 项目结构

本站使用 VitePress、Vue 3 和 `@sugarat/theme`。站点根目录是 `Docs/`，首页配置在 `Docs/index.md`。

- 文章放在 `Docs/Articles/<分类>/`，配图放在 `Docs/Images/<分类>/<文章名>/`。
- 代码片段放在 `Docs/Snippets/`。需要按原路径发布的静态文件放在 `Docs/public/`，例如在页面中用 `/favicon.ico` 引用站点图标。
- 在 `Docs/.vitepress/config.mts` 修改站点配置，在 `blog-theme.ts` 修改博客主题选项。主题入口和样式覆盖分别位于同目录下的 `theme/index.ts` 和 `theme/style.scss`。

## 开发与构建

在仓库根目录使用 pnpm，依赖变更同步提交 `pnpm-lock.yaml`。

| 命令 | 用途 |
| --- | --- |
| `pnpm install` | 安装依赖 |
| `pnpm dev` | 启动本地开发服务器 |
| `pnpm buildStart` | 生成静态站点到 `Docs/.vitepress/dist/` |
| `pnpm serve` | 预览最近一次构建 |
| `pnpm build` | 构建后执行 `compress_gz.sh`，需要 Bash 和 gzip |

压缩脚本逐个列出文章目录。新增分类时，检查是否需要把该目录加入脚本。

## 写作与代码风格

优先用中文写作。按已有分类选择目录，例如 `Docs/Articles/后端/Java-mise安装和使用.md`。文件名采用“主题-标题.md”，一级标题与文件名主体一致。文件开头使用 YAML frontmatter，例如：

```markdown
---
tags:
  - 后端
---
# Java-mise安装和使用
```

代码块标注语言。TypeScript 配置沿用两空格缩进、单引号和无行尾分号的写法。仓库未配置统一的 lint 或格式化脚本，避免批量重排无关内容。

## 验证变更

仓库没有自动化测试脚本或覆盖率门槛。提交前运行 `pnpm buildStart`，再用 `pnpm serve` 打开改动页面。检查标签、图片、链接和代码块，尤其注意 Linux 上的路径大小写。主题变更还要检查桌面和移动端首页及文章页。修改压缩脚本后运行 `pnpm build` 并核对目标文件旁的 `.gz` 文件。

## 提交与合并请求

沿用简短的中文提交说明，例如 `feat: mise安装和使用` 或 `fix: orca无法滚动修复`。每次提交聚焦一个主题。

合并请求中说明改动目的、受影响页面和验证结果。有相关 issue 时附上链接，界面变更附截图。推送到 `master` 会触发 VPS 部署流程。提交前检查示例和截图，移除令牌、账号及私有数据。
