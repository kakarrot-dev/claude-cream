# Inkshade Repository Guidelines

## 项目定位

Inkshade 为 Codex、Cursor / VS Code、Zed、Typora、Obsidian 和 Ghostty 提供暖色明暗主题及一份共享色彩 Token。
各应用可以独立安装、离线使用。通过文件复制或客户端导入安装，保持现有分发方式。
不主动引入包管理器、构建流水线、付费字体或在线服务。

默认使用简体中文沟通，技术名称保留英文，文档语言遵循所在文件的约定。
修改前阅读相关目录的 README。子目录另有 `AGENTS.md` 时，优先遵守距目标文件最近的规则。

## 目录职责

| 路径 | 职责 |
| --- | --- |
| `tokens/tokens.json` | 共享色彩的单一真源 |
| `tokens/README.md` | 色彩分组和手工映射说明 |
| `themes/codex/` | Codex 明暗主题 |
| `themes/vscode/` | Cursor / VS Code 五种编辑器主题 |
| `themes/zed/` | Zed 明暗主题族 |
| `themes/typora/` | Typora CSS |
| `themes/obsidian/` | Obsidian 主题及 Style Settings |
| `themes/ghostty/` | Ghostty 色板和可选配置 |
| `scripts/validate.py` | 跨应用静态验证 |
| `themes/vscode/fixtures/` | 代码与 Markdown 验收样例 |
| `img/brand/logo.svg` | 双语 README 共用的唯一 Logo |

## 色彩与设计

保留暖象牙、炭灰和琥珀金的视觉基调。通用色板优先满足跨项目复用需求，应用特有的交互差异在对应主题中处理。
中文正文优先使用 PingFang SC，代码优先使用 JetBrains Mono。字体、页宽、间距和圆角由应用主题或客户端设置维护，只暴露必要的自定义选项。

共享配色只包含三组。先修改 `tokens/tokens.json`，再按[映射指南](tokens/README.md)手工同步所有受影响的主题。

- `colors` 管理通用色板，保持 `light` 和 `dark` 字段一致。
- `editor` 管理编辑器表面与交互状态，`syntax` 管理语法高亮。两组各自保持五种模式的字段对称。
- 按语义映射颜色。正文链接、品牌强调、警告和语法高亮即使色值相同，也应分别核对，避免全局替换。

## 各应用约束

按[安装指南](README.zh-CN.md#安装)只安装需要验证的主题，更新前备份用户自定义文件。

### Codex

- 明暗主题各用一份单行 `.theme` 文件，保留 `codex-theme-v1:` 前缀和合法 JSON。`variant` 必须匹配文件名。
- 校验 `accent`、`surface`、`ink` 和 `semanticColors` 的 Token 映射。修改导入格式时，用当前客户端导出的主题核对 schema。

### Cursor / VS Code

- 仅通过 GitHub 仓库分发，直接复制扩展目录。更新时复用同版本目录，不生成 `.vsix`，不发布扩展市场。
- `package.json` 声明的主题文件必须全部存在，版本号与安装说明一致。
- 默认明暗主题的工作台颜色键保持对称。辅助主题用原生 `include` 继承默认主题，只覆盖差异。
- 全局 `workbench.colorCustomizations` 会覆盖主题。仅针对某个主题的调整应限定到对应的 `[Inkshade ...]`。

### Zed

- 在 `themes/zed/inkshade.json` 中维护 Inkshade Light 和 Inkshade Dark，保持 `style` 字段对称。
- 编辑器表面映射自 `editor`，文本、边框和状态色映射自 `colors`，语法高亮映射自 `syntax`。

### Typora

- 文件名必须使用连字符，禁止下划线。
- 保留 `inkshade-light.css`、`inkshade-dark.css` 和隐藏文件 `.inkshade-base.css`，检查明暗主题对共享样式的引用。

### Obsidian

- 维护 `theme.css`、`manifest.json`、`versions.json` 和 `style-settings.json`。
- 主题目录名 `Inkshade` 与清单名称保持一致。自定义 CSS 变量使用 `--inkshade-` 前缀。
- 保留用户已有的知识库配置和 Style Settings 设置。

### Ghostty

- 保持明暗两份 ANSI 16 色色板。标准蓝与青色必须可区分，集成终端的标准蓝与 Ghostty 的 ANSI 4 保持一致。
- 块状光标底色映射 `text-accent`，文字映射 `on-primary`。
- 默认只复制两份色板并更新现有配置中的 `theme`。未经明确要求，不覆盖完整配置。

## 任务流程

- 先检查分支和工作区状态，保留用户已有改动。仅要求审查或讨论时保持只读。
- 小任务说明目标、改动位置和验证方式后直接处理。中型任务简述步骤和验证方式后直接执行，无需二次确认。
- 跨应用重构、批量改写多端主题、调整共享 Token 架构或引入构建工具链等大型或高风险任务，先明确边界。确认 Spec 后编写 Plan，确认 Plan 后分阶段实施和验证。
- 仅在需要持久化计划时使用 `tasks/specs/` 和 `tasks/plans/`。Spec 写清范围和验收标准，Plan 列明文件、步骤、验证、回滚和文档同步方式。
- 主色、字体策略、多平台一致性或兼容性有重大变化时先确认。删除数据、覆盖用户文件或新增依赖前，说明影响并取得相应授权。

## 验证

在仓库根目录使用 Python 3、Shell、`jq` 和 Git 运行以下检查。

```bash
python3 scripts/validate.py
git diff --check
```

跨应用检查成功时输出 `Inkshade cross-platform validation passed`，差异检查应无错误。
保持已有的颜色映射和对比度要求，不降低验证标准。

- 修改 Cursor / VS Code 时运行 `themes/vscode/scripts/validate-theme.sh`。
- 修改 Zed 时运行 `jq empty themes/zed/inkshade.json`，并按[官方 schema](https://zed.dev/schema/themes/v0.2.0.json)检查字段、明暗对称性和语法 Token 映射。
- 修改 Logo 时运行 `xmllint --noout img/brand/logo.svg`，在明暗背景和窄屏下检查双语首页。

### 客户端验收

切换明暗模式，按[主题检查指南](README.zh-CN.md#检查主题)核对受影响的应用。

- Codex 检查两份主题的导入、侧栏和差异语义色。
- 编辑器使用 `themes/vscode/fixtures/` 检查 Python、TypeScript、JSON、Markdown 和 Diff，同时检查终端、命令面板、Peek / Debug、失焦标签、选区和搜索结果。
- Typora 与 Obsidian 使用 `themes/vscode/fixtures/visual-test.md` 检查标题、列表、引用、表格和代码块。
- Ghostty 检查 ANSI 16 色、光标文字和选区。

区分静态验证与真实客户端验收。说明失败或未运行的检查、原因、替代验证和剩余风险。

## 文档与 Git

- 安装路径、目录结构或设计规则变化时同步更新 `README.md` 和 `README.zh-CN.md`。修改 Token 分组或映射时更新 `tokens/README.md`。
- 用户可感知的变化记入 `changelog.md`，保留已有版本历史。普通修改不创建额外报告。
- 不记录凭证、用户隐私或无关的本机路径。发现暂存区或提交中有敏感信息时停止推送并说明风险。
- 默认在工作分支处理中大型任务。未经明确授权，不提交、推送、重写历史或执行破坏性 Git 操作。
- 交付前检查 diff，简述修改范围、验证结果和剩余风险。除非明确要求，不展示大段代码或完整 diff。
