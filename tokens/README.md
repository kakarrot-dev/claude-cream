# Inkshade 色彩 Token

所有应用主题共用一份 [`tokens.json`](tokens.json)。在其他项目中复用通用色板时，读取 `colors.light` 和 `colors.dark` 即可。两种模式各有 33 个同名字段。色值使用 `#RRGGBB`、`#RRGGBBAA` 或 CSS `rgba()` 格式。

## Token 分组

| 分组 | 用途 | 模式 |
| --- | --- | --- |
| `colors` | 画布、正文、链接、边框、强调色和状态色 | `light`、`dark` |
| `editor` | 编辑器表面、行号、选区、搜索命中、当前行和 Diff | 五种编辑器模式 |
| `syntax` | 关键字、字符串、注释、类型等 11 类语法高亮 | 五种编辑器模式 |

`editor` 和 `syntax` 同时提供 `light`、`dark`、`dark-dimmed`、`light-high-contrast` 和 `dark-high-contrast`。同一分组的各模式使用相同字段。

## 选择颜色

- 画布用 `canvas`，正文用 `body`，标题和重点文字用 `ink`。
- 次级文字用 `muted`，提示与占位文字用 `muted-soft`。默认明暗模式下，`editor` 的 `foreground-muted` 和 `foreground-subtle` 分别与这两项同步。
- 编辑器光标和焦点环用 `primary`。正文链接和主按钮背景用 `text-accent`，悬停用 `text-accent-hover`，按钮文字用 `on-primary`。
- 警告提示与终端标准黄用 `warning`。语法高亮按 `syntax` 映射，独立于界面状态色。
- 正文标注、临时选区和搜索结果分别用 `highlight`、`text-selection` 和 `search-hit`。
- 代码选区用 `editor` 下的 `selection`。搜索命中背景用 `find-match`，文字用 `find-foreground`。

## 同步应用主题

应用直接加载各自的主题文件。修改颜色时，先更新 `tokens.json`，再手工同步受影响的主题。字体、页宽、间距和圆角由各应用的主题或设置管理。

| 应用 | 颜色映射 |
| --- | --- |
| [Codex](../themes/codex/README.md) | 将明暗两套界面色与语义色分别写入两份 `.theme` 文件 |
| [Cursor / VS Code](../themes/vscode/README.md) | 更新工作台、TextMate 和语义高亮。三个辅助主题通过 `include` 继承默认主题，只覆盖差异 |
| [Zed](../themes/zed/README.md) | 更新 `inkshade.json` 中的 Light 和 Dark 变体 |
| [Typora](../themes/typora/README.md) | 分别更新 `inkshade-light.css` 和 `inkshade-dark.css` |
| [Obsidian](../themes/obsidian/README.md) | 更新 `theme.css` 的 `body` 和 `body.theme-dark` 变量 |
| [Ghostty](../themes/ghostty/README.md) | 块状光标底色用 `text-accent`，文字用 `on-primary`。Cursor、VS Code 和 Zed 的终端标准蓝与 Ghostty 的 ANSI 4 同步 |

新增字段时补齐同组的所有模式。在仓库根目录运行 `python3 scripts/validate.py` 和 `git diff --check`，再按[主题检查指南](../README.zh-CN.md#检查主题)在目标应用中核对效果。
