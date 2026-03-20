# Codex Switch

Codex Switch 是一个 macOS 菜单栏工具 + Go CLI，用来管理多个 Codex / ChatGPT 账号，快速查看额度并切换当前账号。

## 功能

- 多账号保存与切换
- 查看当前账号 5 小时 / 周期额度
- 菜单栏快速操作
- 支持 mock 数据调试 UI
- 支持打包、签名、公证、发布

## 项目结构

- `cli/`：Go CLI，负责账号存储、切换、额度查询、登录流程
- `macos/`：SwiftUI 菜单栏应用
- `scripts/`：构建、打包、发布脚本
- `dist/`：构建产物输出目录

## 本地开发

### CLI

```bash
cd cli
go run ./cmd/codex-switch-cli list
go run ./cmd/codex-switch-cli add
go run ./cmd/codex-switch-cli switch --email your@email.com
go run ./cmd/codex-switch-cli usage --email your@email.com
go run ./cmd/codex-switch-cli remove --email your@email.com
```

### macOS App

```bash
cd macos
swift run CodexSwitchApp
```

### 使用 mock 数据预览 UI

```bash
cd macos
CODEX_SWITCH_MOCK_DATA=crowded swift run CodexSwitchApp
```

可用场景：

- `default`
- `crowded`
- `empty`

## 打包

```bash
./scripts/package-app.sh
```

产物：

- `dist/CodexSwitch.app`

## 一键发布

### 本地测试发布流程

```bash
SKIP_SIGN=1 SKIP_NOTARIZE=1 ./scripts/release.sh
```

### 正式签名 + 公证

```bash
./scripts/release.sh
```

### 上传到 GitHub Release

默认上传到：

- `wishworldbetter/codex-switch`

```bash
./scripts/release-gh.sh
```

## 当前发布脚本

- `scripts/build-cli.sh`：构建通用 macOS CLI 二进制
- `scripts/package-app.sh`：生成 `.app`
- `scripts/release.sh`：签名、公证、打包发布 zip
- `scripts/release-gh.sh`：上传 GitHub Release

## License

暂未指定。
