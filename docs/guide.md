# Overhead 0.7.2 Beta 使用指南 / Guide

## 安装之前

适用于 Apple 芯片、macOS 15.4 或更高版本。这份发行包只提供开盖保持唤醒。若旧版本装过合盖服务，先接通电源、保持开盖，等原任务结束，关闭保持唤醒，在旧版设置中卸载辅助服务。确认系统允许睡眠后再切换。无法确认时请继续使用原版并保留诊断信息。新包不会接管或移除旧服务。

## 下载与安装

1. 在 [Releases](https://github.com/Jasonho618/Overhead/releases) 选择同一版本的 .dmg 和 .dmg.sha256。不要下载自动生成的 Source code。首次从 0.7.0 或更早版本升级需要手动下载。
2. 可在终端进入下载文件夹核验完整性。两个文件必须在同一文件夹并保持原名。校验不符时请停止安装。

~~~sh
cd "$HOME/Downloads"
shasum -a 256 -c Overhead-0.7.2-arm64.dmg.sha256
~~~

3. 备份笔记并退出旧版。打开 DMG，将 Overhead 拖到「应用程序」，推出镜像后从应用程序启动。
4. 测试版未经 Apple 公证，macOS 可能拦截。若只提示无法验证开发者，请在确认来源且理解风险后参阅 [Apple 官方说明](https://support.apple.com/zh-cn/102445)。如果提示已损坏、含恶意软件或被组织策略禁止，请停止安装，不要关闭系统保护。

## 使用和更新

按 ⌥ 空格打开面板，按 Esc 收起。左侧查看剪贴板，中间选择唤醒时长，右侧写 Markdown。笔记目录以设置页为准。复制敏感信息前请暂停追踪。保持唤醒不保证网络和远程任务连续。

在「设置 → 关于 → 软件更新」检查。默认每日检查，下载前需要确认。软件不会替你退出或覆盖安装。若遇到问题，在「关于 → 问题反馈」选择模板。请勿提交私人笔记、密码、设备序列号或未经处理的日志。

## 卸载和数据

关闭登录启动，确认任务结束后正常退出。移除应用不清除本地资料。请先核对[数据位置和隐私说明](../PRIVACY.md)，备份后再按需清理历史、图片或草稿。不要删除仍在使用的笔记文件夹或旧版共用目录。

## English

Requires Apple silicon and macOS 15.4 or later. This build only supports keeping your Mac awake with the lid open. If an older version installed a lid helper, finish all wake sessions and remove it in the old app’s settings before switching. Keep using your old version if recovery is uncertain.

Download the DMG and its matching SHA-256 file from Releases. Check the files with the command above. Stop if verification fails. Back up your notes, quit the old app, drag Overhead into Applications, then eject the disk image. Apple has not notarized this beta. If macOS blocks it, review [Apple’s guidance](https://support.apple.com/en-us/102445). Do not disable system protections.

Use Option–Space to open and Esc to hide. Settings → About contains Software Update and Feedback. Checks run daily unless disabled. Downloads require confirmation and installation is manual. Remove sensitive details before filing public issues. To uninstall, turn off login launch, quit and remove the app. Review [Privacy](../PRIVACY.md) before removing local files. Keep backups of notes and older shared folders.
