# CHANGELOG

## v7.0 — 2026-12-03（已真机确认可开机）
第七版，2026-12-03 经真机刷入确认正常开机，定为正式版本。ROM 产物不写入 GitHub 仓库。

- **产物**：AviumUI-16.2.2-flame-20261203_143536-Unofficial-GMS.zip（2142.39 MB）
  - sha256 `5fe6daa3d9ccf221307e974a14bf7b4e19464d0cfd34d452eef7acd4f43dc00f`
  - boot.img sha256 `e7b7717798dddb9c4da9f309e14d899713aa7285167f4f555b214416dfa0d350`
  - dtbo.img sha256 `71ee813d32e43e1dca401626a7ae82ca359884528f439e6f4b4ad590b1ab94fc`
- **编译**：`BUILD V3 END rc=0 @ 2026-12-03 14:51:50`。
- **修复国内 VoLTE（根因）**：此前用 bind mount 把 system_ext 里的中国 MBN 挂到 /vendor/rfs/msm/mpss/readonly/vendor/mbn/mcfg_sw，system_ext 文件标签为 `system_file`，而 modem 的 `rfs_access` 域只允许读 `vendor_file`，dmesg 报 `avc: denied { read } ... name="mbn_sw.dig" scontext=u:r:rfs_access:s0 tcontext=u:object_r:system_file:s0`。结果 MBN 从未被加载 → 无 VoLTE；国内 2G/3G 已退网、CS 域不在服务 → 拨号永远停在 DIALING。改为**不再挂载**，直接使用 vendor 镜像内置的 MBN（vendor/google/flame 65c8d75 的 oem_sw.txt + mbn_sw.dig + 5 个 mbn），标签天然为 `vendor_file`。真机验证：拨号可达 `state=ACTIVE`。
- **Root 开关**：`avium-root.sh` 写入 boot 分区后自动再重启一次完成内核切换，避免「关闭后已授权应用仍有 root」的假开关现象。
- **开机长时间无信号**：`fdr_check` 只在开关状态变化时删除（`/metadata/avium/volte_applied` 记录），不再每次开机都触发 modem 重新做 FDR 校验。
- **体积**：删除 system_ext 中冗余的 17 MB 中国 MBN 拷贝。
- **真机验证**：Root 开关与运营商补丁开关均正常；无 root 状态下 `CONFIG_KSU=0`、系统无 `su`、`/data/adb` 权限 700，MT 管理器无法取得 root。
- **已知**：Root 开关切换后可能需要两次启动过程（首次重启后系统自动再重启一次）；下个版本会在开关提醒中说明。

## v7.0-candidate — 2026-12-01
第七版候选包已编译成功，等待真机确认后定版。

- **编译**：`BUILD END rc=0 @ 2026-12-01 14:20:15`，产物 AviumUI-16.2.2-flame-20261201_051507-Unofficial-GMS.zip（2138 MB），sha256 `1beea860e36f88bfd3e18cf49012c595e619326be9e7130defb8b94aa4ea35eb`。
- **Root/信号开关真实现**：开关意图写入 /metadata/avium/avium_init.cfg（与「伪装」同源），avium-boot-prepare.sh 在 early-init 读取执行；服务加 `seclabel u:r:su:s0`（userdebug permissive），绕过 init 域不能执行 dd/mount 的 neverallow。
- **修复根因**：原脚本在 early-init 往 /data 写日志，重定向失败导致脚本从未跑成（实测 /data/avium-boot.log 不存在）。
- **幂等**：root_state 记录已刷入的 boot 镜像，状态不变不重复 dd。
- **SukiSU 应用随 Root 开关显示/隐藏**：关→pm disable-user，开→pm enable。
- **设置页双状态**：显示「当前（root_state/volte_state）／设定（cfg）」。

## v6.0 — 2026-11-30（已真机确认可开机）
第六版，2026-12-01 经真机刷入确认正常开机，定为正式版本。ROM 产物不写入 GitHub 仓库。

- **产物**：AviumUI-16.2.2-flame-20261129_230536-Unofficial-GMS.zip（2138.0 MB）
  - sha256 `a61b2cf2bbd90ed9f6ad920630cd2bbfac55753d334ba47c2017c213c07d2766`
  - boot.img sha256 `7a1e22ec615388083b2011de015a219226e9d320975e3be5f3e3893d3cb44ce0`
  - dtbo.img sha256 `51fa3618403904fc1711b6fa22b5d58403009457d43cd07699a72e4142918647`
- **编译**：`BUILD END rc=0 @ 2026-11-30 07:21:39`，耗时 16m37s。
- **Updater 编入 ROM**：解除 AVIUM_IS_OFFICIAL 门控，Unofficial 版也包含 Updater（system_ext/priv-app，platform 签名）。
- **自建 OTA**：Updater 服务器地址改为 https://relay.ying.host/ota/{device}/{flavor}.json（{device}=flame、{flavor}=gms），实测 200 返回正常。
- **订阅源导入通知**：avium-musicfree-source.sh 在导入成功/失败时通过 `cmd notification post` 提示。
- 沿用 v5 内容：SukiSU 管理器、LocalSend 1.19.0、MusicFree 1.0.0-beta.4 及默认订阅源。

