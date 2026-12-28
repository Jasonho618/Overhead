<p align="center"><strong>简体中文</strong>　·　<a href="README.en.md">English</a></p>

<p align="center"><img src="images/icon.png" width="88" alt="Overhead"></p>
<h1 align="center">Overhead</h1>
<p align="center"><strong>让 Mac 保持唤醒，直到计时结束。</strong><br>编译项目、跑脚本、等 Agent 完成任务时，不用隔几分钟就回来动一下鼠标。</p>
<p align="center"><a href="https://github.com/Jasonho618/Overhead/releases/download/v0.7.2/Overhead-0.7.2-arm64.dmg"><strong>下载 Overhead 0.7.2 Beta（DMG）</strong></a>　·　<a href="docs/guide.md">安装指南</a>　·　<a href="https://github.com/Jasonho618/Overhead/issues/new/choose">问题反馈</a></p>

按 <kbd>⌥ Option</kbd> + <kbd>空格</kbd> 或点菜单栏的对勾，选择一段时间。看到绿色的「唤醒中」后，按 <kbd>Esc</kbd> 收起面板。**面板收起后，倒计时仍会继续。**

![主面板中央显示剩余时间，左侧是剪贴板，右侧是快捷记事](images/panel.png)

[防休眠](#防休眠)　·　[安装](#第一次使用)　·　[剪贴板](#剪贴板)　·　[快捷记事](#快捷记事)　·　[个性化设置](#个性化设置)　·　[更新与反馈](#更新与反馈)

## 防休眠

午休前启动了一次构建，估计还要四十分钟。点「1 小时」，就可以离开电脑了。时间一到，Overhead 会结束这次防休眠，Mac 恢复原来的休眠设置。**使用 MacBook 时请保持开盖。**

<p align="center"><img src="images/timer.png" width="360" alt="单栏防休眠面板显示两小时倒计时，预计 14:30 结束"></p>

| 使用场景 | 怎么设置 |
| --- | --- |
| 构建、下载或导出视频 | 选 30 分钟、1 小时、2 小时或 4 小时。屏幕可以照常熄灭。 |
| 不确定脚本或 Agent 要跑多久 | 选「不限时」。任务完成后手动关闭「保持唤醒」。 |
| 演示或查看实时进度 | 开启「屏幕常亮」。系统的锁屏设置仍然生效。 |
| 没接电源 | 开启「低电量停止」，选择电量阈值。电量降到该值时，防休眠自动结束。 |

只需要上图这样的计时器？在「设置 → 通用」里打开「仅使用防休眠」。剪贴板追踪会暂停，已有记录和笔记都会保留。关闭该选项即可恢复三栏。

## 第一次使用

1. 打开苹果菜单  →「关于本机」，确认 Mac 使用 Apple 芯片，系统版本为 macOS 15.4 或更高。
2. 打开下载的 DMG，把 Overhead 拖到「应用程序」，然后推出磁盘映像。
3. 从「应用程序」打开 Overhead。第一次使用时，剪贴板追踪和防休眠默认关闭，你可以按需开启。

> 此 Beta 版未经 Apple 公证，macOS 可能会阻止首次打开。请先查看[安装包校验与首次打开说明](docs/guide.md#下载与安装)。如果旧版装过合盖辅助服务，请先按[迁移指南](docs/guide.md#安装之前)处理，再替换应用。

## 剪贴板

在左栏点「…」开启「剪贴板追踪」。连续复制几个链接后，点一下想找回的那条，再回到原来的应用按 <kbd>⌘</kbd> + <kbd>V</kbd> 粘贴。

![剪贴板教程，蓝框标出了点击后可重新复制的历史记录](images/clipboard.png)

- **收藏常用内容**　点记录旁的星标保存，再点列表顶部的星标，只看收藏。
- **取回图片**　点缩略图查看大图，再切到聊天窗口或文档里粘贴。
- **保护隐私**　开启追踪时会读取当前剪贴板。复制密码前请暂停追踪，等剪贴板内容换成普通文本后再恢复。

## 快捷记事

**先记下想法，再整理格式。** 点右栏右上角的新建按钮，输入内容。第一个非空行会成为标题。点编辑区左下角的「＋」打开样式菜单，给文字加上标题或列表。

![快捷记事教程，左下角的加号可打开文字样式菜单](images/formatting.png)

### 边查资料，边写笔记

点右栏顶部的独立窗口按钮，把笔记放在浏览器旁边。左侧输入关键词查找旧笔记，右侧继续编辑。笔记以 Markdown 文件保存在本机。

<p align="center"><img src="images/writer.png" width="640" alt="独立记事窗口，左侧是搜索框和笔记列表，右侧是今天的小计划"></p>

## 个性化设置

点击中栏右上角的滑杆图标打开设置。下图以「在外接显示器上显示灵动岛」为例，接上显示器后也可以从屏幕顶部打开面板。

![设置教程，蓝框标出外接显示器上的灵动岛开关](images/settings.png)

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
