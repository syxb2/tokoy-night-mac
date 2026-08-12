# Tokyo Night Mac

一个以 Tokyo Night 为灵感的同时包含深色和浅色外观的 MacOS 风格的本地 VS Code 主题扩展。

## 包含的主题

- **Tokyo Night Mac Dark**：Dark Modern 界面与 Tokyo Night 代码、终端配色，并包含此前定制的边框、UI 亮度和 macOS 深色文字选区。
- **Tokyo Night Mac Light**：Tokyo City Lighter 代码配色与 VS Code Light Modern 中性白色界面，并使用本机 macOS 浅色文字选区颜色。

## 安装

### 1. 克隆仓库

确保本机已安装 Git，然后在终端运行：

```sh
git clone https://github.com/syxb2/Tokyo-night-mac.git
cd Tokyo-night-mac
```

### 2. 安装扩展

1. 打开 VS Code；
2. 使用 `Cmd+Shift+P` 打开命令面板；
3. 执行：

```text
Developer: Install Extension from Location...
```

4. 选择刚刚克隆的 `Tokyo-night-mac` 文件夹；
5. 按提示重新加载 VS Code 窗口。

### 3. 选择主题

使用 `Cmd+Shift+P` 打开命令面板，执行 `Preferences: Color Theme`，然后选择：

- `Tokyo Night Mac Dark`
- `Tokyo Night Mac Light`

### 更新

进入本地仓库并拉取最新版本，然后重新加载 VS Code：

```sh
cd Tokyo-night-mac
git pull
```

## 来源与许可

- 深色语法来源：Enkia Tokyo Night 1.1.2，MIT License；
- 浅色主题来源：Huy Tran Tokyo City 0.2.4，MIT License；
- 界面背景参考本机 Visual Studio Code 内置 Dark Modern 与 Light Modern 主题。

对应许可证见 `TOKYO_NIGHT_LICENSE.txt` 和 `TOKYO_CITY_LICENSE.txt`。扩展为纯 JSON 主题，不运行任何代码。
