<div align="center">
  <img src="img/brand/logo.svg" width="76" height="76" alt="Inkshade logo" />
  <h1>Inkshade</h1>
  <p>Use warm ivory by day and charcoal at night for code, notes and terminal output.</p>
  <p>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Warm-8a5a12?style=flat-square&amp;labelColor=403d36" alt="Warm color palette" /></a>
    <a href="#check-your-theme"><img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="Light and dark modes" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT License" /></a>
  </p>
  <p>
    English · <a href="README.zh-CN.md">简体中文</a><br>
    <a href="#install">Install</a> ·
    <a href="#check-your-theme">Samples</a> ·
    <a href="#design-tokens">Tokens</a> ·
    <a href="changelog.md">Changelog</a>
  </p>
</div>

## Install

[Download the ZIP from main](https://github.com/kakarrot-dev/inkshade/archive/refs/heads/main.zip)
and extract it. Choose your app below. Each theme works offline.

Back up any files you have customized before updating.

| App | Theme files | Installation |
| --- | --- | --- |
| Codex | [Light](themes/codex/inkshade-light.theme) · [Dark](themes/codex/inkshade-dark.theme) | [Import both themes](themes/codex/README.md) |
| Cursor / VS Code | [Five editor themes](themes/vscode) | [Install the extension folder](themes/vscode/README.md) |
| Zed | [Light and Dark](themes/zed/inkshade.json) | [Install the theme family](themes/zed/README.md) |
| Typora | [Three CSS files](themes/typora) | [Install the stylesheets](themes/typora/README.md) |
| Obsidian | [Theme folder](themes/obsidian) | [Install in your vault](themes/obsidian/README.md) |
| Ghostty | [Light and dark palettes](themes/ghostty) | [Configure automatic switching](themes/ghostty/README.md) |

### Quick start with Codex

1. Open the [light theme](themes/codex/inkshade-light.theme).
2. Copy the entire line, including `codex-theme-v1:`.
3. In Settings → Appearance, import it as your light theme.
4. Repeat with the [dark theme](themes/codex/inkshade-dark.theme).
5. Switch between appearances to check the sidebar and text colors.

The light theme uses warm ivory. The dark theme uses charcoal.

### Installation notes

- Cursor and VS Code share one extension. Reuse the matching
  extension directory when updating an existing installation.
- Typora requires `.inkshade-base.css` alongside both theme files.
- Obsidian themes are installed separately in each vault.
- Ghostty needs only the two palettes and the following setting
  in your existing configuration.

```ini
theme = light:inkshade-light,dark:inkshade-dark
```

The optional [Ghostty configuration](themes/ghostty/config.ghostty)
also changes shortcuts, fonts and clipboard behavior.

<details>
<summary>Compatibility and fonts</summary>

- Codex requires custom theme import.
- The editor extension targets VS Code API 1.85 or later.
  Separate search match text colors require 1.90 or later.
- Zed uses theme schema `v0.2.0`.
- The writing and terminal themes target Typora 1.5+,
  Obsidian 1.4.0+ and Ghostty 1.0+.
- Preferred fonts are PingFang SC and
  [JetBrains Mono](https://www.jetbrains.com/mono/).
  For terminal glyphs, see [Nerd Fonts](https://www.nerdfonts.com/font-downloads).

</details>

## Check your theme

Switch between light and dark modes. Check that background,
text and selection colors change together.

| App | What to check |
| --- | --- |
| Codex | Sidebar text and added or removed lines in a diff |
| Cursor / VS Code / Zed | [Code samples](themes/vscode/fixtures/README.md), search matches and selections |
| Typora / Obsidian | [Markdown sample](themes/vscode/fixtures/visual-test.md), headings, quotes, tables and code blocks |
| Ghostty | [ANSI 16-color test](themes/ghostty/README.md#验证), selections and cursor readability |

Cursor and VS Code include five modes.

- Inkshade
- Inkshade Dark
- Inkshade Dark Dimmed
- Inkshade High Contrast
- Inkshade Dark High Contrast

## Design tokens

Reuse the palette in your own projects by reading `colors.light`
and `colors.dark` from [tokens.json](tokens/tokens.json).

Each mode contains 33 matching color fields.

| Role | Token | Light | Dark |
| --- | --- | --- | --- |
| Canvas | `canvas` | `#f5f3e9` | `#2d2e2d` |
| Body text | `body` | `#403d36` | `#ddd9cd` |
| Secondary text | `muted` | `#625d52` | `#bbb6a8` |
| Hints | `muted-soft` | `#726b5e` | `#a39e93` |
| Primary accent | `primary` | `#b7791f` | `#e6bf7a` |
| Links | `text-accent` | `#8a5a12` | `#e6bf7a` |
| Success | `success` | `#4b6f3d` | `#9ab889` |
| Warning | `warning` | `#984b20` | `#f4a261` |
| Error | `error` | `#7c1b13` | `#ea928a` |

The `editor` group defines editor surfaces and interaction states.
The `syntax` group defines syntax highlighting.
Each application manages its own typography and layout.

See the [token mapping guide](tokens/README.md) for details.

### Validate changes

Edit the shared tokens first, then update the affected theme files
by hand. From the repository root, run the following checks with
Python 3, a shell, `jq` and Git.

```bash
python3 scripts/validate.py
git diff --check
```

A successful validation ends with
`Inkshade cross-platform validation passed`.

Inspect the affected themes in their target applications afterward.

## Credits and license

Inspired by [Claude](https://claude.com),
[Claude Warm](https://github.com/amm10090/claude-warm-obsidian-theme),
[Lapis](https://github.com/YiNNx/typora-theme-lapis),
[Minimal](https://github.com/kepano/obsidian-minimal)
and [GitHub’s VS Code themes](https://github.com/primer/github-vscode-theme).

[MIT license](LICENSE) ·
[KAKARROT](https://github.com/kakarrot-dev) ·
[Changelog](changelog.md) ·
[Tags](https://github.com/kakarrot-dev/inkshade/tags) ·
[Report an issue](https://github.com/kakarrot-dev/inkshade/issues)
