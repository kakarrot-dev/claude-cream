<div align="center">
  <img src="img/brand/logo.svg" width="76" height="76" alt="Inkshade 标志" />
  <h1>Inkshade</h1>
  <p>白天用暖象牙，夜晚用炭灰。让代码、笔记和终端共享一套配色。</p>
  <p>
    <a href="https://github.com/kakarrot-dev/inkshade/tags"><img src="https://img.shields.io/github/v/tag/kakarrot-dev/inkshade?sort=semver&amp;label=Version&amp;style=flat-square&amp;labelColor=403d36&amp;color=8a5a12" alt="最新版本" /></a>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Ivory%20%2B%20Amber-b7791f?style=flat-square&amp;labelColor=403d36" alt="暖象牙与琥珀金配色" /></a>
    <a href="#界面预览"><img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="浅色与深色模式" /></a>
    <a href="themes"><img src="https://img.shields.io/badge/Assets-8%20families-29271d?style=flat-square&amp;labelColor=403d36" alt="8 类主题与素材" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT 许可" /></a>
  </p>
  <p>
    <a href="README.md">English</a> ·
    <a href="#安装">安装</a> ·
    <a href="#界面预览">界面预览</a> ·
    <a href="#设计-token">设计 Token</a> ·
    <a href="changelog.md#更新日志">更新日志</a>
  </p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/banner-dark.svg" />
    <img src="img/brand/banner-light.svg" width="1000" alt="选择主题，安装到本地，在明暗两种外观下对比文字、代码和选区。" />
  </picture>
</div>

## 安装

