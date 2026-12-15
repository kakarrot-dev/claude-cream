<div align="center">
  <img src="img/brand/logo.svg" width="88" height="88" alt="Claude Cream Logo" />
  <h1>Claude Cream</h1>
  <p><b>给编辑器、笔记和终端配一套暖象牙与炭灰主题。</b></p>
  <p>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Ivory%20%2B%20Amber-b7791f?style=flat-square&amp;labelColor=403d36" alt="Ivory and amber palette" /></a>
    <img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="Light and dark modes" />
    <img src="https://img.shields.io/badge/Assets-8%20families-29271d?style=flat-square&amp;labelColor=403d36" alt="8 asset families" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT License" /></a>
  </p>
  <p><a href="README.md">English</a> · <a href="#安装">安装</a> · <a href="#界面预览">实机预览</a> · <a href="#设计-token">设计 Token</a></p>
</div>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/banner-dark.svg" />
    <img src="img/brand/banner-light.svg" width="1000" alt="选择 Claude Cream 主题，安装到本地，切换外观检查文字与代码" />
  </picture>
</div>

## 选一个常用工具开始

只需安装自己要用的那一项。下面六类工具主题共享 [设计 Token](tokens/tokens.json)。如果想先看文字、表格和代码的效果，可以打开[示例文档](markdown-showcase.md)，对照[明暗主题截图](#界面预览)。

| 使用场景 | 主题与安装说明 | 需要的文件 |
| --- | --- | --- |
| 编程助手 | [Codex](themes/codex/README.md) | 分别导入浅色与深色的 `.theme` 内容 |
| 代码编辑 | [Cursor / VS Code](themes/vscode/README.md) · [Zed](themes/zed/README.md) | 前者共用五种模式的扩展，后者使用一个主题族 JSON |
| 写作与笔记 | [Typora](themes/typora/README.md) · [Obsidian](themes/obsidian/README.md) | Typora 需要两份 CSS 和隐藏的基础样式，Obsidian 使用完整主题目录 |
| 终端 | [Ghostty](themes/ghostty/README.md) | 复制两份主题文件，在现有配置中指定主题 |

另有两类可独立使用的资料。[Website](themes/website/README.md) 保存博客早期的配色快照。[Image Generation](themes/image-generation/README.md) 收录插画、头像、壁纸和小红书封面规范。

## 界面预览

本节均为真实客户端截图，左侧为 Light，右侧为 Dark。画面已裁去项目侧栏、个人路径与账号信息。

### Codex

![Codex 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/codex-light-dark.png)

### Cursor / VS Code

![Cursor 与 VS Code 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/cursor-vscode-light-dark.png)

### Zed

![Zed 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/zed-light-dark.png)

### Typora

![Typora 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/typora-light-dark.png)

### Obsidian

![Obsidian 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/obsidian-light-dark.png)

### Ghostty

![Ghostty 的 Claude Cream Light 与 Dark 主题对照](img/screenshots/ghostty-light-dark.png)

## XHS 封面效果

两张来自 XHS Studio 的 AI 生成概念封面，使用暖象牙、炭黑与琥珀色。文字参与场景表达：“停”成为实体焦点，“先别跑”与起跑动作呼应。制作方法见 [XHS 封面约束](themes/image-generation/xhs-cover-guidelines.md)。

| 字形参与场景 | 对话呼应动作 |
| --- | --- |
| ![巨型琥珀色“停”字与画笔、纸人跑道共同构成的 XHS 封面](img/xhs/workflow-stop-block-v1.png) | ![“先别跑”展示字与起跑纸人动作呼应的 XHS 封面](img/xhs/workflow-stop-dialogue-v1.png) |

## 目录结构

```
claude-cream/
├── themes/
│   ├── codex/               # Codex Light + Dark 可导入主题
│   ├── typora/              # Markdown 写作 Light + Dark 主题
│   ├── obsidian/            # 知识库双模式主题
│   ├── ghostty/             # 终端调色板与 Ghostty 配置
│   ├── vscode/              # Cursor / VS Code 五模式主题
│   ├── zed/                 # Zed Light + Dark 本地主题
│   ├── website/             # Website 色彩主题（Light + Dark）
│   └── image-generation/    # 插画、头像、壁纸与 XHS 封面规范
├── img/
│   ├── brand/               # 项目 Logo 与横幅
│   ├── screenshots/         # 客户端 Light / Dark 实机截图
│   └── xhs/                 # AI 生成的 XHS 概念封面样例
├── tokens/                  # 跨平台共享设计 token（单一真源）
└── scripts/                 # 无依赖跨平台校验
```

### 设计 Token

浅色画布用 `#f5f3e9`，按钮和焦点环用琥珀金 `#b7791f`，小字号链接用更深的 `#8a5a12`。深色画布用 `#2d2e2d`，强调色提亮到 `#e6bf7a`。详见 [Token 分组与映射](tokens/README.md)。

| 分组 | 说明 |
|---|---|
| `colors.light` / `colors.dark` | 每种模式 28 个语义色变量 |
| `editor.*` | 五模式编辑器表面、状态、焦点、选区与 Diff |
| `typography` | 字体栈 + 字号 + 行高 |
| `spacing` / `rounded` | 间距 8 档 + 圆角 6 档 |
| `syntax.*` | 五模式代码高亮语义色 |

`tokens/tokens.json` 通过手工映射驱动 Codex、Cursor / VS Code、Zed、Typora、Obsidian 与 Ghostty。`themes/website` 独立保存博客色板快照，`themes/image-generation` 将 Website 视觉语言转化为可复用的图像生成规则。

## 安装

在仓库根目录执行对应平台的命令。首次安装后，切换明暗外观，检查正文链接、选区与代码高亮。

### Codex

进入 Codex → 设置 → 外观，将 [`themes/codex/claude-cream-light.theme`](themes/codex/claude-cream-light.theme) 与 [`themes/codex/claude-cream-dark.theme`](themes/codex/claude-cream-dark.theme) 的完整内容分别导入浅色和深色主题。详细说明见 [`themes/codex/README.md`](themes/codex/README.md)。

### Cursor / VS Code

下面以 macOS 和 Linux 上的 Cursor 为例。使用 VS Code 时把路径中的 `.cursor` 换成 `.vscode`。

```bash
THEME="$HOME/.cursor/extensions/kakarrot.claude-cream-1.0.0"
mkdir -p "$THEME"
cp -R themes/vscode/. "$THEME/"
```

执行 `Developer: Reload Window`，然后在 `Preferences: Color Theme` 中选择五种 Claude Cream 主题之一。GitHub 下载、VS Code、Windows、更新和验证说明见 [`themes/vscode/README.md`](themes/vscode/README.md)。无需 npm、`.vsix` 或扩展市场。

### Zed

```bash
mkdir -p "$HOME/.config/zed/themes"
cp themes/zed/claude-cream.json "$HOME/.config/zed/themes/"
```

打开 Zed Theme Selector，选择 `Claude Cream Light` 或 `Claude Cream Dark`。系统外观联动和 Windows 安装方式见 [`themes/zed/README.md`](themes/zed/README.md)。

### Typora

```bash
# macOS
cp themes/typora/*.css themes/typora/.claude-theme-base.css \
  "$HOME/Library/Application Support/abnerworks.Typora/themes/"
```

Windows：`%APPDATA%\Typora\themes\` &middot; Linux：`~/.config/Typora/themes/`

> 主题文件名必须用**连字符**，否则 Typora 无法加载。
>
> 复制前请保存已打开的文档，复制后手动重启 Typora。

### Obsidian

```bash
VAULT="/path/to/your/vault"
mkdir -p "$VAULT/.obsidian/themes/Claude Cream"
cp -R themes/obsidian/. "$VAULT/.obsidian/themes/Claude Cream/"
```

进入 Obsidian &rarr; 设置 &rarr; 外观 &rarr; 主题 &rarr; 选择 Claude Cream。深色模式跟随 Obsidian 原生切换联动。

配合 [Style Settings](obsidian://show-plugin?id=obsidian-style-settings) 插件可额外自定义。

### Ghostty

```bash
mkdir -p "$HOME/.config/ghostty/themes"
cp themes/ghostty/claude-cream-light themes/ghostty/claude-cream-dark \
  "$HOME/.config/ghostty/themes/"
```

在现有 `~/.config/ghostty/config` 中加入下列配置，然后重启 Ghostty：

```ini
theme = light:claude-cream-light,dark:claude-cream-dark
```

可选的 [`config.ghostty`](themes/ghostty/config.ghostty) 是一份完整的个人化配置。请先检查并按需合并，不要直接覆盖现有配置。

### Website

在网站样式入口引入独立色彩主题：

```css
@import "./themes/website/theme.css";
```

使用 `html[data-theme="light"]` 与 `html[data-theme="dark"]` 切换模式。适用范围和来源见 [`themes/website/README.md`](themes/website/README.md)。

### Image Generation

组合使用 [`themes/image-generation/illustration-prompt-template.md`](themes/image-generation/illustration-prompt-template.md) 与 [`themes/image-generation/style.json`](themes/image-generation/style.json)，生成与 Website 一致的封面和编辑插画。同一目录还提供[个人社交头像](themes/image-generation/avatar-prompt-template.md)和[桌面或移动端壁纸](themes/image-generation/wallpaper-prompt-template.md)提示词。

小红书（XHS）封面使用[专属制作约束](themes/image-generation/xhs-cover-guidelines.md)：准确文案与图像共同构图，保留 Claude Cream 品牌色，并检查整图与缩略图。XHS 封面允许生成展示字，网站插画继续使用无字底图。

可在 [XHS 封面规范分支](https://github.com/kakarrot-dev/claude-cream/tree/codex/xhs-cover-guidelines) 查看规范和两张[概念封面](#xhs-封面效果)。它们在首个稳定版 [v1.0.0](https://github.com/kakarrot-dev/claude-cream/releases/tag/v1.0.0) 发布后加入。

每个主题目录均提供独立 README，说明安装、映射关系与验证方式。

## 校验

修改 Token 或主题后运行无依赖跨平台校验：

```bash
python3 scripts/validate.py
git diff --check
```

## 设计原则

1. **暖色优先** &mdash; 刻意选择暖色调，不做冷灰白
2. **克制衬线** &mdash; PingFang SC 足以撑起编辑气质，避免 Windows/Linux 崩坏
3. **本地优先** &mdash; 所有配置离线可用，不依赖付费字体或云服务
4. **真源边界清晰** &mdash; 编辑器与终端共享 Token 位于 `tokens/`，Website 与 Image Generation 各自记录来源
5. **精简自定义** &mdash; 只暴露真正常用的选项：页宽、字号、主色

## 环境要求

| 平台 | 最低版本 | 备注 |
|---|---|---|
| Codex | 支持自定义主题导入 | 浅色与深色需分别导入 |
| Typora | 1.5+ | Windows / macOS / Linux |
| Obsidian | 1.4.0+ | 全平台 |
| Ghostty | 1.0+ | macOS / Linux |
| Cursor / VS Code | VS Code API 1.85+ | 两者共用主题扩展 |
| Zed | 支持本地主题 schema v0.2.0 | 单个主题族包含 Light + Dark |
| Website 主题 | 现代浏览器 | 需要支持 `color-mix()` |
| macOS | 12+ | PingFang SC 系统字体 |

**字体**：
- 正文：PingFang SC（macOS 系统自带；Windows/Linux 使用系统 fallback）
- 代码：JetBrains Mono（Typora 已内嵌；Ghostty/Obsidian 需系统安装，推荐 [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads)）

## 贡献

个人配置项目，PR 谨慎接受。欢迎 Issue 讨论设计选择、报告 Bug、提出新平台适配建议。

## 许可证

MIT &mdash; 详见 [LICENSE](./LICENSE)。

## 致谢

- 视觉系统灵感来自 [Anthropic Claude](https://claude.com)
- 参考主题：[amm10090/claude-warm-obsidian-theme](https://github.com/amm10090/claude-warm-obsidian-theme) &middot; [YiNNx/typora-theme-lapis](https://github.com/YiNNx/typora-theme-lapis) &middot; [kepano/obsidian-minimal](https://github.com/kepano/obsidian-minimal) &middot; [primer/github-vscode-theme](https://github.com/primer/github-vscode-theme)
- 字体：[JetBrains Mono](https://www.jetbrains.com/mono/)（OFL 1.1）
- README 标识和明暗流程图沿用 [Claude Cream 色板](tokens/tokens.json)

---

用 &#x2615; + 琥珀金制作 by [KAKARROT](https://github.com/kakarrot-dev)
