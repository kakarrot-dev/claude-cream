<div align="center">
  <img src="img/brand/logo.svg" width="88" height="88" alt="Claude Cream Logo" />
  <h1>Claude Cream</h1>
  <p><b>Warm ivory and charcoal themes for coding, writing, and the terminal.</b></p>
  <p>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Ivory%20%2B%20Amber-b7791f?style=flat-square&amp;labelColor=403d36" alt="Ivory and amber palette" /></a>
    <img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="Light and dark modes" />
    <img src="https://img.shields.io/badge/Assets-8%20families-29271d?style=flat-square&amp;labelColor=403d36" alt="8 asset families" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT License" /></a>
  </p>
  <p><a href="README.zh-CN.md">中文版</a> · <a href="#install">Install</a> · <a href="#interface-preview">Screenshots</a> · <a href="#design-tokens">Design tokens</a></p>
</div>

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/banner-en-dark.svg" />
    <img src="img/brand/banner-en-light.svg" width="1000" alt="Choose a Claude Cream theme, install it locally and compare text and code in both modes" />
  </picture>
</div>

## Pick a tool

Install just the theme you need. Six tool families share the same [design tokens](tokens/tokens.json). To compare prose, tables, and code in both modes, open the [Markdown sample](markdown-showcase.md) and check the [screenshots](#interface-preview).

| Use | Themes and setup | Files to use |
| --- | --- | --- |
| Coding assistant | [Codex](themes/codex/README.md) | Import the contents of the Light and Dark `.theme` files separately |
| Code editors | [Cursor / VS Code](themes/vscode/README.md) · [Zed](themes/zed/README.md) | One five-mode extension for Cursor and VS Code, one theme family JSON file for Zed |
| Writing and notes | [Typora](themes/typora/README.md) · [Obsidian](themes/obsidian/README.md) | Two stylesheets and a hidden base stylesheet for Typora, the full theme directory for Obsidian |
| Terminal | [Ghostty](themes/ghostty/README.md) | Copy both theme files and select them in your existing config |

Two other collections stand on their own. [Website](themes/website/README.md) preserves an earlier blog palette. [Image Generation](themes/image-generation/README.md) covers illustrations, avatars, wallpapers, and Xiaohongshu covers.

## Interface Preview

Images in this section are real client screenshots. Light is shown on the left and Dark on the right. Project sidebars, personal paths, and account details have been cropped out.

### Codex

![Claude Cream Light and Dark themes in Codex](img/screenshots/codex-light-dark.png)

### Cursor / VS Code

![Claude Cream Light and Dark themes in Cursor and VS Code](img/screenshots/cursor-vscode-light-dark.png)

### Zed

![Claude Cream Light and Dark themes in Zed](img/screenshots/zed-light-dark.png)

### Typora

![Claude Cream Light and Dark themes in Typora](img/screenshots/typora-light-dark.png)

### Obsidian

![Claude Cream Light and Dark themes in Obsidian](img/screenshots/obsidian-light-dark.png)

### Ghostty

![Claude Cream Light and Dark themes in Ghostty](img/screenshots/ghostty-light-dark.png)

## XHS Cover Examples

Two AI-generated concept covers from XHS Studio, using warm ivory, charcoal, and amber. Lettering participates in the scene: “停” (stop) becomes a physical focal point, while “先别跑” (hold off on running) echoes the starting-line action. See the [XHS cover guidelines](themes/image-generation/xhs-cover-guidelines.md).

| Lettering as a scene element | Dialogue and action |
| --- | --- |
| ![XHS cover with a large amber stop character, a brush, and paper runners](img/xhs/workflow-stop-block-v1.png) | ![XHS cover pairing bold dialogue lettering with paper runners at a starting line](img/xhs/workflow-stop-dialogue-v1.png) |

## What's Inside

```
claude-cream/
├── themes/
│   ├── codex/               # Importable Codex Light + Dark themes
│   ├── typora/              # Light + Dark Markdown writing theme
│   ├── obsidian/            # Dual-mode knowledge-base theme
│   ├── ghostty/             # Terminal palettes + Ghostty config
│   ├── vscode/              # Five Cursor / VS Code themes
│   ├── zed/                 # Zed Light + Dark local theme
│   ├── website/             # Website Light + Dark color theme
│   └── image-generation/    # Illustration, avatar, wallpaper, and XHS cover guides
├── img/
│   ├── brand/               # Project logo and banner
│   ├── screenshots/         # Real Light / Dark client screenshots
│   └── xhs/                 # AI-generated XHS concept cover examples
├── tokens/                  # Shared design tokens, single source of truth
└── scripts/                 # Dependency-free cross-platform validation
```

### Design Tokens

On warm ivory (`#f5f3e9`), controls use amber (`#b7791f`) and inline links use a deeper shade (`#8a5a12`). In dark mode, the canvas switches to charcoal (`#2d2e2d`) and accents brighten to `#e6bf7a`. See the [token mapping guide](tokens/README.md).

| Group | Description |
|---|---|
| `colors.light` / `colors.dark` | 28 semantic color variables per mode |
| `editor.*` | Five-mode editor surfaces, states, focus, selection, and Diff |
| `typography` | Font stacks, sizes, line heights |
| `spacing` / `rounded` | 8 spacing steps + 6 border-radius steps |
| `syntax.*` | Five-mode syntax highlighting tokens |

`tokens/tokens.json` drives Codex, Cursor / VS Code, Zed, Typora, Obsidian, and Ghostty through manual mapping. `themes/website` is a separately managed snapshot of the blog palette, while `themes/image-generation` turns that website language into reusable image-generation rules.

## Install

Run the commands for your tool from the repository root. Switch between light and dark modes to check links, selections, and syntax highlighting.

### Codex

Import the complete contents of [`themes/codex/claude-cream-light.theme`](themes/codex/claude-cream-light.theme) and [`themes/codex/claude-cream-dark.theme`](themes/codex/claude-cream-dark.theme) into their matching sections under Codex → Settings → Appearance. See [`themes/codex/README.md`](themes/codex/README.md) for details.

### Cursor / VS Code

For Cursor on macOS or Linux, use the path below. For VS Code, replace `.cursor` with `.vscode`.

```bash
THEME="$HOME/.cursor/extensions/kakarrot.claude-cream-1.0.0"
mkdir -p "$THEME"
cp -R themes/vscode/. "$THEME/"
```

Run `Developer: Reload Window`, then select one of the five Claude Cream themes from `Preferences: Color Theme`. The GitHub download, VS Code, Windows, update, and validation instructions are in [`themes/vscode/README.md`](themes/vscode/README.md). No npm, `.vsix`, or marketplace installation is required.

### Zed

```bash
mkdir -p "$HOME/.config/zed/themes"
cp themes/zed/claude-cream.json "$HOME/.config/zed/themes/"
```

Open Zed's Theme Selector and choose `Claude Cream Light` or `Claude Cream Dark`. System-mode settings and Windows installation are documented in [`themes/zed/README.md`](themes/zed/README.md).

### Typora

```bash
# macOS
cp themes/typora/*.css themes/typora/.claude-theme-base.css \
  "$HOME/Library/Application Support/abnerworks.Typora/themes/"
```

Windows: `%APPDATA%\Typora\themes\` &middot; Linux: `~/.config/Typora/themes/`

> Theme file names must use **hyphens** — Typora rejects underscores.
>
> Save open documents and restart Typora manually after copying the files.

### Obsidian

```bash
VAULT="/path/to/your/vault"
mkdir -p "$VAULT/.obsidian/themes/Claude Cream"
cp -R themes/obsidian/. "$VAULT/.obsidian/themes/Claude Cream/"
```

Then: Settings &rarr; Appearance &rarr; Themes &rarr; Claude Cream. Dark mode follows Obsidian's native toggle.

Works with the [Style Settings](obsidian://show-plugin?id=obsidian-style-settings) plugin for extra customization.

### Ghostty

```bash
mkdir -p "$HOME/.config/ghostty/themes"
cp themes/ghostty/claude-cream-light themes/ghostty/claude-cream-dark \
  "$HOME/.config/ghostty/themes/"
```

Add this line to your existing `~/.config/ghostty/config`, then restart Ghostty:

```ini
theme = light:claude-cream-light,dark:claude-cream-dark
```

The optional [`config.ghostty`](themes/ghostty/config.ghostty) is a complete opinionated configuration. Review and merge the settings you want instead of replacing your existing config.

### Website

Import the standalone color theme into a website stylesheet:

```css
@import "./themes/website/theme.css";
```

Switch modes with `html[data-theme="light"]` and `html[data-theme="dark"]`. See [`themes/website/README.md`](themes/website/README.md) for scope and source.

### Image Generation

Use [`themes/image-generation/illustration-prompt-template.md`](themes/image-generation/illustration-prompt-template.md) with [`themes/image-generation/style.json`](themes/image-generation/style.json) to create covers and editorial images that match the website. The same directory also includes prompts for [personal social avatars](themes/image-generation/avatar-prompt-template.md) and [desktop or mobile wallpapers](themes/image-generation/wallpaper-prompt-template.md).

For Xiaohongshu (XHS) covers, follow the [cover guidelines](themes/image-generation/xhs-cover-guidelines.md): design accurate copy and imagery together, keep the Claude Cream palette, and inspect both the full image and a thumbnail. XHS covers may include generated lettering; website illustrations remain text-free.

The guide and the two [cover examples](#xhs-cover-examples) are available on the [XHS cover guidelines branch](https://github.com/kakarrot-dev/claude-cream/tree/codex/xhs-cover-guidelines). They were added after the first stable release, [v1.0.0](https://github.com/kakarrot-dev/claude-cream/releases/tag/v1.0.0).

Each theme folder contains its own README with installation, mapping, and validation notes.

## Validate

Run the dependency-free cross-platform checks after changing tokens or themes:

```bash
python3 scripts/validate.py
git diff --check
```

## Design Principles

1. **Warm over cool** &mdash; deliberate warmth; no sterile gray or cold white
2. **Serif restraint** &mdash; PingFang SC carries enough character; avoids serif font fallback issues on Windows/Linux
3. **Local-first** &mdash; all assets work offline; no paid fonts, no cloud dependencies
4. **Clear sources of truth** &mdash; shared editor and terminal tokens stay in `tokens/`; Website and Image Generation keep their own documented sources
5. **Minimal customization** &mdash; expose only what matters: page width, font size, accent color

## Requirements

| Platform | Minimum | Notes |
|---|---|---|
| Codex | Supports custom theme import | Import Light and Dark separately |
| Typora | 1.5+ | Windows / macOS / Linux |
| Obsidian | 1.4.0+ | All platforms |
| Ghostty | 1.0+ | macOS / Linux |
| Cursor / VS Code | VS Code API 1.85+ | Shared theme extension |
| Zed | Supports local themes schema v0.2.0 | Light + Dark in one theme family |
| Website theme | Modern browser | Requires `color-mix()` support |
| macOS | 12+ | PingFang SC system font |

**Fonts**:
- Prose: PingFang SC (built into macOS; system fallback on Windows/Linux)
- Code: JetBrainsMono Nerd Font Mono (install locally; [Nerd Fonts](https://www.nerdfonts.com/font-downloads) recommended)

## Contributing

This is a personal config project, so PRs are reviewed selectively. Issues and design discussions are welcome.

## License

MIT &mdash; see [LICENSE](./LICENSE).

## Credits

- Visual system inspired by [Anthropic Claude](https://claude.com)
- Reference themes: [amm10090/claude-warm-obsidian-theme](https://github.com/amm10090/claude-warm-obsidian-theme) &middot; [YiNNx/typora-theme-lapis](https://github.com/YiNNx/typora-theme-lapis) &middot; [kepano/obsidian-minimal](https://github.com/kepano/obsidian-minimal) &middot; [primer/github-vscode-theme](https://github.com/primer/github-vscode-theme)
- Font: [JetBrains Mono](https://www.jetbrains.com/mono/) (OFL 1.1)
- The README logo and diagrams use the [Claude Cream palette](tokens/tokens.json).

---

Made with &#x2615; + amber by [KAKARROT](https://github.com/kakarrot-dev)
