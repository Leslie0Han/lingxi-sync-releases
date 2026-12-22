# 灵犀总图协同 · SketchUp 插件发布源 (`lingxi_sync`)

本公开仓库仅用于托管 **灵犀总图协同 (Lingxi Sync)** SketchUp 插件安装包（`.rbz`）与在线更新清单（`latest.json`），不包含服务端私有源码。

## 首次安装

1. 前往 [Releases](https://github.com/Leslie0Han/lingxi-sync-releases/releases/latest) 下载最新的 `lingxi_sync_vX.Y.Z.rbz`。
2. 打开 SketchUp（支持 SU 2022–2026+）→ 菜单栏「扩展程序」→「扩展程序管理器」→「安装扩展程序」→ 选择下载的 `.rbz`。

## 在线自动更新（v2.4.1+）

安装 `v2.4.1` 及以上版本后，插件内置**双通道在线更新**：
- **局域网主站秒更**：连接团队工作台主机后，自动比对主机最新版本并一键安装。
- **GitHub 在线更新**：可在 SketchUp 菜单 `扩展程序 → 灵犀总图协同 → 检查插件在线更新` 或面板「⚙ 设置 → 检查更新」直接拉取本仓库最新 `.rbz`，通过 SHA-256 校验后一键安装并提示重启 SketchUp 生效。
