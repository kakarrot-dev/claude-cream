<div align="center">
  <img src="img/brand/logo.svg" width="76" height="76" alt="Inkshade logo" />
  <h1>Inkshade</h1>
  <p>Warm ivory by day, charcoal by night. One palette for code, notes, and the terminal.</p>
  <p>
    <a href="https://github.com/kakarrot-dev/inkshade/tags"><img src="https://img.shields.io/github/v/tag/kakarrot-dev/inkshade?sort=semver&amp;label=Version&amp;style=flat-square&amp;labelColor=403d36&amp;color=8a5a12" alt="Latest version" /></a>
    <a href="tokens/tokens.json"><img src="https://img.shields.io/badge/Palette-Ivory%20%2B%20Amber-b7791f?style=flat-square&amp;labelColor=403d36" alt="Ivory and amber palette" /></a>
    <a href="#interface-preview"><img src="https://img.shields.io/badge/Mode-Light%20%2B%20Dark-2c6f75?style=flat-square&amp;labelColor=403d36" alt="Light and dark modes" /></a>
    <a href="themes"><img src="https://img.shields.io/badge/Assets-8%20families-29271d?style=flat-square&amp;labelColor=403d36" alt="8 asset families" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-4b6f3d?style=flat-square&amp;labelColor=403d36" alt="MIT License" /></a>
  </p>
  <p>
    <a href="README.zh-CN.md">简体中文</a> ·
    <a href="#install">Install</a> ·
    <a href="#interface-preview">Preview</a> ·
    <a href="#design-tokens">Design tokens</a> ·
    <a href="changelog.md">Changelog</a>
  </p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="img/brand/banner-en-dark.svg" />
    <img src="img/brand/banner-en-light.svg" width="1000" alt="Pick a theme, install it locally, then compare text, code and selections in both modes." />
  </picture>
</div>

## Install

