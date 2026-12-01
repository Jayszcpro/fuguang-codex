[English](README.en.md)

# 浮光 · Codex 任务伴侣

**Mac 跑 Codex，iPhone 接着聊，Apple Watch 抬腕看完成。**

> **开发预览** · 目前开放演示和试用反馈，暂未提供公开安装包。

![浮光三端协作。Mac 任务面板、iPhone 任务首页和 Apple Watch 查看完成的协作方式。](assets/fuguang-cover-zh.jpg)

并行跑几条 Codex 聊天时，浮光让你少切几次窗口。离开桌面后，在手表上打开浮光，就能看到同步过来的未读完成。想看具体问题、检查附件或继续原聊天时，拿起 iPhone 就能跟进。

![三端接力动图。Mac 显示新结果，iPhone 展示待答问题和附件，Apple Watch 查看未读完成。](assets/fuguang-workflow-zh.gif)

Mac 画面来自本机运行的浮光界面，iPhone 画面来自 iOS 模拟器，均使用示例任务。Apple Watch 一幕说明手表如何经配对的 iPhone 获取未读完成。

[Mac 原生界面](assets/screenshots/mac-zh.png) · [iPhone 首页](assets/screenshots/iphone-home-zh.png) · [iPhone 任务详情](assets/screenshots/iphone-detail-zh.png)

## 三台设备，接着做同一件事

| 设备 | 什么时候用 |
| --- | --- |
| **Mac** | 同时让 Codex 改界面、跑测试、整理文档。浮光胶囊显示并行进度，新结果出现时边缘亮起，点任务标题回到原聊天。 |
| **iPhone** | 想知道 Codex 在等什么、刚做完什么。打开问题与选项、回复、记录或附件，再通过打字、听写或附文件继续原聊天。 |
| **Apple Watch** | 手边不方便拿手机，抬腕打开浮光看哪些任务完成后还没读。点任务标题，可以让 Mac 打开对应聊天。 |

## 功能一览

- **Mac 悬浮胶囊**　看并行聊天、未读结果和记录中的模型与访问设置。点聊天右侧的「···」，查看项目累计 Token 和按 API 单价折算的美元参考。
- **iPhone 任务详情**　任务主卡可看本轮用时和 Token 用量；详情可看最新输出和聊天记录，打开图片、链接和可预览附件。可用文字、听写、照片、视频或文件继续原聊天。附件每条合计最多 12 MB，视频会同步到 Mac 并把文件路径发进对应的聊天。
- **Apple Watch 未读完成**　通过配对的 iPhone 同步完成列表。在手表浮光内可看到完成光效，也可把一条新任务草稿预填到 Mac，在 Mac 上提交。
- **灵动岛**　显示运行中的项目数。同步到新完成结果时，浮光 Logo 以蓝、紫、粉彩光呼吸约五秒。
- **项目整理**　根据多个共同关键词找出可能相关的聊天，由你确认后再整理。
- **基础任务监控**　在 Mac 上读取本机 Codex 的任务记录。配对设备按需读取内容，跨网连接通过加密中继转发。

![浅色界面的灵动岛，任务完成后浮光标志呼吸五次。](fuguang-island-logo.gif)

*Logo 完成动效在 iOS 模拟器实录，使用示例任务。API 等值估算供比较用量，缺少明细或单价的部分会单独标识。*

## 当前测试范围

浮光是独立的开发测试项目，面向在 Apple 芯片 Mac 上使用 Codex 桌面版的用户。iPhone 和 Apple Watch 需要安装测试版，手表通过配对的 iPhone 与 Mac 通讯。配置跨网中继后，iPhone 可通过其他 Wi‑Fi 或蜂窝网络访问保持唤醒并运行浮光的 Mac。已在 iPhone 蜂窝网络上验证打开任务详情。跨网重连稳定性仍在验证。

iPhone 和 Apple Watch 的公开分发、锁屏原生推送及灵动岛后台更新仍在开发或测试。模型与默认权限在 Codex 中调整，审批决定在 Codex 中完成。

**想参与首轮试用？** 如果你每天在 Mac 上并行跑几条 Codex 聊天，欢迎留言说说你遇到过哪种情况：漏看结果、没发现任务在等你，或离开电脑后想接着处理。提交前请用示例替换真实项目名、账号和目录。[报名试用或提交反馈](https://github.com/Jayszcpro/fuguang-codex/issues/new/choose)
