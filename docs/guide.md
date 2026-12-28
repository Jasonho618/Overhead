# Overhead 0.8.3 Beta 使用指南 / Guide

## 安装之前

适用于 Apple 芯片、macOS 15.4 或更高版本。更新前先开盖，等任务结束，关闭「保持唤醒」，备份笔记。手动安装时请先退出旧版。

- 从 0.8.1 或更早版本升级，按下方步骤手动安装。更新后若合盖服务需要重新授权，请开盖并关闭「保持唤醒」，点合盖开关旁的 ⓘ →「一键修复」。
- 如果使用过带旧版脚本服务的内部版本，请先在旧版「设置 → 防休眠」卸载辅助服务，确认系统允许睡眠后再更换。无法确认时，请保留旧版并检查诊断信息。

## 下载与安装

1. 在 [Releases](https://github.com/Jasonho618/Overhead/releases) 选择同一版本的 .dmg 和 .dmg.sha256。不要下载自动生成的 Source code。首次从 0.7.0 或更早版本升级需要手动下载。
2. 可在终端进入下载文件夹核验完整性。两个文件必须在同一文件夹并保持原名。校验不符时请停止安装。

~~~sh
cd "$HOME/Downloads"
shasum -a 256 -c Overhead-0.8.3-arm64.dmg.sha256
~~~

3. 备份笔记。手动安装时请先退出旧版。打开 DMG，将 Overhead 拖到「应用程序」，推出镜像后从应用程序启动。
4. 测试版未经 Apple 公证，macOS 可能拦截。若只提示无法验证开发者，请在确认来源且理解风险后参阅 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。如果提示已损坏、含恶意软件或被组织策略禁止，请停止安装，不要关闭系统保护。

## 合盖防休眠

将应用安装到 /Applications/Overhead.app。保持开盖，选择时长，打开「合盖防休眠」，批准管理员请求。若系统要求，允许 Overhead 后台项目后重试。只用普通防休眠不需要安装合盖服务。

确认开关已开启再合盖。合盖会临时禁止整台 Mac 睡眠，请放在通风的硬质桌面上。不要放进包里运行。更换外屏或电源时，等「正在复核…」结束并确认合盖保护仍开启。若保护中断，保持开盖并点击 ⓘ。异常退出后若仍无法睡眠，请先排除其他防休眠工具并确认设置归属，再按自检提示恢复。

## 使用和更新

按 ⌥ 空格打开面板，按 Esc 收起。左侧查看剪贴板，中间选择唤醒时长，右侧写 Markdown。笔记目录以设置页为准。复制敏感信息前请暂停追踪。保持唤醒不保证网络和远程任务连续。

在「设置 → 关于 → 软件更新」检查。默认每日检查，下载前需要确认。从 0.8.2 起可选「更新并重启」。安装前会等待唤醒任务结束，保存编辑内容并退出。新版启动失败时尝试恢复原版。若无法自动安装，可用「下载」中的 DMG 手动安装。若遇到问题，在「关于 → 问题反馈」选择模板。请勿提交私人笔记、密码、设备序列号或未经处理的日志。

## 卸载和数据

开盖并停止唤醒，确认系统允许睡眠。如果安装过合盖服务，在「设置 → 防休眠」中选择「卸载辅助服务」，再关闭登录启动，确认任务结束后正常退出。移除应用不清除本地资料。请先核对[数据位置和隐私说明](../PRIVACY.md)，备份后再按需清理历史、图片或草稿。不要删除仍在使用的笔记文件夹或旧版共用目录。

## English

Requires Apple silicon and macOS 15.4 or later. Open the lid, finish your tasks and stop Stay awake before upgrading. Install manually if upgrading from 0.8.1 or earlier. If the helper needs approval again, click ⓘ next to Closed-lid mode and choose the repair option. Remove legacy script-based helpers in the old app first.

Install in /Applications/Overhead.app. Choose a duration, turn on Closed-lid mode and approve the helper. Allow Overhead under Login Items & Extensions if prompted. Check the switch before closing the lid and after unplugging a monitor. While the app is rechecking, keep the lid open. If interrupted, click ⓘ for diagnostics. This mode temporarily disables system sleep for all users. Keep your Mac on a hard, ventilated surface and out of bags. Stop the session and confirm sleep is restored before packing up. Before deleting Overhead, remove the helper in Settings → Keep Awake.

Download the DMG and its matching SHA-256 file from Releases. Check the files with the command above. Stop if verification fails. Back up your notes, quit the old app, drag Overhead into Applications, then eject the disk image. Apple has not notarized this beta. If macOS blocks it, review [Apple’s guidance](https://support.apple.com/en-us/102445). Do not disable system protections.

Use Option–Space to open and Esc to hide. Settings → About contains Software Update and Feedback. Checks run daily unless disabled. From 0.8.2 onward, choose Update and Restart to install after your session ends. If launch fails, Overhead tries to restore the previous version. For manual installation, use the DMG in Downloads. Remove sensitive details before filing public issues. To uninstall, turn off login launch, quit and remove the app. Review [Privacy](../PRIVACY.md) before removing local files. Keep backups of notes and older shared folders.
