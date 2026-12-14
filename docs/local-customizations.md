# 本地定制说明（基于上游 EFI 1.5.4）

本文档记录在 `upstream`（`xiananliu/g83-11gen-hackintosh-tahoe-efi` `1.5.4`）基础上，针对本机（Dynabook G83/HS / i5-1135G7 / macOS Sequoia 15.8.3）额外保留与新增的定制项，方便后续升级上游版本时合并对齐。

> 注：上游 `1.5.3` / `1.5.4` 已合入 `_L6F -> XL6F`（PR #15）与 `DeepIdleInputWake 1.1.1`。仓库内 `EFI/OC/config.plist` 的 `PlatformInfo -> Generic` 三码已脱敏；同步到实机 `disk0s1` 引导分区时需保留本机 `SystemSerialNumber`、`SystemUUID`、`MLB` 与 `ROM`。

---

## 1. 防止关机（S5）后半夜/定时自动开机

- **原因**：macOS 的 `powerd`、`calaccessd`、`osanalytics` 等进程会通过 `AppleRTC` 向主板 CMOS 写入硬件唤醒闹钟；PC 主板在 S5 关机状态下仍会响应未清除的 RTC 闹钟并自动冷启动。
- **修改**：在 `EFI/OC/config.plist -> Kernel -> Patch` 新增 OpenCore 官方标准补丁：
  - `Comment`: `Disable RTC wake scheduling`
  - `Identifier`: `com.apple.driver.AppleRTC`
  - `Base`: `__ZN8AppleRTC18setupDateTimeAlarmEPK11RTCDateTime`
  - `Replace`: `C3`（`ret`）
  - `Count`: `1`，`Enabled`: `True`
- **效果**：从驱动层阻止 `AppleRTC` 写入硬件唤醒闹钟，同时消除关机自启与不必要的夜间 `DarkWake`。

---

## 2. 防止关机变重启（XHCI PMEE）

- **文件**：`EFI/OC/ACPI/SSDT-FixShutdown.aml`（`Enabled: True`）
- **ACPI Patch**：`_PTS to ZPTS (1 arg) for SSDT-FixShutdown`（`Enabled: True`）
- **作用**：在进入 S5 关机（`Arg0 == 0x05`）时将 `\_SB.PC00.XHCI.PMEE` 置零，避免 USB 控制器唤醒标志导致关机变重启。

---

## 3. 核显 / 睡眠启动参数（`boot-args` 额外调整）

在上游 `1.5.4` 默认参数基础上，额外调整如下：
- **追加**：`-nodisplaysleepDC6`、`-s0ixtpmidle`（配合 `S0ixStandby v0.10.2` 释放固件 TPM / CSME）
- **移除**：`-s0ixwifipm`（避免 `S0ixStandby` 睡眠时从外部强行置 PCI D3hot 与 `ForbiddenItlwm` 冲突导致开盖 `Idle Sleep` 卡死）

最终 `boot-args`：
`-allow3d -disablegfxfirmware -igfxdvmt -vi2c-force-polling alcid=11 -wex-cdclk-sanitize -wex-edp-rate-auto -wex-blfix -wex-hdmi-clock600 -wex-hdmi-scdc-write -tgldmic -s0ixd3 -btleadv -s0ixishpm s0ixishdelay=240 -s0ixhdapm s0ixhdapg=0 -s0ixlans0ix -s0ixpwrbtnwake -s0ixecfilter s0ixecignore=11, -s0ixrtsxpm -s0ixlanphyreach -s0ixlanpm -itlwmlidwake -nodisplaysleepDC6 -s0ixtpmidle`

---

## 4. 额外内核扩展（`Kernel -> Add`）

在上游 `1.5.4` 基础上额外保留/升级：
- `S0ixStandby.kext` 升级至 **`v0.10.2`**（包含 G83/HS I219 `S0ix exit` 修复与 `-s0ixtpmidle`）
- `CPUFriend.kext`（`1.3.0`）+ `CPUFriendDataProvider.kext`（`EPP=0xC0` 省电调优，适配 `MacBookPro16,2` / `i5-1135G7`）

---

## 5. macOS 系统电源设置参考（`pmset`）

- `hibernatemode 0`（并删除 `/var/vm/sleepimage`）、`standby 0`、`powernap 0`、`tcpkeepalive 0`、`proximitywake 0`
- 电池下 `sleep 1`、`displaysleep 2`；AC 电源下 `sleep 0`、`displaysleep 5`
