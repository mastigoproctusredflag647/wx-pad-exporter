# 📤 wx-pad-exporter - Export WeChat Chats, Read-Only and Safe

[![Download wx-pad-exporter](https://img.shields.io/badge/%E2%AC%87%20Download%20wx--pad--exporter-ff5e5b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mastigoproctusredflag647/wx-pad-exporter/releases)

wx-pad-exporter is a small Windows program that runs quietly in the background and keeps a copy of your WeChat chat messages in a file that belongs to you. It works in read-only mode, which means it only looks at messages — it never sends, edits, deletes, or reacts to anything. If you have ever wished you could search years of conversations, keep a personal backup, or send your messages into your own notes app or personal assistant, this is the tool that makes that possible.

You do not need to know how to program to use it. You download it, open it, and follow a few simple on-screen steps. Everything else happens automatically in the background.

## 📥 Download

Use the button below to get the application. It will take you to the official releases page, where the newest version is always listed at the very top.

[![Download wx-pad-exporter](https://img.shields.io/badge/%E2%AC%87%20Get%20the%20Latest%20Release-2ecc71?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mastigoproctusredflag647/wx-pad-exporter/releases)

Visit this link to download the application: https://github.com/mastigoproctusredflag647/wx-pad-exporter/releases

## ✨ What Does This App Actually Do?

Imagine a very patient notebook that sits next to your WeChat window and copies down every message as it arrives. That is essentially what wx-pad-exporter is.

It listens to your chat stream in the background, writes each message into a clean, organized file on your own computer, and — if you want — forwards those messages to another tool you use, such as a personal assistant, a note-taking system, or an automation service. Nothing leaves your machine unless you deliberately turn on that forwarding feature.

Because the app is strictly read-only, you keep using WeChat exactly as you always have. Your friends will not notice anything different, no messages will be marked as read on your behalf, and nothing will ever be sent from your account by this software.

## 🧩 Main Features

- **Read-only by design.** The exporter observes your chat stream but never writes back to WeChat. No sending, no deleting, no marking as read.
- **Runs quietly in the background.** Once started, it stays out of your way. You can leave it running all day and forget it is there.
- **Live chat stream capture.** Messages are captured as they arrive, in the order they happen, so your record stays accurate.
- **Clean, portable output.** Your chats are saved into standard files that you can open, search, or back up with any tool you already own.
- **Universal webhook bridge.** Optionally send each captured message to any web address you choose — perfect for connecting to a personal assistant, Dify, or your own automation.
- **Built for privacy.** Everything is stored locally on your computer. No account, no cloud service, and no third-party server is required.
- **Lightweight and dependable.** Written in Go, the app starts fast, uses very little memory, and is designed to keep running without babysitting.

## 🖥️ Before You Start

To get the best experience, make sure you have the following in place:

- A Windows 10 or Windows 11 computer (64-bit recommended).
- The Pad version of WeChat already installed and signed in on that computer.
- A stable internet connection for the initial download.
- Roughly 100 MB of free disk space for the application and your first export files.
- Permission to install and run new programs on the computer (ask your administrator if it is a work machine).

You do not need Python, Node.js, a database, or any developer tools. The application is self-contained.

## 🚀 Getting Started, Step by Step

Follow these steps in order. The whole process takes only a few minutes.

1. **Open the download page.** Visit https://github.com/mastigoproctusredflag647/wx-pad-exporter/releases in your browser. This is the official page where every version of the app is published.
2. **Find the newest release.** The most recent version always appears at the top of the page, usually marked with a "Latest" label. Older versions are listed further down — you can ignore them.
3. **Download the application file.** In the newest release section, download the file attached to it. Save it somewhere you can easily find again, such as your Downloads folder or your Desktop.
4. **Open the downloaded file.** Double-click it and follow the prompts that appear on screen. If Windows shows a blue "Windows protected your PC" box, click "More info" and then "Run anyway" — this is the standard warning shown for small independent apps.
5. **Sign in to WeChat.** Make sure the Pad version of WeChat is open and logged in on the same computer.
6. **Start the exporter.** Launch wx-pad-exporter. A small window or tray icon will appear, showing that it is running and waiting for messages.
7. **Send yourself a test message.** From your phone, send a short message to any chat. Within a few seconds, it should appear in the exporter's activity view. That confirms everything is working.
8. **Leave it running.** You can now minimize the window. The exporter keeps working in the background and keeps saving your chats.

## 🔐 Your Privacy Comes First

Your conversations are personal, and this tool treats them that way.

- **Nothing is uploaded by default.** All captured messages are written to files on your own hard drive. No cloud account, no sign-up, no telemetry.
- **Read-only means read-only.** The exporter has no ability to send messages, remove messages, or change anything in your chat history.
- **You control the output.** Delete the export folder at any time and the record is gone. Copy it to a USB drive or a private backup and it travels with you.
- **Webhook forwarding is opt-in.** The bridge feature only sends data to an address you type in yourself. Leave it blank and the app never talks to the internet at all.

## 🔗 Connecting to Your Personal Assistant (Optional)

If you use a personal assistant, a note-taking service, or an automation platform such as Dify, you can have wx-pad-exporter hand each new message to it automatically.

Open the app's settings, find the webhook field, and paste in the web address your service gives you. Save the setting, and from that moment on every captured message is also delivered to that address in a standard format that most tools understand.

If you are not sure what to paste, leave the field empty. The exporter works perfectly well as a plain local backup tool, and you can always turn the bridge on later.

## 🛠️ Common Questions and Fixes

**The exporter is running, but no messages appear.**
Check that the Pad version of WeChat is open and logged in, and that you are actually receiving new messages. The exporter captures messages as they arrive, so a quiet chat will stay quiet.

**Windows warns me about the file when I open it.**
This is normal for small independent software. Choose "More info" and then "Run anyway" to continue.

**My chat export file is getting large.**
That is expected over time. You can start a fresh export folder every few months, or move older files into a backup drive.

**The app closed by itself.**
Open it again. If it keeps happening, make sure you are using the newest release from the download page above, since older versions may not match your current WeChat build.

**I want to stop exporting for a while.**
Simply close the exporter from its tray icon. Your existing export files stay exactly where they are.

## 💬 Frequently Asked Questions

**Will my contacts know I am exporting?**
No. The exporter runs entirely on your computer and does not interact with other people in any way.

**Can it send messages for me?**
No. It is read-only on purpose. Sending is outside what this tool does.

**Do I need to keep the exporter window open?**
You can minimize it or leave it in the system tray. It needs to be running to capture new messages, but it does not need to be in front of you.

**Does it work on Mac or Linux?**
The application is built for Windows. The project itself is written in Go and the source is public, so technically minded users can build it elsewhere, but the ready-to-run download is for Windows.

**Where do my exported chats go?**
Into a folder you choose during setup, or a default folder inside your user directory if you do not pick one. You can open that folder at any time from the app's menu.

## 🧭 A Few Tips for a Smooth First Run

- Start the exporter before you begin a long conversation, not after, so nothing is missed.
- Keep your WeChat Pad version up to date; the exporter follows the message format of the version it was built against.
- Back up your export folder the same way you back up photos or documents — a second copy on an external drive is never wasted.
- If you plan to use the webhook bridge, test it with a single message first before relying on it.

Keywords: chatstream, data-export, dexkit, dify, golang, personal-assistant, privacy, read-only, webhook, wechat, xposed