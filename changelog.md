# Changelog

[简体中文](#更新日志) · [Installation](README.md#install) · [Changes since v1.0.0](https://github.com/kakarrot-dev/inkshade/compare/v1.0.0...main)

## Unreleased

### Changed

- Renamed Claude Cream to Inkshade. [Update your installation](README.md#install) to use the new theme names, filenames and settings.
- Cursor, VS Code and Zed use more distinct colors for comments, numbers, types, line numbers, selections and search results. The five Cursor and VS Code modes share the same state definitions.
- Typora and Obsidian now use the shared 760 px reading width. Highlights, selections and search matches have separate colors. Nested quotes use less shadow.
- Both Codex themes use opaque windows. Reimport [Light](themes/codex/inkshade-light.theme) and [Dark](themes/codex/inkshade-dark.theme) to update an existing installation.
- Ghostty palettes adjust ANSI colors and selections. The [optional config](themes/ghostty/config.ghostty) uses an opaque background, normal font weight and 25% extra cell height. It asks before clipboard reads and enables paste protection. Copying just the palettes leaves these preferences alone.

### Fixed

- Selected text in high contrast modes and inherited constants and diff headers in Dark Dimmed are easier to read.
- Obsidian fixes cover translucent title bars, note properties and wide tables in narrow panes. The manifest name now matches the installation folder.

### Added

- [Current previews](README.md#interface-preview), bilingual setup diagrams and new checks for search and selection in the [editor](themes/vscode/fixtures/README.md) and [writing](markdown-showcase.md) samples.
- [Validation](scripts/validate.py) for more token mappings and foreground/background pairs, including search results, selections and the current line.
- [Xiaohongshu cover guidelines](themes/image-generation/xhs-cover-guidelines.md) and two [concept covers](img/xhs).

## [v1.0.0](https://github.com/kakarrot-dev/inkshade/releases/tag/v1.0.0) · 2026-08-03

The first stable release included shared design tokens, light and dark themes for Codex, Cursor / VS Code, Zed, Typora, Obsidian and Ghostty, and five editor modes for Cursor / VS Code. It also included client screenshots, theme checks, an independent website palette and templates for illustrations, avatars and wallpapers.

---

## 更新日志

[English](#changelog) · [安装说明](README.zh-CN.md#安装) · [对比 v1.0.0 与 main](https://github.com/kakarrot-dev/inkshade/compare/v1.0.0...main)

### 未发布

**调整**

- Claude Cream 更名为 Inkshade。请按[安装说明](README.zh-CN.md#安装)更新主题名称、文件名和配置。
- Cursor、VS Code 和 Zed 调整了注释、数字、类型、行号、选区与搜索结果的配色。Cursor 和 VS Code 的五种模式共用相同的状态定义。
- Typora 和 Obsidian 的默认阅读宽度统一为 760 px。标注、临时选区与搜索结果分别着色，嵌套引用减少阴影。
- Codex 明暗主题均使用不透明窗口。更新已有主题时，请重新导入[浅色](themes/codex/inkshade-light.theme)和[深色](themes/codex/inkshade-dark.theme)文件。
- Ghostty 调整 ANSI 色板和选区。[可选配置](themes/ghostty/config.ghostty)改用不透明背景与常规字重，单元格额外增高 25%，读取剪贴板前询问，并开启粘贴保护。单独更新色板会保留这些个人偏好。

**修复**

- 改善高对比模式中选中文字的可读性，修正 Dark Dimmed 继承的部分常量和 Diff 标题颜色。
- 修正 Obsidian 半透明标题栏、笔记属性布局及窄窗口下的宽表格显示。清单名称与安装目录已统一。

**新增**

- [当前配色预览](README.zh-CN.md#界面预览)、双语安装图解，以及[编辑器](themes/vscode/fixtures/README.md)与[写作](markdown-showcase.md)样例中的搜索和选区检查项。
- [验证脚本](scripts/validate.py)增加 Token 映射与前景、背景对比度检查，覆盖搜索结果、选区和当前行。
- [小红书封面规范](themes/image-generation/xhs-cover-guidelines.md)及两张[概念封面](img/xhs)。

### [v1.0.0](https://github.com/kakarrot-dev/inkshade/releases/tag/v1.0.0) · 2026-08-03

首个稳定版发布了共享设计 Token，以及 Codex、Cursor / VS Code、Zed、Typora、Obsidian 和 Ghostty 的明暗主题。Cursor 和 VS Code 提供五种模式。此版本还包含实机截图、主题检查、独立的网站色板，以及插画、头像和壁纸模板。
