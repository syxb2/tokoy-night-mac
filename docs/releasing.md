# 发布流程

本仓库没有构建步骤，主题就是两个 JSON 文件。发布由 GitHub Actions 完成：推送 `v*` 标签后，[release.yml](../.github/workflows/release.yml) 用 `@vscode/vsce` 把扩展打包成 `.vsix`，再创建同名 GitHub Release 并附上该文件。

当前只发布 GitHub Release，VS Code Marketplace 和 Open VSX 没有接入。扩展是纯主题、无运行时代码，`.vsix` 同时适用于 macOS、Windows 和 Linux。

## 发布前检查

```sh
git status
git log --oneline -5
npx @vscode/vsce package --out /tmp/tokyo-night-mac.vsix
```

`git status` 应当是干净的，`git log` 里能看到本次要发布的提交。打包命令会在终端列出打进 VSIX 的文件清单，预期只有 `package.json`、`README.md`、`CHANGELOG.md`、`LICENSE`、`themes/` 和 `media/`；出现其他文件说明 `.vscodeignore` 需要调整。

## 每次发布的步骤

### 1. 更新版本号

修改 [package.json](../package.json) 的 `version`，按语义化版本递增：修颜色是 `patch`，加主题或大范围调色是 `minor`，破坏性改名是 `major`。

### 2. 更新 CHANGELOG

在 [CHANGELOG.md](../CHANGELOG.md) 顶部新增一段，标题里必须包含版本号：

```markdown
## 1.1.0

- 调整浅色主题的侧边栏选中色。
```

工作流会把这段内容原样作为 Release 说明；找不到对应段落时，改用 GitHub 自动生成的提交列表。

### 3. 提交并推送

```sh
git add package.json CHANGELOG.md
git commit -m "release: v1.1.0"
git push origin main
```

这一步不会触发发布，工作流只监听标签。

### 4. 打标签并推送

```sh
git tag v1.1.0
git push origin v1.1.0
```

标签名是 `v` 加版本号，必须与 `package.json` 的 `version` 完全对应。不一致时工作流会在第一步直接失败，不会产生 Release。

### 5. 检查运行结果

```sh
gh run list --workflow=release.yml -L 3
gh run watch
```

也可以直接看仓库的 Actions 页面。

### 6. 验收

打开 Releases 页面确认三件事：新版本以标签号命名；说明文字来自 `CHANGELOG.md` 的对应段落；附件里有 `tokyo-night-mac-X.Y.Z.vsix`。

需要更稳妥时下载 `.vsix`，在 VS Code 里执行 `Extensions: Install from VSIX...`，确认两套主题都能正常加载。

## 工作流做了什么

| 步骤 | 作用 |
| --- | --- |
| Validate manifest and tag | 解析 `package.json`，检查标签与 `version` 一致 |
| Package VSIX | 执行 `npx @vscode/vsce package --out tokyo-night-mac-X.Y.Z.vsix` |
| Extract release notes | 从 `CHANGELOG.md` 抽取当前版本的段落 |
| Upload VSIX artifact | 在 Actions 运行页保留一份 `.vsix`，默认保留 90 天 |
| Create or update GitHub Release | 创建 Release 并上传附件 |

## 补发与重跑

已存在的 Release 再次运行工作流时，只会替换 `.vsix` 附件，不覆盖已经写好的说明。

标签已经推送、但 Release 没建出来（例如第一次运行失败）时，不用删标签，直接手动触发：

```sh
gh workflow run release.yml -f tag=v1.0.0
```

手动触发要求目标标签已经推送到远端，否则工作流会直接报错退出。

## 撤回一次发布

```sh
gh release delete v1.1.0 --yes
git push origin :refs/tags/v1.1.0
git tag -d v1.1.0
```

已经在别处下载过的 `.vsix` 无法收回，撤回只影响仓库里的 Release 与标签。

## 常见问题

运行耗时 0 秒、没有 job、提示 "This run likely failed because of a workflow file issue" 时，问题出在 workflow 文件本身，任何 step 都还没执行。本地校验：

```sh
brew install actionlint
actionlint .github/workflows/release.yml
```

已知的坑是 step 级 `if` 里不能使用 `secrets` 上下文。需要按密钥是否存在来决定是否执行时，先声明 `env:`，再用 `if: env.MY_SECRET != ''` 判断。

其他报错：

- 标签与 `version` 不一致：删除标签后重新打，`git push origin :refs/tags/vX.Y.Z` 再 `git tag vX.Y.Z`。
- `Invalid extension "publisher"`：`publisher` 必须是发布者标识，不能带空格，当前使用 `CarolWhite`，展示名 `Carol White` 保留在 `author.name`、`LICENSE` 和 README 中。
- 以后要发布到 VS Code Marketplace：需要先在 Marketplace 注册发布者（ID 必须与 `package.json` 的 `publisher` 一致），再配置 `VSCE_PAT` 并新增发布步骤。

仓库里每个文件的作用见 [project-structure.md](project-structure.md)。
