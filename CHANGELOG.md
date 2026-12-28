# 0.8.3 Beta · 44

- 关闭「保持唤醒」后，合盖状态会自动刷新，修复了睡眠已恢复时仍提示「需检查恢复」的问题。
- 支持「更新并重启」。新版启动失败时尝试回滚。剪贴板空列表新增开启按钮。
- Closed-lid status now clears automatically when sleep is restored.
- Update and Restart can restore the previous app if launch fails. You can enable clipboard history directly from the empty list.

# 0.8.1 Beta · 42

- MacBook 现在可以合盖保持唤醒。首次使用需批准辅助服务。
- 拔掉外接显示器后，如果服务回复稍慢，Overhead 会等待确认，保留原倒计时。无法恢复时才提示中断。

- MacBook users can now keep their Mac awake with the lid closed. The optional helper needs administrator approval.
- Overhead now waits for delayed replies when you unplug a display. The timer keeps running, and you only get an alert if protection fails.

# 0.7.2 Beta · 40

0.7.2 Beta 支持从「关于」打开 GitHub 反馈页面，补齐隐私、许可和第三方声明。
此包仅支持开盖保持唤醒，不含合盖辅助服务。若旧版已安装该服务，请先开盖、结束唤醒任务，并在旧版设置中卸载服务后再切换。依赖合盖防休眠的用户请跳过。安装包尚未经过 Apple 公证。

GitHub feedback and license updates. This beta requires an open lid. Stop wake sessions and uninstall any older lid helper in the previous app before switching. Skip this release if you rely on closed-lid mode. Not notarized by Apple.

# 0.7.1 Beta · 39

- 新增每日检查、手动检查、更新提醒与可取消的安装包下载。安装需手动确认和替换。
- Check daily or on demand, skip a release, or download a verified disk image. Install manually.

# 0.7.0 Beta · 38

- 在「关于」中新增软件更新与问题反馈入口。唤醒任务期间推迟更新重启。
- Added Software Update and Feedback under About. Update restarts wait for wake sessions to finish.