## v5.0-candidate — 2026-11-29
第五版候选包已编译成功，等待真机确认后定版。ROM 产物不写入 GitHub 仓库。

- **编译**：\`BUILD END rc=0 @ 2026-11-29 14:31:12\`，产物 AviumUI-16.2.2-flame-20261129_061442-Unofficial-GMS.zip（2.1G）。
- **新增 LocalSend 1.19.0**：预置 system_ext/app/LocalSend，保留官方签名（so 未压缩，走常规 preprocessed 校验）。
- **新增 MusicFree 1.0.0-beta.4**：预置 system_ext/app/MusicFree，保留原签名；其 28 个 JNI so 为压缩存放，需 \`skip_preprocessed_apk_checks: true\`。
- **默认订阅源**：首次开机由 avium-musicfree-source.sh 用 musicfree://install 深链导入「常见六平台」（QQ音乐/酷我/酷狗/咪咕/网易云/汽水），写标记防重复。
- **空间**：system_ext 增约 71MB，super 单槽 4.54GiB 余量约 177MB。


## v4.0-candidate — 2026-11-28
第四版候选包已编译成功，等待真机确认后定版。ROM 产物不写入 GitHub 仓库。

- **编译**：\`BUILD END rc=0 @ 2026-11-28 15:03:51\`，产物 AviumUI-16.2.2-flame-20261128_064732-Unofficial-GMS.zip（2.1G）。
- **SukiSU 管理器内置**：system_ext/app/SukiSU/SukiSU.apk（13.8MB），用 \`android_app_import\` + \`certificate: "platform"\` 预置，开箱即有。
- **主 boot 干净**：确认 \`# CONFIG_KSU is not set\`，Root 由开关刷入随包 boot_ksu.img。
- **VoLTE 真开关**：两套 MBN（中国运营商 / Pixel 原版），init 早期服务按开关 bind mount 并在 modem 加载前生效。
- **开关统一触发**：Root 与 VoLTE 共用 \`avium.switch.trigger\` 属性，避免持久属性值未变导致 init 不触发。
- **未纳入**：GPhotos 无限空间、LocalSend、MusicFree。


## v3.0-candidate — 2026-11-27
第三版候选包已编译成功，等待真机确认后定版。ROM 产物不写入 GitHub 仓库。

- **编译**：`BUILD END rc=0 @ 2026-11-27 08:09:43`，产物为 2.1G GMS 版本；主 boot 已确认 `CONFIG_KSU is not set`。
- **Root 开关**：两个 boot 镜像随 ROM 打包到 `system_ext/etc/avium/boot/`，不再需要 recovery 阶段额外复制。
- **VoLTE**：新增真开关所需两套 MBN（中国运营商 / Pixel 原版），init 服务按 `persist.avium.volte` 切换并清 FDR。
- **GMS**：保留 FilesPrebuilt；移除 Maps/MapsDynamite/Gmail/Scribe/Calendar。
- **其他**：Dialer 自动录音、Launcher 字母索引震动修复。
- **未纳入**：GPhotos 无限空间开关、LocalSend、MusicFree。
- **patch**：更新 07-vendor-avium、10-featuresettings；新增 scripts/prepare-volte-mbn-sets.sh。


## v2 recipe — 2026-11-26
第二版源码配方。ROM 产物仍不写入 GitHub 仓库。

- **功能**：KernelSU builtin-new root boot switch; China VoLTE MBN; 绝招 Root/Pixel 分组; 自动录音开关; Launcher 字母索引震动对齐返回; Dialer 自动录音开关。
- **GMS 调整**：保留 FilesPrebuilt；移除 Maps/MapsDynamite/Gmail/Scribe/Calendar。
- **Root 开关**：两个 boot 镜像随 ROM 打包到 `system_ext/etc/avium/boot/`，不再需要 recovery 阶段额外复制；开关通过 runtime trigger 强制刷新 boot 分区。
- **patch**：新增 06-kernel-ksu、07-vendor-avium、08-launcher3、09-dialer、10-featuresettings；更新 02/03。
- **manifest**：新增 SukiSU `builtin-new` 源码仓库。


## v1.0 — 2026-11-24
首个可正常刷入并使用的版本。

- **编译**：`BUILD END rc=0 @ 2026-11-24 11:26:03`；产物 `AviumUI-16.2.2-flame-20261124_025343-Unofficial-GMS.zip`（约 2.1G，含 GMS）、`boot.img`、`dtbo.img`
- **刷机**：`fastboot flash boot/dtbo` + recovery `adb sideload`，sideload exit=0，设备正常开机使用
- **本地改动（见 patches/）**：
  - `build/soong`：将 GOGC/GOMEMLIMIT 透传到 soong_build（解决低内存机器全量分析卡死）
  - `vendor/pixel/gms`、`vendor/lineage`：裁剪预置大包（Velvet/Bugle/DevicePersonalization×2/GoogleDialer/SafetyHub/FilesPrebuilt/ThemePicker/Seedvault），以适配 super 分区大小
  - `device/google/coral`：`BOARD_SUPER_PARTITION_ERROR_LIMIT` 设为 super 全量（手动刷机无需 OTA 余量）
- **已知**：默认无 root；USB 调试默认关闭；设置部分页面为 LineageOS 原生。
