<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/icon-dark.png">
  <img src=".github/assets/icon-light.png" width="128" height="128" alt="Aicord icon">
</picture>

# Aicord

A native Discord client for iOS and macOS, written in pure Swift 6 and SwiftUI.

![Swift 6](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white)
![iOS 26](https://img.shields.io/badge/iOS-26%2B-000000?logo=apple&logoColor=white)
![macOS 26](https://img.shields.io/badge/macOS-26%2B-000000?logo=apple&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-6-EA6532)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

[![Download IPA](https://img.shields.io/badge/Download_IPA-5865F2?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/keks-maker/Aicord/releases/latest/download/Aicord.ipa)

<sub>For iPhone and iPad with iOS 26 or later. The IPA is unsigned: install it with AltStore or SideStore, which sign it with your own Apple ID. This fork has no Mac download and no AltStore source; the Mac app, AltStore PAL and the AltStore source are offered by <a href="https://github.com/lakafior/Aicord">the original Aicord</a> and don't contain the changes of this fork.</sub>

</div>

---

## New in this fork

This is a fork of [lakafior/Aicord](https://github.com/lakafior/Aicord), which is itself a fork of [Paicord](https://github.com/llsc12/Paicord) by llsc12. The app is their work; this fork adds the following. Details are in [the changelog](CHANGELOG.md).

### Servers

The open server is marked in the server column, which you can swipe away on iPhone and iPad. Or pick servers from a grid at the top instead. Make server folders, name and color them, and drag servers in.

<table align="center">
<tr>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/server-column.png" width="180" alt="The server column with the open server marked">

<sub>Open server marked</sub>

</td>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/server-grid.png" width="180" alt="A grid of servers with direct messages and search">

<sub>Server grid</sub>

</td>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/server-folder.png" width="180" alt="A folder in the server grid">

<sub>Folders</sub>

</td>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/new-folder.png" width="180" alt="The New Folder sheet with a name and colors">

<sub>New folder</sub>

</td>
</tr>
</table>

### Translation

A translation replaces the message text, with a line below to switch back to the original. Automatic translation now starts, is more reliable and faster, and finished translations are remembered.

<table align="center">
<tr>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/translation.png" width="180" alt="A channel with messages translated into German">

<sub>Translated messages</sub>

</td>
</tr>
</table>

### German

Aicord speaks German, following the system's language or Aicord's own language setting.

<table align="center">
<tr>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/german-settings.png" width="180" alt="The settings in German">

<sub>Settings</sub>

</td>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/german-appearance.png" width="180" alt="The appearance settings in German">

<sub>Appearance</sub>

</td>
</tr>
</table>

### Bot forms

Bot forms show every kind of field Discord has: radio buttons, checkboxes, file upload, color picker and all select menus.

<table align="center">
<tr>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/bot-form.png" width="180" alt="A bot form with radio buttons and checkboxes">

<sub>Choices</sub>

</td>
<td align="center" valign="top">

<img src=".github/assets/screenshots/fork/bot-form-more.png" width="180" alt="A bot form with file upload and color picker">

<sub>Files and colors</sub>

</td>
</tr>
</table>

---

## Why a fork

The original Aicord is a fork of [Paicord](https://github.com/llsc12/Paicord) by [llsc12](https://github.com/llsc12). The upstream project doesn't accept AI-assisted pull requests, so the modernisation work lives here instead. Same app at heart, rebuilt on the newest Apple platforms with almost nothing but Apple's own frameworks.

## Highlights

<p align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/mac-chat-dark.png">
  <img src=".github/assets/screenshots/mac-chat-light.png" alt="Aicord on the Mac: a server's channels, a conversation with code and reactions, and the member list by role">
</picture>

</p>

<table align="center">
<tr>
<td align="center" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/iphone-server-dark.png">
  <img src=".github/assets/screenshots/iphone-server-light.png" width="180" alt="Swift Studio's channels on iPhone, with three people in a voice channel">
</picture>

<sub>Channels and voice</sub>

</td>
<td align="center" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/iphone-chat-dark.png">
  <img src=".github/assets/screenshots/iphone-chat-light.png" width="180" alt="A conversation on iPhone with a reply, a mention and reactions">
</picture>

<sub>Replies, mentions and reactions</sub>

</td>
<td align="center" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/iphone-showcase-dark.png">
  <img src=".github/assets/screenshots/iphone-showcase-light.png" width="180" alt="Images posted in a channel on iPhone">
</picture>

<sub>Images in the chat</sub>

</td>
<td align="center" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/screenshots/iphone-dm-dark.png">
  <img src=".github/assets/screenshots/iphone-dm-light.png" width="180" alt="A direct message on iPhone">
</picture>

<sub>Direct messages</sub>

</td>
</tr>
</table>

<p align="center"><sub>Screenshots use made-up demo data (see <a href=".github/CONTRIBUTING.md#demo-mode">demo mode</a>).</sub></p>

- **Voice and calls** — server voice channels and DM or group calls, end-to-end encrypted with DAVE, with push-to-talk and device choice; cameras, Go Live and screen sharing; Stage channels to listen in, raise a hand and speak
- **Nearly all of Discord's settings** — privacy, content filters, devices, connections, appearance, chat and notifications, saved to your account so the official apps see them too
- **One search for everything** — servers, channels, people and messages, with date and regex filters, opening a result right at the message
- **Intelligence, read-only and on device by default** — translate messages, summarize channels and catch up on servers, ask a channel or explain what a message refers to, with links back to the messages; Live Text in images and a channel index that finds screenshots by the text in them; an OpenAI-compatible API is optional
- **Notifications that follow your Discord rules** — per server and channel, quiet hours, keywords, Reply and Mark as Read, without a push server; on iPhone also while Aicord is closed, sent by Aicord on your Mac through your own iCloud
- **Messages done properly** — formatting from the edit menu or ⌘B and friends, a Formatted Message editor with a live preview, slash commands and bot buttons, menus and forms, voice messages, polls you can vote in and create, pins, a thread browser, Discord's system lines, forwards, message requests and a spam folder, friend requests and Add Friend, a long-press menu with quick reactions
- **Tools for moderators** — create a server from scratch or a template, timeout, kick and ban with a reason, channels, categories and roles with every permission and per-channel overrides, AutoMod, emoji and stickers, bans and the audit log, shown only with the right permissions
- **Invites that open in the app** — create invite links, preview a server before joining, and a Safari extension that sends discord.gg links straight to Aicord
- **Things the official app doesn't do** — channels in tabs like a browser's, a gallery of a channel's media, links and files, channel export to Markdown or PDF, private notes and tags about people, offline reading, message reminders and saved messages, ghost ping (deleted or edited), keyword and person alerts, deleted messages and edit history kept in memory, hidden channels and who can view them, a local word filter, pinned servers and channels
- **Part of the system** — Spotlight for DMs, channels and saved messages, an unread and mentions widget, a Live Activity for voice calls, Shortcuts and Siri, and Handoff between iPhone and Mac
- **Native on iPhone and Mac** — system lists and Liquid Glass throughout, Swift 6 with strict concurrency, iOS 26 and macOS 26, and almost only Apple's own frameworks
- **Swapped for system APIs or removed** — SwiftUIX, Nuke, Sparkle, Lottie, SettingsKit, SwiftUIIntrospect, HCaptcha, KeychainAccess, CodeScanner, MijickCamera, MeshGradient, ColorCube, SwiftEmoji, FLEX, Loupe, Conditionals, SwiftPrettyPrint, UInt128, Yams, swift-crypto, multipart-kit and the whole SwiftNIO stack. What's left: swift-log, swift-protobuf, zstd, swift-syntax (build-time macros only), and for voice DaveKit (end-to-end encryption, which brings OpenSSL) and swift-opus.

Everything else that's new or fixed is in **[the changelog](CHANGELOG.md)**, and what's next in the [roadmap](ROADMAP.md).

## Building

Requires **Xcode 26** on macOS 26.

```bash
git clone https://github.com/keks-maker/Aicord.git
open Aicord/Aicord.xcworkspace
```

Pick the **Aicord** scheme, choose a Mac or an iOS 26 device or simulator, and run. The macOS app is built for Apple silicon only.

## Contributing

AI-assisted contributions are welcome. See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for how to help out, and [ARCHITECTURE.md](ARCHITECTURE.md) for a map of the code.

## About notifications

Discord's real push notifications go through Apple's push service with Discord's own certificate, so Apple delivers them only to the official Discord app. Aicord can't receive them, and it won't run a server that keeps your account token to forward them. So Aicord notifies you only while it's running: on a Mac that's whenever the app is open, but iOS suspends apps in the background within minutes, after which nothing arrives until you open Aicord again. The exception is Notifications Through the Mac: with Aicord running on your Mac, it sends iPhone and iPad their notifications through your own iCloud account, so they arrive while Aicord there is closed; it needs the Mac on and awake, and a build signed with iCloud and push, such as the original's AltStore PAL version (not the sideloaded IPA from here). Otherwise keep the official app installed (with its notifications on) if you need to be reached on iPhone.

## A word of caution

Like every third-party client, using Aicord breaks Discord's Terms of Service. It identifies itself as close to the official client as it can, but the risk of an account ban never goes away. Use it at your own risk.

## Credits

- [Aicord](https://github.com/lakafior/Aicord) by lakafior, which this fork is built on
- [Paicord](https://github.com/llsc12/Paicord) by llsc12, the project Aicord is built on
- [DiscordBM](https://github.com/DiscordBM/DiscordBM) and [Textual](https://github.com/gonzalezreal/textual), modified versions of which live in `AicordKit` and `Textual`
- [Discord Userdoccers](https://docs.discord.food) for the unofficial API documentation

Licensed under [GPL-3.0](LICENSE).
