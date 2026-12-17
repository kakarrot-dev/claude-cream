<div align="center">
  <img src="img/brand/logo.svg" width="76" height="76" alt="Inkshade 标志" />
  <h1>Inkshade</h1>
  <p>白天用暖象牙，夜晚用炭灰。让代码、笔记和终端共用一套配色。</p>
  <p>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Warm-8a5a12?style=flat-square&amp;labelColor=403d36" alt="暖色调色板" /></a>
    <a href="#检查主题"><img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="浅色与深色模式" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT 许可" /></a>
  </p>
  <p>
    <a href="README.md">English</a> · 简体中文<br>
    <a href="#安装">安装</a> ·
    <a href="#检查主题">样例</a> ·
    <a href="#设计-token">色板</a> ·
    <a href="changelog.md#更新日志">更新日志</a>
  </p>
</div>

## 安装

[下载 main 分支 ZIP](https://github.com/kakarrot-dev/inkshade/archive/refs/heads/main.zip)
并解压。按下表选择应用，可以单独安装每组主题。

所有主题都支持离线使用。更新前请备份自己修改过的文件。

| 应用 | 主题文件 | 安装指南 |
| --- | --- | --- |
| Codex | [浅色](themes/codex/inkshade-light.theme) · [深色](themes/codex/inkshade-dark.theme) | [导入明暗主题](themes/codex/README.md) |
| Cursor / VS Code | [五套编辑器主题](themes/vscode) | [安装扩展目录](themes/vscode/README.md) |
| Zed | [明暗主题](themes/zed/inkshade.json) | [安装本地主题](themes/zed/README.md) |
| Typora | [三份 CSS](themes/typora) | [安装样式文件](themes/typora/README.md) |
| Obsidian | [主题目录](themes/obsidian) | [安装到知识库](themes/obsidian/README.md) |
| Ghostty | [明暗色板](themes/ghostty) | [配置自动切换](themes/ghostty/README.md) |

### 快速体验 Codex 主题

1. 打开[浅色主题](themes/codex/inkshade-light.theme)。
2. 复制整行内容，保留 `codex-theme-v1:` 前缀。
3. 在「设置 → 外观」中导入浅色主题。
4. 使用[深色主题](themes/codex/inkshade-dark.theme)重复上述操作。
5. 切换明暗模式，检查侧栏背景和文字颜色。

浅色模式使用暖象牙画布，深色模式使用炭灰画布。

### 安装注意事项

- Cursor 与 VS Code 共用一份扩展。更新时沿用已有的同版本扩展目录。
- Typora 需要同时复制明暗两份 CSS 和隐藏文件 `.inkshade-base.css`。
- Obsidian 需要在每个知识库中分别安装。
- Ghostty 只需复制两份色板，并在现有配置中设置以下内容。

```ini
theme = light:inkshade-light,dark:inkshade-dark
```

[Ghostty 完整配置示例](themes/ghostty/config.ghostty)
还会影响快捷键、字体和剪贴板行为，请按需使用。

<details>
<summary>兼容性与字体</summary>

- Codex 需要支持自定义主题导入。
- 编辑器扩展面向 VS Code API 1.85 及以上版本。
  单独指定搜索命中文字颜色需要 1.90 及以上版本。
- Zed 使用 `v0.2.0` 主题 schema。
- 写作和终端主题面向 Typora 1.5+、Obsidian 1.4.0+、Ghostty 1.0+。
- 中文正文推荐 PingFang SC，代码推荐
  [JetBrains Mono](https://www.jetbrains.com/mono/)。
  终端图标字体可参考 [Nerd Fonts](https://www.nerdfonts.com/font-downloads)。

</details>

## 检查主题

切换浅色与深色模式，确认背景、正文和选区颜色同步变化。

| 应用 | 检查内容 |
| --- | --- |
| Codex | 侧栏文字、代码差异中的新增与删除颜色 |
| Cursor / VS Code / Zed | [代码样例](themes/vscode/fixtures/README.md)、搜索结果与选区 |
| Typora / Obsidian | [Markdown 样例](themes/vscode/fixtures/visual-test.md)、标题、引用、表格与代码块 |
| Ghostty | [ANSI 16 色测试](themes/ghostty/README.md#验证)、选区和光标文字 |

Cursor 与 VS Code 提供五种模式。

- Inkshade
- Inkshade Dark
- Inkshade Dark Dimmed
- Inkshade High Contrast
- Inkshade Dark High Contrast

## 设计 Token

在其他项目中复用色板时，直接读取
[tokens.json](tokens/tokens.json) 中的
`colors.light` 和 `colors.dark`。

两种模式各有 33 个同名色彩字段。

| 用途 | Token | 浅色 | 深色 |
| --- | --- | --- | --- |
| 画布 | `canvas` | `#f5f3e9` | `#2d2e2d` |
| 正文 | `body` | `#403d36` | `#ddd9cd` |
| 次级文字 | `muted` | `#625d52` | `#bbb6a8` |
| 提示文字 | `muted-soft` | `#726b5e` | `#a39e93` |
| 主强调色 | `primary` | `#b7791f` | `#e6bf7a` |
| 正文链接 | `text-accent` | `#8a5a12` | `#e6bf7a` |
| 成功 | `success` | `#4b6f3d` | `#9ab889` |
| 警告 | `warning` | `#984b20` | `#f4a261` |
| 错误 | `error` | `#7c1b13` | `#ea928a` |

`editor` 管理编辑器表面与交互状态，
`syntax` 管理语法高亮。
字体、间距和布局由各应用单独维护。

具体映射见 [Token 使用指南](tokens/README.md)。

### 验证修改

先修改共享 Token，再手工同步受影响的应用主题。

准备 Python 3、Shell、`jq` 和 Git，在仓库根目录执行以下命令。

```bash
python3 scripts/validate.py
git diff --check
```

验证成功后会显示
`Inkshade cross-platform validation passed`。

最后在目标应用中检查实际显示效果。

## 致谢与许可

视觉灵感与主题参考来自
[Claude](https://claude.com)、
[Claude Warm](https://github.com/amm10090/claude-warm-obsidian-theme)、
[Lapis](https://github.com/YiNNx/typora-theme-lapis)、
[Minimal](https://github.com/kepano/obsidian-minimal)
和 [GitHub VS Code 主题](https://github.com/primer/github-vscode-theme)。

[MIT 许可](LICENSE) ·
[KAKARROT](https://github.com/kakarrot-dev) ·
[更新日志](changelog.md#更新日志) ·
[版本标签](https://github.com/kakarrot-dev/inkshade/tags) ·
[反馈问题](https://github.com/kakarrot-dev/inkshade/issues)
