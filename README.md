# AviumUI for Pixel 4 (flame) — 自编译发布

本仓库是 **Google Pixel 4（代号 flame）** 上自编译 **AviumUI 16.2.2**（基于 Android 16 QPR2 / avium-16.2，设备树采用 LineageOS 官方 flame）的可复现"配方"：manifest 快照 + 改动补丁 + 构建/刷机脚本 + 文档。ROM 产物（大文件）发布在 123 云盘。

## 支持机型
- Google Pixel 4 (flame)。需官方 Android 13 固件基座（已验证 TP1A.221005.002.B2），且 bootloader 已解锁。

## 仓库内容
- `manifest/` — `manifest-snapshot.xml`(repo manifest -r 全树快照)、`local_manifests/`、`upstream-default.xml`
- `patches/` — 相对上游的本地改动（soong GOGC/GOMEMLIMIT 透传、GMS 裁剪、分区 error_limit 等）
- `scripts/` — `run_build.sh`(WSL 编译脚本)、`flash-aviumui.ps1`(Windows PowerShell 刷机脚本)
- `docs/` — 构建与刷机说明

## 版本
- **v1.0 (2026-11-24)**：首个可用版本，`AviumUI-16.2.2-flame-20261124_025343-Unofficial-GMS.zip`（带 GMS，约 2.1G）。详见 CHANGELOG.md。
- **v2.0 (2026-11-26)**：第二版已确认可开机版本，对应 `20261125_163159`。
- **v3.0-candidate (2026-11-27)**：第三版候选包已编译成功，等待真机确认；源码配方见本仓库。
- **v4.0-candidate (2026-11-28)**：第四版候选包已编译成功，内置 SukiSU 管理器；等待真机确认。
- **v5.0-candidate (2026-11-29)**：第五版候选包已编译成功，新增 LocalSend 与 MusicFree（含默认订阅源）；等待真机确认。
- **v6.0 (2026-11-30)**：第六版，**已真机确认可开机**。内置 SukiSU 管理器、LocalSend、MusicFree（含默认订阅源），新增 Updater + 自建 OTA（relay.ying.host）。对应 `20261129_230536`，sha256 `a61b2cf2bbd90ed9…`。
- **v7.0 (2026-12-03)**：第七版，**已真机确认可开机**。修复国内 VoLTE（不再绑定挂载 system_ext 的 MBN，改用 vendor 内置，解决 SELinux `rfs_access` 拒绝）；Root 开关切换后自动补一次重启；开机不再长时间无信号。对应 `20261203_143536`，sha256 `5fe6daa3d9ccf221…`。

## 免责声明
自编译非官方 ROM，刷机有风险、后果自负。刷机前请备份数据、确认 bootloader 状态与固件版本，并阅读 docs。

## 来源与许可
基于 AviumUI (avium-16.2) 与 LineageOS 官方 flame 设备树；Linux 内核为 GPL-2.0（对应源码见上游仓库）。本仓库仅含配置/补丁/脚本，供学习与复现。
