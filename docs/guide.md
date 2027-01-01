# Overhead 0.8.6 Beta 安装与使用指南 / Guide

## 安装之前

需要 **Apple 芯片**（M 系列）及 **macOS 15.4 或更高版本**。升级前请先开盖，等正在运行的任务跑完，关掉「保持唤醒」并退出旧版（顺手备份一下笔记更稳妥）。

- **从 0.8.4 或更早版本升级**　旧更新通道已停用。若看到「更新并重启」，请选择「稍后」。请从 [GitHub Releases](https://github.com/Jasonho618/Overhead/releases) 下载新版 DMG，按下方步骤手动安装。若合盖服务需要重新授权，开盖并关闭唤醒，点合盖开关旁的 ⓘ，选择「一键修复」。
- **如果装过早期内测脚本版合盖服务**：无需降级或手动卸载。使用原账户，从「应用程序」启动新版，点「一键迁移」。选了「稍后」也可点合盖开关旁的 ⓘ 重试。按提示授权并允许后台运行，迁移完成后再手动开启合盖防休眠。若校验失败，请复制自检信息反馈，切勿自行删除服务文件。

## 下载与安装

1. 前往 [GitHub Releases](https://github.com/Jasonho618/Overhead/releases) 下载对应版本的 `.dmg` 安装包（如需校验，可一并下载同名的 `.dmg.sha256`，无需下载自动生成的 Source code 压缩包）。
2. *(可选)* 在终端校验安装包完整性（两个文件需放在同一目录且保持原文件名）：

~~~sh
cd "$HOME/Downloads"
shasum -a 256 -c Overhead-0.8.6-arm64.dmg.sha256
~~~

3. 打开 DMG，把 `Overhead` 拖入「应用程序」文件夹，推出磁盘映像后从「应用程序」启动。
4. **首次打开若被系统拦截**：当前免费测试版暂未做 Apple 公证。如果只提示“无法验证开发者”，确认安装包来自官方 Release 后，可按 [Apple 官方指引](https://support.apple.com/zh-cn/102445)到「系统设置 → 隐私与安全性」底部点击「仍要打开」。若系统提示“文件已损坏”或“含恶意软件”，请立即停止安装，不要关闭系统安全保护。

## 合盖防休眠注意事项

请确保应用安装在 `/Applications/Overhead.app`。保持开盖，选好唤醒时长后打开「合盖防休眠」并完成管理员授权；若系统提示允许后台项目，到「系统设置 → 通用 → 登录项与扩展」里打开 Overhead 后再试（只用普通开盖防休眠无需安装此服务）。

- **确认点亮再合盖**：看到合盖开关确实处于开启状态后再合上屏幕。拔插外接显示器或切换电源时若短暂显示「正在复核…」，请先保持开盖等几秒。
- **注意通风散热**：合盖防休眠会临时阻止整台 Mac 睡眠，请放在通风的硬质桌面上，**切勿放进包里带走运行**；收纳前先关掉「保持唤醒」。
- **异常自检**：若遇到保护中断或异常退出后仍不休眠，先确认没有开启其他防休眠软件，再点合盖开关旁的 `ⓘ` 查看自检诊断或按提示恢复。

## 日常更新与卸载

- **日常使用与更新**　按 ⌥ 空格展开，按 Esc 收起。复制敏感信息前建议暂停剪贴板追踪。在「设置 → 关于 → 软件更新」检查更新，选择「下载新版」。校验完成后点「在访达中显示」，或稍后到「下载」文件夹找 DMG。等任务结束后关闭防休眠、退出应用，打开 DMG，把新版拖入「应用程序」，选择「替换」并手动启动。
- **干净卸载**：先开盖并关闭保持唤醒。若装过合盖服务，先到「设置 → 防休眠 → 卸载辅助服务」移除服务，再关掉「登录时自动启动」并退出应用，最后将应用移至废纸篓。应用删除后本地笔记与剪贴板历史不会自动清空，可参考[隐私与数据位置说明](../PRIVACY.md)备份后按需清理。

---

## English

### Before You Install

Requires **Apple silicon** and **macOS 15.4 or later**. Before upgrading, keep the lid open, wait for active jobs to finish, turn off **Stay awake**, and quit the old app.

- **Upgrading from 0.8.4 or earlier** — The previous feed has been retired. Dismiss any old Update and Restart prompt and download the DMG from [GitHub Releases](https://github.com/Jasonho618/Overhead/releases). Quit Overhead and drag the new app to Applications. Choose Replace. If prompted to reauthorize closed-lid mode, open ⓘ and choose Repair.
- **Legacy internal builds**: No downgrade or manual removal is needed. Launch the new app from Applications using the original account. Choose **Migrate**, or retry via ⓘ next to Closed-Lid Mode. Approve background activity if prompted, then enable closed-lid mode manually. If verification fails, copy the diagnostics instead of deleting service files.

### Download & First Launch

1. Download the `.dmg` (and optional `.dmg.sha256` checksum file) from [Releases](https://github.com/Jasonho618/Overhead/releases) and verify with the `shasum` command above if desired.
2. Open the DMG, drag `Overhead` into `/Applications`, eject the disk image, and launch it from Applications.
3. **If Gatekeeper blocks first launch**: Because this beta is not notarized by Apple yet, macOS may show an “unverified developer” dialog. Follow [Apple’s official instructions](https://support.apple.com/en-us/102445) under **System Settings → Privacy & Security → Open Anyway** if you trust the verified download. Never disable global system protections if macOS reports a damaged or malicious file.

### Closed-Lid Mode, Updates & Uninstalling

- **Closed-lid mode**: Keep Overhead in `/Applications/Overhead.app`. Pick a duration, enable **Closed-lid mode**, approve the helper, and allow Overhead under **Login Items & Extensions** if prompted. Wait for the switch to turn on (and for **Rechecking…** to clear after unplugging displays) before closing the lid. Keep your Mac on a hard, ventilated desk—**never run it inside a bag**—and stop Stay awake before packing up. Click `ⓘ` anytime for diagnostics or repair.
- **Updates & uninstalling** — Choose **Settings → About → Software Update → Download Update**. When the disk image has been verified, use Show in Finder or open it later from Downloads. Quit the app, drag the new copy to Applications and choose Replace. To uninstall cleanly, stop Keep Awake, remove the helper in **Settings → Keep Awake** if installed, disable Launch at Login, quit, and trash the app. See [Privacy](../PRIVACY.md) for local note and clipboard file locations before deleting data.
