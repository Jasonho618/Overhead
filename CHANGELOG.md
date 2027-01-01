# Overhead 版本记录 / Changelog

## 0.8.6 Beta · 构建 47

- 改善反复切换供电和外屏后合盖保护的自动恢复。恢复成功时保留原倒计时。更新了提交反馈前的隐私提醒。
- Improved closed-lid recovery after repeated power and display changes. Recovery preserves the timer. Updated the privacy reminder for feedback.

## 0.8.5 Beta · 构建 46

- 更新改为下载后手动安装。Overhead 验证安装包并保存到「下载」，不会退出、替换应用或重启。旧版用户请从 GitHub 手动下载本版。
- Updates now save a verified DMG to Downloads. Overhead stays open and leaves installation to you. Users on older versions should download this release directly from GitHub.

## 0.8.4 Beta · 构建 45

- 安装过早期脚本版合盖服务的用户可以直接迁移，无需降级。迁移前会检查账户、文件和睡眠状态。
- 内建屏幕刘海展开时，左右上角以小圆弧衔接屏幕边缘。外接屏胶囊保持原样。
- Migrate the early script-based lid helper without downgrading. Overhead checks account ownership, helper files and sleep status first.
- The expanded notch on the built-in display now curves into the screen edge. The external display pill is unchanged.

## 0.8.3 Beta · 构建 44

- **修复合盖状态提示残留**：关闭「保持唤醒」后会自动刷新系统睡眠状态，不再出现系统睡眠明明已恢复、面板却还挂着「需检查恢复」的情况。
- **支持一键「更新并重启」**：发现新版本后可直接下载校验，等手头的防休眠任务结束后自动替换重启；万一新版启动失败会自动回退旧版。
- **剪贴板开启更顺手**：首次使用时可直接在空列表里一键开启剪贴板追踪。
- Fixed a stale status warning where “Check sleep” could remain visible after normal system sleep had already been restored.
- Added **Update and Restart** (waits for active wake tasks to finish and rolls back automatically if the new build fails to launch), plus a one-click button to enable clipboard tracking directly from the empty state.

## 0.8.1 Beta · 构建 42

- **支持 MacBook 合盖防休眠**：首次开启并批准本地辅助服务后，合上盖子也能继续跑构建、脚本和 Agent 任务。
- **外接屏拔插更稳**：拔掉外接显示器时若后台服务响应稍慢，会保持原倒计时等待复核，真正恢复失败时才发提醒。
- Added **Closed-lid mode** for MacBooks (requires one-time administrator approval for the local helper).
- Improved display hot-plug handling so delayed helper replies no longer interrupt active countdowns unnecessarily.

## 0.7.2 Beta · 构建 40

- 「关于」窗口新增问题反馈入口，直达 GitHub Issues；补齐隐私说明、使用许可与第三方依赖声明。
- 本版仅支持开盖防休眠（不含合盖辅助服务；旧内测版用户升级前需先在旧版设置里卸载旧合盖服务）。
- Added a GitHub Feedback button in About along with Privacy, License, and third-party notices. Open-lid Keep Awake only in this build.

## 0.7.1 Beta · 构建 39

- 支持每日自动检查与手动检查 GitHub 更新，提供签名与 SHA-256 校验下载。
- Added daily and manual update checks with Ed25519 signature and SHA-256 verification.

## 0.7.0 Beta · 构建 38

- 「关于」窗口新增软件更新与反馈入口，活跃防休眠期间自动推迟更新提醒。
- Added Software Update and Feedback entries in About, deferring update prompts while a wake session is active.
