# 项目文件说明

本仓库是一个纯 JSON 的 VS Code 配色主题扩展：没有源码、没有依赖、没有构建步骤。下面说明每个文件的作用，以及什么情况下需要改动它。

## 目录结构

```
.
├── .github/workflows/release.yml                    发布工作流
├── .gitignore                                       忽略 macOS 系统文件
├── .vscodeignore                                    控制哪些文件打进 VSIX；
│                                                    VSIX 就是 VS Code 扩展的安装包格式
│                                                    它本质是一个 zip 压缩包
├── AGENTS.md                                        仓库约定，供助手和贡献者阅读
├── CHANGELOG.md                                     版本变更记录，同时是 Release 说明的来源
├── LICENSE                                          本扩展的 MIT 许可
├── README.md                                        面向使用者的说明，也是扩展详情页
├── docs/
│   ├── project-structure.md                         本文件
│   └── releasing.md                                 发布流程与排错
├── media/
│   ├── TokyoNightMacDark.png                        深色主题截图
│   └── TokyoNightMacLight.png                       浅色主题截图
├── package.json                                     扩展清单
└── themes/
    ├── dark-modern-tokyo-night-color-theme.json     深色主题
    └── tokyo-city-lighter-white-color-theme.json    浅色主题
```

## package.json

扩展清单，VS Code 和 `vsce` 都从这里读取元数据。仓库里唯一带配置语义的文件。

| 字段 | 当前值 | 作用 |
| --- | --- | --- |
| `name` | `tokyo-night-mac` | 扩展唯一标识，装过之后就不要再改，改了等于换一个扩展 |
| `displayName` | `Tokyo Night Mac` | 扩展列表里显示的名字 |
| `description` | 见文件 | 扩展列表里的一句话说明 |
| `version` | `1.0.0` | 必须与发布标签一致（`v1.0.0` 对应 `1.0.0`） |
| `publisher` | `CarolWhite` | 发布者标识，必须是标识符，不能带空格 |
| `author.name` | `Carol White` | 展示用的作者名 |
| `engines.vscode` | `^1.80.0` | 最低支持的 VS Code 版本 |
| `categories` | `Themes` | 扩展商店里的分类 |
| `galleryBanner` | 深色 `#1F1F1F` | 商店页顶部横幅的配色 |
| `contributes.themes` | 两套主题 | 注册主题，`label` 是 VS Code 主题选择器里显示的名字，`path` 指向 `themes/` 下的文件 |

## themes/

两套主题的实际配色都在这里，也是日常改动最频繁的文件。一个改动只影响界面，另一个只影响代码着色。

| | 深色 | 浅色 |
| --- | --- | --- |
| 文件 | `dark-modern-tokyo-night-color-theme.json` | `tokyo-city-lighter-white-color-theme.json` |
| 文件内的 `name` | `Dark Modern + Tokyo Night Syntax` | `Tokyo City Lighter White` |
| VS Code 中显示为 | `Tokyo Night Mac Dark` | `Tokyo Night Mac Light` |
| `type` | `dark` | `light` |
| 缩进 | 2 空格 | 4 空格 |
| 格式 | 标准 JSON，可以使用 `JSON.parse` | JSONC，含注释和尾逗号，不能用 `JSON.parse` 校验 |
| `colors`（界面颜色） | 172 项 | 282 项 |
| `tokenColors`（语法高亮） | 114 条 | 114 条 |
| `semanticTokenColors`（语义 token） | 8 条 | 无此键 |

改界面就动 `colors`，改代码着色就动 `tokenColors` 和 `semanticTokenColors`。文件里的 `name` 与 `package.json` 里的 `label` 是两套名字，用户在主题选择器里看到的是 `label`。

浅色主题目前把三条语义 token 颜色写在顶层的 `tokenColorCustomizations` 里。这个键不在 VS Code 的颜色主题 schema 中（schema 只认 `semanticTokenColors`，`tokenColorCustomizations` 属于设置项 `editor.tokenColorCustomizations`），所以这三条大概率不生效，确认后应改名为 `semanticTokenColors`。

## 文档

| 文件 | 内容 |
| --- | --- |
| `README.md` | 安装方式、两套主题的介绍与截图、发版入口、致谢与许可 |
| `docs/releasing.md` | 每次发布的完整流程、补发与撤回方式、失败排查 |
| `docs/project-structure.md` | 本文件 |
| `AGENTS.md` | 目录约定、代码风格、commit 与 PR 规范，供助手和贡献者使用 |
| `CHANGELOG.md` | 按版本记录变更，段落标题必须含版本号，会被工作流抓取为 Release 说明 |
| `LICENSE` | 本扩展的 MIT 许可 |

README 和主题截图会出现在扩展详情页，改动配色后记得同步 `media/` 里的两张截图。

## media/

| 文件 | 用途 |
| --- | --- |
| `TokyoNightMacDark.png` | README 中深色主题的截图 |
| `TokyoNightMacLight.png` | README 中浅色主题的截图 |

两张图都会打进 VSIX，是包体最大的部分。

## 工程配置

| 文件 | 作用 |
| --- | --- |
| `.github/workflows/release.yml` | 推送 `v*` 标签后打包并创建 GitHub Release，细节见 `docs/releasing.md` |
| `.vscodeignore` | 列出不打进 VSIX 的文件，打包时终端会打印实际文件清单 |
| `.gitignore` | 只用来忽略 `.DS_Store`、`._*` 等 macOS 文件，与扩展本身无关 |

不进入 VSIX 的有：`.github/**`、`docs/**`、`AGENTS.md`、`.gitignore`、`.vscodeignore`、`*.vsix`。其余文件（`package.json`、`README.md`、`CHANGELOG.md`、`LICENSE`、`themes/`、`media/`）都会打进包。

## 改动速查

| 想做的事 | 改哪个文件 |
| --- | --- |
| 调整侧边栏、标签、终端等界面颜色 | `themes/` 下对应主题的 `colors` |
| 调整语法高亮 | `themes/` 下对应主题的 `tokenColors`、`semanticTokenColors` |
| 改主题在 VS Code 里显示的名字 | `package.json` 的 `contributes.themes[].label` |
| 新增一套主题 | `themes/` 新增文件，并在 `package.json` 的 `contributes.themes` 注册 |
| 改扩展名、描述、最低 VS Code 版本 | `package.json` |
| 记录一次版本变更 | `CHANGELOG.md` |
| 更新详情页截图 | `media/` 下的两张 PNG |
| 调整发布方式 | `.github/workflows/release.yml` 与 `docs/releasing.md` |
