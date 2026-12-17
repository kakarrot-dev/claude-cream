# Changelog

[简体中文](#更新日志) · [Installation](README.md#install) · [Changes since v1.0.0](https://github.com/kakarrot-dev/inkshade/compare/v1.0.0...main)

## Unreleased

### Changed

- All app themes now use Inkshade names. The [installation guide](README.md#install) lists the filenames and settings for each app.
- [Shared tokens](tokens/tokens.json) retain the existing paths for `colors`, `editor` and `syntax`. For fonts and layout, refer to the individual app themes and settings.
- Secondary text and placeholders have more contrast. Warnings now use burnt orange in light mode and apricot in dark mode to distinguish them from amber accents.
- Cursor, VS Code and Zed use more distinct colors for comments, numbers, types, line numbers, selections and search results. The five Cursor and VS Code modes share the same state definitions.
- Typora and Obsidian now use the shared 760 px reading width. Highlights, selections and search matches have separate colors. Nested quotes use less shadow.
- Both Codex themes use opaque windows. Reimport [Light](themes/codex/inkshade-light.theme) and [Dark](themes/codex/inkshade-dark.theme) to update an existing installation.
- Ghostty palettes adjust ANSI colors and selections. The [optional config](themes/ghostty/config.ghostty) uses an opaque background, normal font weight and 25% extra cell height. It asks before clipboard reads and enables paste protection. Copying just the palettes leaves these preferences alone.

### Fixed

- Cursor, VS Code and Zed now distinguish ANSI blue from cyan. Inactive tabs in unfocused editor groups are easier to read in all five Cursor and VS Code themes. The light Ghostty block cursor has more contrast with the character underneath.
- Selected text in high contrast modes and inherited constants and diff headers in Dark Dimmed are easier to read.
- Obsidian fixes cover translucent title bars, note properties and wide tables in narrow panes. The manifest name now matches the installation folder.

### Added

- [Theme checks](README.md#check-your-theme) for search and selection in the [editor samples](themes/vscode/fixtures/README.md) and text formatting in the [Markdown sample](themes/vscode/fixtures/visual-test.md).
- [Validation](scripts/validate.py) for more token mappings and foreground/background pairs, including search results, selections and the current line.

### Removed

- The standalone website palette, image generation guides, banners and preview images. Both READMEs retain the Inkshade logo. The six app theme folders and their installation paths are unchanged.

## [v1.0.0](https://github.com/kakarrot-dev/inkshade/releases/tag/v1.0.0) · 2026-08-03

The first stable release included shared design tokens, light and dark themes for Codex, Cursor / VS Code, Zed, Typora, Obsidian and Ghostty, and five editor modes for Cursor / VS Code. It also included client screenshots, theme checks, an independent website palette and templates for illustrations, avatars and wallpapers.

---

## 更新日志

[English](#changelog) · [安装说明](README.zh-CN.md#安装) · [对比 v1.0.0 与 main](https://github.com/kakarrot-dev/inkshade/compare/v1.0.0...main)

### 未发布

**调整**

- 各应用主题统一使用 Inkshade 名称。对应的文件名和配置见[安装说明](README.zh-CN.md#安装)。
- [共享 Token](tokens/tokens.json) 仅保留 `colors`、`editor` 和 `syntax`，沿用原有字段路径。字体和布局请查阅各应用的主题文件或设置。
- 提高次级文字和占位文字的对比度。浅色模式的警告改用棕橙色，深色模式改用杏橙色，便于与琥珀金强调色区分。
- Cursor、VS Code 和 Zed 调整了注释、数字、类型、行号、选区与搜索结果的配色。Cursor 和 VS Code 的五种模式共用相同的状态定义。
- Typora 和 Obsidian 的默认阅读宽度统一为 760 px。标注、临时选区与搜索结果分别着色，嵌套引用减少阴影。
- Codex 明暗主题均使用不透明窗口。更新已有主题时，请重新导入[浅色](themes/codex/inkshade-light.theme)和[深色](themes/codex/inkshade-dark.theme)文件。
- Ghostty 调整 ANSI 色板和选区。[可选配置](themes/ghostty/config.ghostty)改用不透明背景与常规字重，单元格额外增高 25%，读取剪贴板前询问，并开启粘贴保护。单独更新色板会保留这些个人偏好。

**修复**

- Cursor、VS Code 和 Zed 的终端已区分 ANSI 蓝色与青色。Cursor 和 VS Code 五种主题提高了失焦编辑器组中非活动标签的文字对比度，Ghostty 浅色主题提高了块状光标下字符的对比度。
- 改善高对比模式中选中文字的可读性，修正 Dark Dimmed 继承的部分常量和 Diff 标题颜色。
- 修正 Obsidian 半透明标题栏、笔记属性布局及窄窗口下的宽表格显示。清单名称与安装目录已统一。

**新增**

- [主题检查方法](README.zh-CN.md#检查主题)，包括[编辑器样例](themes/vscode/fixtures/README.md)中的搜索与选区检查，以及 [Markdown 样例](themes/vscode/fixtures/visual-test.md)中的排版检查。
- [验证脚本](scripts/validate.py)增加 Token 映射与前景、背景对比度检查，覆盖搜索结果、选区和当前行。

**移除**

- 移除独立网站色板、图像生成规范、横幅和预览图。双语首页保留 Inkshade 标志，六组应用主题的目录和安装路径保持不变。

### [v1.0.0](https://github.com/kakarrot-dev/inkshade/releases/tag/v1.0.0) · 2026-08-03

首个稳定版发布了共享设计 Token，以及 Codex、Cursor / VS Code、Zed、Typora、Obsidian 和 Ghostty 的明暗主题。Cursor 和 VS Code 提供五种模式。此版本还包含实机截图、主题检查、独立的网站色板，以及插画、头像和壁纸模板。
