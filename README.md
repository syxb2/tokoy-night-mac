# Tokyo Night Mac

一套受 macOS 视觉语言启发的 VS Code 配色主题，同时提供协调一致的深色与浅色外观。它保留 Tokyo Night / Tokyo City 的代码高亮特色，并使用更接近 VS Code 原生界面的中性背景、克制边框和 macOS 风格文字选区。

## 主要特点

- 一个扩展同时提供深色和浅色主题，可随工作环境切换；
- 保留 Tokyo Night 与 Tokyo City 的代码语法和终端 ANSI 配色；
- UI 背景参考 VS Code Dark Modern 与 Light Modern；
- 选区颜色匹配 macOS 深色和浅色外观；
- 纯 JSON 主题扩展，不包含运行时代码或遥测。

支持 VS Code 1.80 及更高版本。主题可在 macOS、Windows 和 Linux 上使用。

## 包含的主题

### Tokyo Night Mac Dark

Dark Modern 界面与 Tokyo Night 代码、终端配色，并包含定制的边框、UI 亮度和 macOS 深色文字选区。

![Tokyo Night Mac Dark](media/TokyoNightMacDark.png)

### Tokyo Night Mac Light

Tokyo City Lighter 代码配色与 VS Code Light Modern 中性白色界面，并使用 macOS 浅色文字选区颜色。

![Tokyo Night Mac Light](media/TokyoNightMacLight.png)

## 安装

### 1. 克隆仓库

```sh
git clone https://github.com/syxb2/tokoy-night-mac.git
cd tokoy-night-mac
```

### 2. 安装扩展

1. 打开 VS Code，使用 `Cmd+Shift+P`（Windows/Linux 为 `Ctrl+Shift+P`）打开命令面板；
2. 执行 `Developer: Install Extension from Location...`；
3. 选择刚刚克隆的 `tokoy-night-mac` 文件夹；
4. 按提示重新加载 VS Code 窗口。

### 3. 选择主题

打开命令面板并执行 `Preferences: Color Theme`，然后选择：

- `Tokyo Night Mac Dark`
- `Tokyo Night Mac Light`

### 更新

```sh
cd tokoy-night-mac
git pull
```

拉取更新后重新加载 VS Code。

## 发布新版本

仓库使用 GitHub Actions 自动打包：推送 `v*` 标签后，[release.yml](https://github.com/syxb2/tokoy-night-mac/blob/main/.github/workflows/release.yml) 会用 `@vscode/vsce` 生成 `.vsix`，并创建同名 GitHub Release 附带该文件。

1. 更新 `package.json` 中的 `version`，并在 `CHANGELOG.md` 中补充同一版本的条目；
2. 提交并推送改动；
3. 打标签并推送。

```sh
git tag v1.0.0
git push origin v1.0.0
```

标签必须与 `package.json` 的 `version` 对应（`v1.0.0` 对应 `1.0.0`），不一致时工作流会直接失败。发布说明取自 `CHANGELOG.md` 中该版本的段落，没有对应段落时使用 GitHub 自动生成的变更列表。

需要重新打包时，可以在 Actions 页面手动运行 Release 工作流并填入已经推送的标签；已存在的 Release 只会更新 `.vsix` 附件。如果在仓库中配置了 `VSCE_PAT` 或 `OVSX_PAT` secret，同一次运行还会把扩展发布到 VS Code Marketplace 或 Open VSX。

本地检查打包结果：

```sh
npx @vscode/vsce package
```

生成的 `.vsix` 可用 `Extensions: Install from VSIX...` 安装。

## 反馈与贡献

发现显示问题或希望调整颜色时，请提交 [GitHub Issue](https://github.com/syxb2/tokoy-night-mac/issues)。建议附上操作系统、VS Code 版本、受影响区域以及截图。贡献前请阅读 [AGENTS.md](https://github.com/syxb2/tokoy-night-mac/blob/main/AGENTS.md)。

## 致谢与许可

- 深色语法基于 [Enkia Tokyo Night](https://github.com/enkia/tokyo-night-vscode-theme)；
- 浅色主题基于 [Huy Tran Tokyo City](https://github.com/huytd/vscode-tokyo-city)；
- 界面背景参考 Visual Studio Code 内置 Dark Modern 与 Light Modern。

本项目采用 [MIT License](LICENSE)，不运行任何代码。
