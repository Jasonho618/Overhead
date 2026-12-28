<p align="center"><img src="images/icon.png" width="88" alt="Overhead"></p>
<h1 align="center">Overhead</h1>
<p align="center">在 Mac 屏幕顶部找回复制过的内容、设置防休眠计时，或随手记下一个想法。</p>
<p align="center"><a href="https://github.com/Jasonho618/Overhead/releases/download/v0.7.2/Overhead-0.7.2-arm64.dmg"><strong>下载 Overhead 0.7.2 Beta（DMG）</strong></a>　·　<a href="docs/guide.md">安装指南</a>　·　<a href="https://github.com/Jasonho618/Overhead/issues/new/choose">问题反馈</a>　·　<a href="docs/guide.md#english">English</a></p>

![主面板从左到右依次为剪贴板、防休眠计时和快捷记事](images/panel.png)

按 <kbd>⌥ Option</kbd> + <kbd>空格</kbd> 打开面板，按 <kbd>Esc</kbd> 收起。也可以直接点击菜单栏里的对勾图标。

[剪贴板](#剪贴板)　·　[防休眠](#防休眠)　·　[快捷记事](#快捷记事)　·　[个性化设置](#个性化设置)　·　[更新与反馈](#更新与反馈)

## 第一次使用

1. 打开苹果菜单  →「关于本机」，确认 Mac 使用 Apple 芯片，系统版本为 macOS 15.4 或更高。
2. 打开下载的 DMG，把 Overhead 拖到「应用程序」，然后推出磁盘映像。
3. 从「应用程序」打开 Overhead。第一次使用时，剪贴板追踪和防休眠默认关闭，你可以按需开启。

> 此 Beta 版未经 Apple 公证，macOS 可能会阻止首次打开。请先查看[安装包校验与首次打开说明](docs/guide.md#下载与安装)。如果旧版装过合盖辅助服务，请先按[迁移指南](docs/guide.md#安装之前)处理，再替换应用。

## 剪贴板

**刚复制了第二个链接，又想用回第一个？** 在左栏点「…」开启「剪贴板追踪」。需要时，点一下历史记录里的链接，就能回到原来的应用按 <kbd>⌘</kbd> + <kbd>V</kbd> 粘贴。

![剪贴板教程，蓝框标出了点击后可重新复制的历史记录](images/clipboard.png)

- **收藏常用内容**　点记录旁的星标保存，再点列表顶部的星标，只看收藏。
- **取回图片**　点缩略图查看大图，再切到聊天窗口或文档里粘贴。
- **保护隐私**　开启追踪时会读取当前剪贴板。复制密码前请暂停追踪，等剪贴板内容换成普通文本后再恢复。

## 防休眠

**下载大文件时，让 Mac 保持清醒两小时。** 在中栏点「2 小时」，看到绿色的「唤醒中」和预计结束时间，就可以收起面板了。

<p align="center"><img src="images/timer.png" width="360" alt="已选择两小时，计时器显示唤醒中，预计 14:30 结束"></p>

- 只想让任务继续运行，可以让「屏幕常亮」保持关闭。演示时需要持续显示画面，再打开它。
- 用电池时，可以开启「低电量停止」并选择电量阈值。任务提前完成，直接关闭「保持唤醒」。
- **请保持笔记本开盖。** 这个版本不支持合盖防休眠。

## 快捷记事

**先记下想法，再整理格式。** 点右栏右上角的新建按钮，输入内容。第一个非空行会成为标题。点编辑区左下角的「＋」打开样式菜单，给文字加上标题或列表。

![快捷记事教程，左下角的加号可打开文字样式菜单](images/formatting.png)

### 边查资料，边写笔记

点右栏顶部的独立窗口按钮，把笔记放在浏览器旁边。左侧输入关键词查找旧笔记，右侧继续编辑。笔记以 Markdown 文件保存在本机。

<p align="center"><img src="images/writer.png" width="640" alt="独立记事窗口，左侧是搜索框和笔记列表，右侧是今天的小计划"></p>

## 个性化设置

点击中栏右上角的滑杆图标打开设置。下图以「在外接显示器上显示灵动岛」为例，接上显示器后也可以从屏幕顶部打开面板。

![设置教程，蓝框标出外接显示器上的灵动岛开关](images/settings.png)

- **只想用计时器**　打开「仅使用防休眠」，两侧面板会隐藏，剪贴板追踪也会暂停。已有记录和笔记会保留。
- **调整显示方式**　在「通用」里选择外观和语言，在「触发方式」里选择常用的打开入口。

## 更新与反馈

打开「设置 → 关于」，窗口底部有三个入口。

<p align="center"><img src="images/about.png" width="360" alt="关于 Overhead 窗口底部的软件更新、查看教程和问题反馈按钮"></p>

| 入口 | 可以做什么 |
| --- | --- |
| 软件更新 | 默认每天自动检查一次，也可手动检查。收到提醒后，确认下载并手动安装。 |
| 查看教程 | 重新打开图文教程，跟着蓝框找到各个按钮。 |
| 问题反馈 | [报告问题或提建议](https://github.com/Jasonho618/Overhead/issues/new/choose)。请写明系统版本和操作步骤，发图前遮住私人笔记与剪贴板内容。 |

[版本记录](CHANGELOG.md) · [历史下载](https://github.com/Jasonho618/Overhead/releases) · [隐私说明](PRIVACY.md) · [软件许可](LICENSE.md) · [私下报告安全问题](SECURITY.md)

© Jasonho618
