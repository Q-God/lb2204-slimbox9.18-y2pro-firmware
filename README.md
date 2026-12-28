# slimBOXtv 9.18 — Skyworth Y2Pro 线刷固件

创维（Skyworth）Y2Pro 电视盒子的 **slimBOXtv ATV 9.18** 固件备份，基于 Amlogic S905 平台、Android 9 (Pie)。以 Amlogic USB Burning Tool 线刷包（`.img`）形式提供。

> **下载固件**：请前往本仓库 [Releases](https://github.com/Q-God/lb2204-slimbox9.18-y2pro-firmware/releases/latest) 下载附件 `slimbox9.18-y2pro-final.img`。
>
> 固件体积约 **1.23 GiB**，超过 GitHub 单文件 100 MB 限制且超出免费 Git LFS 的 1 GB 配额，因此以 **Release 附件**（单文件上限 2 GB）发布，不直接提交到仓库代码中。

---

## ⚠️ 刷机前必读

1. **机型匹配**：本包面向 **Skyworth Y2Pro**（`ro.product.model=Y2Pro`，`ro.build.product=franklin`），Amlogic S905 平台。不同板型、DDR 颗粒、WiFi 模块的盒子即使同为 S905 也不一定通用，**刷错大概率变砖**。
2. **刷机会清除数据**：线刷通常 overwrite 分区表与 eMMC，请先备份重要资料，并尽可能先备份原机固件（dump eMMC）。
3. **需要工具**：一台 Windows 电脑、一根**双公头 USB 数据线**、短接工具/短接针（视机型是否需要），以及 [Amlogic USB Burning Tool](https://github.com/150balbes/Amlogic_usb_burning_tool/releases)（建议 v2.1.6 / v2.2.4）。
4. **风险自负**：本仓库仅作个人固件备份与技术交流，固件版权归 slimBOXtv 原作者及相应版权方所有，不提供任何担保。

---

## 固件信息

从镜像头及 `build.prop` 中提取的实测信息：

| 项目 | 值 |
| --- | --- |
| 文件名 | `slimbox9.18-y2pro-final.img` |
| 固件格式 | Amlogic USB Burning Tool 线刷包（magic `08 3f 49 d5`，version 2） |
| 系统版本 | `slimBOXtv ATV 9.18` |
| Android 版本 | 9 (Pie, `PPR1.180610.011`)，安全补丁 `2018-08-05` |
| 设备型号 | `Y2Pro`（`ro.product.model` / `ro.product.name` / `ro.product.device`） |
| 品牌 / 厂商 | Skyworth |
| 板级代号 | `franklin`（`ro.build.product`） |
| 芯片平台 | Amlogic S905 系列（32 位 `armeabi-v7a`，LPDDR3/LPDDR4 引导代码可见） |
| 系统特性 | `ro.build.characteristics=tv,nosdcard`，Treble 已启用（`ro.treble.enabled=true`） |
| 语言 / 时区 | `zh-CN` / `Asia/Shanghai` |
| 桌面设置 | `ro.setupwizard.mode=OPTIONAL`，`ro.sf.lcd_density=320` |
| 无线模块 | Realtek USB WiFi（镜像内可见 `rtl8xxx_EU` / `8188eu` 驱动） |
| 文件大小 | 1,320,031,536 字节（1,229.7 MiB / 1.23 GiB） |
| SHA-256 | `eb709bba232a36a049d7e136e2df6c20a1bb2dc54f6f5e7816c9a77616ea0f65` |

> 备注：`ro.build.fingerprint=MECOOL/KM9PRO/KM9PRO:9/PI/V1.20190329:user/release-keys` 为底包沿用的指纹字段，不代表该固件适用于 KM9PRO；请以 `ro.product.model=Y2Pro` 与实物板级为准。

### 关键 `build.prop` 摘录

```properties
ro.product.model=Y2Pro
ro.product.brand=Skyworth
ro.product.manufacturer=Skyworth
ro.product.device=Y2Pro
ro.build.product=franklin
ro.build.description=franklin-userdebug 9 PPR1.180610.011 20191009 test-keys
ro.build.version.release=9
ro.build.version.security_patch=2018-08-05
ro.product.cpu.abi=armeabi-v7a
ro.build.characteristics=tv,nosdcard
ro.treble.enabled=true
ro.product.locale=zh-CN
ro.product.version=slimBOXtv ATV 9.18
ro.setupwizard.mode=OPTIONAL
ro.sf.lcd_density=320
```

镜像内含 `UBOOT`、`_aml_dtb`、`bootloader`、`recovery`、`vendor`、`system` 等标准 Amlogic 分区。

---

## 线刷步骤

1. 在 Windows 上安装并打开 **Amlogic USB Burning Tool**（v2.2.4 或兼容版本）。
2. 菜单 `文件 → 导入烧录包`，选择 Release 中的 `slimbox9.18-y2pro-final.img`，等待校验完成。
3. 勾选 **擦除 Flash（Erase flash）** 和 **校验 Bootloader**（如工具支持；若遇到校验失败可只保留擦除 Flash 重试）。
4. 盒子**断电**，用双公头 USB 线连接盒子靠近网口的 USB 口与电脑 USB 口；按住复位键/短接点（或使用免拆短接神器）保持短接，然后接通电源。
5. 工具识别设备后进度条开始走动，等待显示 **Success / 烧录成功**。
6. 点击 `停止`，关闭工具，拔掉 USB 线，接上 HDMI 与电源开机。首次开机初始化较慢，请耐心等待。

> 若刷完首次无法进入系统，断电重启一次通常可恢复；反复失败请检查 USB 线材、USB 口、短接方式，或确认是否为同一板级（DDR/WiFi 差异）。

---

## 校验下载文件

下载完成后建议先校验 SHA-256，与上表一致再刷机：

**Windows（PowerShell / CMD）**

```powershell
certutil -hashfile .\slimbox9.18-y2pro-final.img SHA256
```

**Linux / macOS**

```bash
shasum -a 256 slimbox9.18-y2pro-final.img
```

预期输出：

```text
eb709bba232a36a049d7e136e2df6c20a1bb2dc54f6f5e7816c9a77616ea0f65
```

---

## 仓库维护：如何发布固件附件

本仓库只存文本，固件以 GitHub Release 附件发布：

```bash
# 1. 推送 README
git remote add origin https://github.com/Q-God/lb2204-slimbox9.18-y2pro-firmware.git
git branch -M main
git push -u origin main

# 2. 在网页端：Releases → Draft a new release → 填 tag（如 v9.18-y2pro）
#    → 把 slimbox9.18-y2pro-final.img 拖进附件区 → Publish release
```

也可使用 GitHub CLI（需已登录且有 `repo` 权限）：

```bash
gh release create v9.18-y2pro "D:/迅雷下载/slimbox9.18-y2pro-final.img" \
  --title "slimBOXtv 9.18 - Skyworth Y2Pro" \
  --notes "Skyworth Y2Pro (franklin) slimBOXtv ATV 9.18 Android 9 线刷包"
```

---

## 免责声明

本固件为第三方 slimBOXtv 系统的归档备份，非创维或 slimBOXtv 官方发布，不附带任何形式的保修或技术支持。固件内含的第三方组件版权归各自所有者所有；仅用于个人设备维护与技术研究，请勿用于商业用途。使用本文件造成的任何设备损坏或数据丢失由使用者自行承担。