[Download the main branch](https://github.com/kakarrot-dev/inkshade/archive/refs/heads/main.zip) or clone the repository. Each theme works offline and installs independently. Back up any files you have customized before updating.

**Upgrading from Claude Cream?** Install Inkshade alongside your old files and select it in each app. Update editor overrides such as `[Inkshade Dark]`, both Zed theme names and the Ghostty `theme` line. In Obsidian, reapply Style Settings and update custom CSS variables from `--claude-*` to `--inkshade-*`. Reimport both Codex files. Keep your backups until you have checked both modes.

| App and guide | What to install | How to enable it |
| --- | --- | --- |
| [Codex](themes/codex/README.md) | Copy the full line from each file, including `codex-theme-v1:` | In Settings → Appearance, import [Light](themes/codex/inkshade-light.theme) and [Dark](themes/codex/inkshade-dark.theme) separately |
| [Cursor / VS Code](themes/vscode/README.md) | The [extension folder](themes/vscode) with all five modes | Run `Developer: Reload Window`, then choose `Inkshade` in `Preferences: Color Theme` |
| [Zed](themes/zed/README.md) | One [theme family](themes/zed/inkshade.json) with both modes | Choose `Inkshade Light` or `Inkshade Dark` in the theme selector |
| [Typora](themes/typora/README.md) | All three [CSS files](themes/typora), including `.inkshade-base.css` | Save your work, restart Typora and choose `Inkshade Light` or `Inkshade Dark` |
| [Obsidian](themes/obsidian/README.md) | The [theme folder](themes/obsidian) inside each vault | Choose `Inkshade` under Settings → Appearance → Themes |
| [Ghostty](themes/ghostty/README.md) | Both [terminal palettes](themes/ghostty) | Add the theme line below to your existing config and reload Ghostty |

<details>
<summary><b>Copy commands for macOS and Linux</b></summary>

Run only the block for your app from the repository root. The linked guides include Windows paths where supported.

**Cursor / VS Code** · For VS Code, replace `.cursor` with `.vscode`. Use the Inkshade extension folder below. Its top level should contain `package.json`.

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

**Typora** · On Linux use `$HOME/.config/Typora/themes`. Keep the hyphens in the filenames.

```bash
THEME="$HOME/Library/Application Support/abnerworks.Typora/themes"
mkdir -p "$THEME"
cp themes/typora/*.css themes/typora/.inkshade-base.css "$THEME/"
```

**Obsidian** · Replace the example path with an existing vault. The folder name must match the name in `manifest.json`.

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

Set the following line in your active Ghostty config. The optional [full configuration](themes/ghostty/config.ghostty) also changes shortcuts and clipboard behavior. Merge only the settings you want.

```ini
theme = light:inkshade-light,dark:inkshade-dark
```

</details>

<details>
<summary>Compatibility and fonts</summary>

- Codex needs custom theme import. The editor extension targets VS Code API 1.85 or later. Separate text colors for search matches require 1.90 or later. Zed uses theme schema `v0.2.0`.
- The writing and terminal themes target Typora 1.5+, Obsidian 1.4.0+ and Ghostty 1.0+. For terminal glyphs, use JetBrainsMono Nerd Font Mono from [Nerd Fonts](https://www.nerdfonts.com/font-downloads).
- The standalone website palette uses CSS `color-mix()`.

</details>

## Interface preview

### Writing and notes

Open the [Markdown sample](markdown-showcase.md) in both apps. Select part of a highlighted sentence, search for the same words, then narrow the window to check table scrolling. These previews render the current CSS in a browser, with Light on the left and Dark on the right.

| [Typora · full size](img/typora-reading-preview.png) | [Obsidian · full size](img/obsidian-reading-preview.png) |
| --- | --- |
| ![Typora headings, highlighted prose, and code in light and dark modes](img/typora-reading-preview.png) | ![Obsidian notes, callouts, and code in light and dark modes](img/obsidian-reading-preview.png) |

### Code and terminal

Start with **Inkshade** or **Inkshade Dark**. For a quieter dark palette, try **Dark Dimmed**. Both light and dark modes also have a **High Contrast** variant. The comparison below uses Cursor’s TextMate grammars. Language services can change the colors you see in an editor.

In the [TypeScript sample](themes/vscode/fixtures/visual-test.ts#L19-L24), compare the search match on line 20, the current line at 22 and the selected expression on line 23.

![The same code in all five Cursor and VS Code modes](img/editor-syntax-preview.png)

Try the [editor samples](themes/vscode/fixtures/README.md) to compare search results, selections and diffs. In Ghostty, run the [16-color test](themes/ghostty/README.md#验证) to check foregrounds, backgrounds and reverse video.

<details>
<summary>Earlier client screenshots</summary>

These captures predate the latest changes to reading width, window opacity and selections.

[Codex](img/screenshots/codex-light-dark.png) · [Cursor / VS Code](img/screenshots/cursor-vscode-light-dark.png) · [Zed](img/screenshots/zed-light-dark.png) · [Typora](img/screenshots/typora-light-dark.png) · [Obsidian](img/screenshots/obsidian-light-dark.png) · [Ghostty](img/screenshots/ghostty-light-dark.png)

</details>

## Design tokens

The light canvas is warm ivory (`#f5f3e9`). Cursors and focus rings use amber (`#b7791f`), while links use a deeper shade (`#8a5a12`) for contrast. On charcoal (`#2d2e2d`), the accent brightens to `#e6bf7a`. The preferred fonts are PingFang SC for Chinese prose and [JetBrains Mono](https://www.jetbrains.com/mono/) for code, with local fallbacks.

To change a theme, edit [the shared tokens](tokens/tokens.json) first. Follow the [mapping guide](tokens/README.md) to update the affected files in both modes by hand. Run the checks below with Python 3, Bash, `jq` and Git, then inspect the samples in the target app.

```bash
python3 scripts/validate.py
git diff --check
```

## Website and artwork

The [website palette](themes/website/README.md) is an independent snapshot of the blog colors. Import [theme.css](themes/website/theme.css) and switch the root element’s `data-theme` between `light` and `dark`.

The [image guides](themes/image-generation/README.md) cover [illustrations](themes/image-generation/illustration-prompt-template.md), [avatars](themes/image-generation/avatar-prompt-template.md) and [wallpapers](themes/image-generation/wallpaper-prompt-template.md). Website illustrations leave room for a separate headline. [Xiaohongshu covers](themes/image-generation/xhs-cover-guidelines.md) incorporate lettering into the scene.

<details>
<summary>Two AI-generated Xiaohongshu cover studies</summary>

| A character as an obstacle | Dialogue at the starting line |
| --- | --- |
| ![Paper runners approaching a large amber 停 character](img/xhs/workflow-stop-block-v1.png) | ![The words 先别跑 above paper runners waiting to start](img/xhs/workflow-stop-dialogue-v1.png) |

</details>

## Credits and license

Inspired by [Claude](https://claude.com), [Claude Warm](https://github.com/amm10090/claude-warm-obsidian-theme), [Lapis](https://github.com/YiNNx/typora-theme-lapis), [Minimal](https://github.com/kepano/obsidian-minimal) and [GitHub’s VS Code themes](https://github.com/primer/github-vscode-theme).

[MIT license](LICENSE) · [KAKARROT](https://github.com/kakarrot-dev) · [Report an issue](https://github.com/kakarrot-dev/inkshade/issues)