[下载 main 分支压缩包](https://github.com/kakarrot-dev/inkshade/archive/refs/heads/main.zip)或克隆仓库，按需安装其中一款主题即可。所有应用主题都能离线使用。更新前请备份自己改过的文件。

**从 Claude Cream 升级**时，保留旧文件，按下表安装并选择 Inkshade。请同步更新编辑器的配色覆盖项（如 `[Inkshade Dark]`）、Zed 的明暗主题名和 Ghostty 的 `theme` 配置。在 Obsidian 中重新应用 Style Settings 设置，把自定义 CSS 中的 `--claude-*` 变量改为 `--inkshade-*`。Codex 需重新导入两份文件。确认明暗模式都正常后再处理旧版备份。

| 应用与指南 | 需要的文件 | 如何启用 |
| --- | --- | --- |
| [Codex](themes/codex/README.md) | 分别复制两个文件的整行内容，保留 `codex-theme-v1:` 前缀 | 在「设置 → 外观」中分别导入[浅色](themes/codex/inkshade-light.theme)和[深色](themes/codex/inkshade-dark.theme)主题 |
| [Cursor / VS Code](themes/vscode/README.md) | 包含五种模式的[扩展目录](themes/vscode) | 执行 `Developer: Reload Window`，在 `Preferences: Color Theme` 中选择 `Inkshade` |
| [Zed](themes/zed/README.md) | 同时包含明暗两种外观的[主题文件](themes/zed/inkshade.json) | 在主题选择器中选择 `Inkshade Light` 或 `Inkshade Dark` |
| [Typora](themes/typora/README.md) | [三份 CSS](themes/typora)，包括隐藏的 `.inkshade-base.css` | 保存文稿并重启 Typora，选择 `Inkshade Light` 或 `Inkshade Dark` |
| [Obsidian](themes/obsidian/README.md) | 将[主题目录](themes/obsidian)装入要使用的知识库 | 在「设置 → 外观 → 主题」中选择 `Inkshade` |
| [Ghostty](themes/ghostty/README.md) | [两份终端色板](themes/ghostty) | 在现有配置中指定下方的明暗主题，重新加载配置 |

<details>
<summary><b>展开 macOS 和 Linux 安装命令</b></summary>

在仓库根目录执行所需应用的命令。支持 Windows 的应用可点击上表中的指南查看对应路径。

**Cursor / VS Code** · 使用 VS Code 时，将 `.cursor` 换成 `.vscode`。使用下方的 Inkshade 扩展目录，确认其中直接包含 `package.json`。

```bash
THEME="$HOME/.cursor/extensions/kakarrot.inkshade-1.0.0"
mkdir -p "$THEME"
cp -R themes/vscode/. "$THEME/"
```

**Zed**

```bash
mkdir -p "$HOME/.config/zed/themes"
cp themes/zed/inkshade.json "$HOME/.config/zed/themes/"
```

**Typora** · Linux 的目标目录为 `$HOME/.config/Typora/themes`。请保留文件名中的连字符。

```bash
THEME="$HOME/Library/Application Support/abnerworks.Typora/themes"
mkdir -p "$THEME"
cp themes/typora/*.css themes/typora/.inkshade-base.css "$THEME/"
```

**Obsidian** · 将示例路径换成已有的知识库路径。目录名要与 `manifest.json` 中的名称一致。

```bash
VAULT="/path/to/your/vault"
THEME="$VAULT/.obsidian/themes/Inkshade"
mkdir -p "$THEME"
cp -R themes/obsidian/. "$THEME/"
```

**Ghostty**

```bash
mkdir -p "$HOME/.config/ghostty/themes"
cp themes/ghostty/inkshade-light themes/ghostty/inkshade-dark "$HOME/.config/ghostty/themes/"
```

在 Ghostty 当前使用的配置文件里设置下面这一行。[完整配置示例](themes/ghostty/config.ghostty)还会改变快捷键和剪贴板行为，请按需合并。

```ini
theme = light:inkshade-light,dark:inkshade-dark
```

</details>

<details>
<summary>兼容性与字体</summary>

- Codex 需要支持自定义主题导入。编辑器扩展以 VS Code API 1.85 为最低版本，单独设置搜索命中文字颜色需要 1.90 或更高版本。Zed 使用 `v0.2.0` 主题格式。
- 写作与终端主题面向 Typora 1.5+、Obsidian 1.4.0+ 和 Ghostty 1.0+。终端需要图标字形时，可从 [Nerd Fonts](https://www.nerdfonts.com/font-downloads) 获取 JetBrainsMono Nerd Font Mono。
- 独立的网站色板使用 CSS `color-mix()`。

</details>

## 界面预览

### 写作与笔记

在两款应用中打开同一份 [Markdown 示例](markdown-showcase.md)。选中一段已有标注的文字，再搜索相同的词，看看能否分清这三种状态。缩窄窗口还可以检查表格的滚动效果。下图使用浏览器加载当前主题 CSS，左侧为浅色，右侧为深色。

| [Typora · 查看大图](img/typora-reading-preview.png) | [Obsidian · 查看大图](img/obsidian-reading-preview.png) |
| --- | --- |
| ![Typora 明暗模式下的标题、正文标注与代码](img/typora-reading-preview.png) | ![Obsidian 明暗模式下的笔记、提示块与代码](img/obsidian-reading-preview.png) |

### 代码与终端

日常编程可以从 **Inkshade** 和 **Inkshade Dark** 开始。希望夜间配色更柔和时，试试 **Dark Dimmed**。浅色和深色还各有一个 **High Contrast** 高对比版本。下图使用 Cursor 自带的 TextMate 语法渲染，编辑器的语言服务可能会调整部分颜色。

对照 [TypeScript 样例](themes/vscode/fixtures/visual-test.ts#L19-L24)，看第 20 行的搜索命中、第 22 行的当前行背景，以及第 23 行的选中表达式。

![在 Cursor 和 VS Code 的五种主题模式下对比同一段代码](img/editor-syntax-preview.png)

打开[编辑器样例](themes/vscode/fixtures/README.md)，对比搜索结果、选区与代码差异。在 Ghostty 中运行 [16 色测试](themes/ghostty/README.md#验证)，检查前景、背景和反显文字。

<details>
<summary>查看早期客户端实机截图</summary>

以下截图拍摄于本次页宽、窗口透明度和选区调整之前。

[Codex](img/screenshots/codex-light-dark.png) · [Cursor / VS Code](img/screenshots/cursor-vscode-light-dark.png) · [Zed](img/screenshots/zed-light-dark.png) · [Typora](img/screenshots/typora-light-dark.png) · [Obsidian](img/screenshots/obsidian-light-dark.png) · [Ghostty](img/screenshots/ghostty-light-dark.png)

</details>

## 设计 Token

浅色画布使用暖象牙色 `#f5f3e9`。光标和焦点环保留琥珀金 `#b7791f`，正文链接用更深的 `#8a5a12`。在炭灰色画布 `#2d2e2d` 上，强调色提亮到 `#e6bf7a`。中文正文优先使用苹方，代码优先使用 [JetBrains Mono](https://www.jetbrains.com/mono/)，缺少字体时使用本机后备字体。

修改主题时，先编辑[共享 Token](tokens/tokens.json)，再按[映射指南](tokens/README.md)手动同步受影响的明暗主题文件。使用 Python 3、Bash、`jq` 和 Git 运行以下检查，最后在目标应用中打开样例核对效果。

```bash
python3 scripts/validate.py
git diff --check
```

## 网站与图像素材

[网站色板](themes/website/README.md)单独保存博客配色。引入 [theme.css](themes/website/theme.css) 后，将根元素的 `data-theme` 设为 `light` 或 `dark` 即可切换。

[图像指南](themes/image-generation/README.md)收录了[插画](themes/image-generation/illustration-prompt-template.md)、[头像](themes/image-generation/avatar-prompt-template.md)和[壁纸](themes/image-generation/wallpaper-prompt-template.md)模板。网站插画为后续排版预留标题空间，[小红书封面](themes/image-generation/xhs-cover-guidelines.md)则把文字融入画面。

<details>
<summary>查看两张 AI 生成的小红书概念封面</summary>

| 「停」字成为路障 | 「先别跑」呼应起跑动作 |
| --- | --- |
| ![纸人跑向巨大的琥珀色「停」字](img/xhs/workflow-stop-block-v1.png) | ![起跑线上的纸人与上方的「先别跑」字样](img/xhs/workflow-stop-dialogue-v1.png) |

</details>

## 致谢与许可

视觉灵感与主题参考来自 [Claude](https://claude.com)、[Claude Warm](https://github.com/amm10090/claude-warm-obsidian-theme)、[Lapis](https://github.com/YiNNx/typora-theme-lapis)、[Minimal](https://github.com/kepano/obsidian-minimal) 和 [GitHub VS Code 主题](https://github.com/primer/github-vscode-theme)。

[MIT 许可](LICENSE) · [KAKARROT](https://github.com/kakarrot-dev) · [反馈问题](https://github.com/kakarrot-dev/inkshade/issues)
