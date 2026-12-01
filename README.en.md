[简体中文](README.md)

# Float Chat

**Run Codex on Mac. Follow up on iPhone. Glance at unread results on Apple Watch.**

> **Developer preview** · Demos and trial feedback are open. Public downloads aren’t available yet.

![Float Chat across three devices. The English Mac task panel and iPhone home, alongside the Apple Watch workflow.](assets/fuguang-cover-en.jpg)

Run several Codex chats side by side without repeatedly switching windows to check what changed. When you step away, open Float Chat on Apple Watch to see which chats have finished. Pick up your iPhone to read the result, inspect an attachment, or reply in the original chat.

![Animated walkthrough across three devices. See new results on Mac, read questions and attachments on iPhone, and check unread completions on Apple Watch.](assets/fuguang-workflow-en.gif)

The Mac and iPhone images show the English Float Chat interface with sample tasks. The Mac panel was rendered on macOS and the iPhone screens were captured in the iOS Simulator. The Apple Watch scene explains how unread results sync through a paired iPhone.

[Mac interface](assets/screenshots/mac-en.png) · [iPhone home](assets/screenshots/iphone-home-en.png) · [iPhone task detail](assets/screenshots/iphone-detail-en.png)

## One workflow across three devices

| Device | When to use it |
| --- | --- |
| **Mac** | Run UI changes, tests, and documentation tasks in parallel. The capsule shows running chats and lights up for new results. Select a task to open its original chat. |
| **iPhone** | See the question Codex is waiting on, read the latest reply or chat history, and open attachments. Type, dictate, or attach a file to follow up in the same chat. |
| **Apple Watch** | Open Float Chat for a quick look at completed chats you haven’t read. Tap a task title to open that chat on your Mac. |

## What’s in the preview

- **Mac capsule.** See parallel chats, unread results, and recorded model and access settings. Open a chat’s ellipsis menu to see project-wide token usage and an estimated value in USD at standard API rates.
- **iPhone task view.** See elapsed time and token usage for the current or latest turn. Read results and history, open images, links, and supported attachments, and follow up in the original chat with text, dictation, photos, videos, or files. Attachments can total up to 12 MB per message. Videos sync to the Mac and the chat receives the file path.
- **Apple Watch unread completions.** Sync the list through the paired iPhone and see the completion effect inside the watch app. You can also send a new draft to Mac to review and submit there.
- **Dynamic Island.** See how many projects are running. When Float Chat syncs a new completion, its logo pulses in blue, purple, and pink for about five seconds.
- **Project organization.** Find chats with shared keywords and review the suggestion before organizing them.
- **Local monitoring.** Float Chat reads Codex task records on the Mac. Paired devices request content as needed. Cross-network traffic is encrypted through the relay.

![The Float Chat logo pulses five times on the Dynamic Island when a sample task completes.](fuguang-island-logo.gif)

*Completion effect captured in the iOS Simulator with a sample task. The API price is an estimate for comparing usage. Usage with missing details or rates is shown separately.*

## Developer preview

Float Chat is an independent project for Codex desktop users on Apple silicon Macs. iPhone and Apple Watch require test builds. Apple Watch communicates with Mac through its paired iPhone. With a relay configured, iPhone can connect over another Wi-Fi network or cellular data while the Mac stays awake and Float Chat is running. Opening task details over cellular data has been verified on an iPhone. Reconnection reliability is still being tested.

Public iPhone and Apple Watch distribution, native lock-screen push notifications, and background Dynamic Island updates are in development or testing. Model defaults and approval decisions are managed in Codex.

**Interested in trying Float Chat?** If you run several Codex chats on a Mac, tell us about a result you missed, a question that left a task waiting, or a chat you wanted to continue away from your desk. Use sample names and paths in your report. [Request a trial or share feedback](https://github.com/Jayszcpro/fuguang-codex/issues/new/choose)
