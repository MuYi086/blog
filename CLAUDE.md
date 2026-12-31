# Claude Code 项目指南

@AGENTS.md

开发、构建和预览统一使用 pnpm。依赖安装执行 `pnpm install`，提交前执行 `pnpm buildStart`。完整构建使用 `pnpm build`，在 Windows 上需确保 Bash 和 gzip 可用。

## 修改前检查

- 先查看 `git status --short` 和目标文件，保留已有的未提交改动。
- 新增文章时参考同分类的 Markdown 文件。重命名文章或配图时同步检查引用和路径大小写。
- 修改主题时先检查 `Docs/.vitepress/blog-theme.ts` 和 `Docs/.vitepress/theme/index.ts`。当前入口加载 `style.scss`，未启用 `user-theme.css`。
- 不直接编辑 `Docs/.vitepress/cache/` 或 `Docs/.vitepress/dist/`。交付时说明实际运行的验证命令及未验证项。
