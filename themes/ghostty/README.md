# Inkshade for Ghostty

面向终端与 AI CLI 长文本阅读的暖色 Light / Dark 主题，并提供一份可选的 Ghostty 完整配置参考。

## 文件

| 文件 | 用途 |
|---|---|
| `inkshade-light` | Light 调色板与 ANSI 16 色 |
| `inkshade-dark` | Dark 调色板与 ANSI 16 色 |
| `config.ghostty` | 字体、窗口、滚动、剪贴板和快捷键配置 |

## 安装

```bash
mkdir -p "$HOME/.config/ghostty/themes"
cp themes/ghostty/inkshade-light themes/ghostty/inkshade-dark \
  "$HOME/.config/ghostty/themes/"
```

在现有 `~/.config/ghostty/config` 中加入：

```ini
theme = light:inkshade-light,dark:inkshade-dark
```

重启 Ghostty 后，配色会随系统外观切换，无需安装整份配置。

可选的 `config.ghostty` 使用不透明背景和主题选区，保留字体原有粗细，单元格高度增加 25%。终端程序读取剪贴板前会询问，粘贴可能触发命令执行的内容时会提示确认。该文件还包含个人快捷键，请按需合并，避免覆盖已有配置。

## 设计映射

- 背景、前景、光标和主要 ANSI 颜色取自 `tokens/tokens.json`。Light 使用暖象牙背景，Dark 使用暖炭灰背景。
- 块状光标使用 `text-accent` 作底色，光标下的文字用 `on-primary`。
- ANSI 3（Yellow）使用 `warning`，ANSI 6（Cyan）使用 `accent-teal`。ANSI 4（Blue）与 Cursor、VS Code 和 Zed 的集成终端保持一致。
- ANSI 0、7、15 保留黑白层次，供背景和反显使用。两套主题均设置 [`minimum-contrast = 3`](https://ghostty.org/docs/config/reference#minimum-contrast)，由 Ghostty 动态调整低对比度文字。用户配置中的同名设置优先。
- 推荐安装 JetBrainsMono Nerd Font Mono。

## 验证

重启 Ghostty，确认配置无解析错误。分别在浅色和深色下用 Bash 或 Zsh 运行以下命令，检查 16 色前景、背景和反显中的文字是否清晰。

```bash
for i in {0..15}; do
  printf '\033[38;5;%dm%2d 前景\033[0m  \033[48;5;%dm 背景 \033[0m  \033[7;38;5;%dm 反显 \033[0m\n' "$i" "$i" "$i" "$i"
done
```

拖选几行彩色输出，确认选区使用主题配色，再检查光标和长文本滚动。
