<p align="center">
  <img src="docs/banner.png" alt="Socialite" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Amariless/Socialite/releases/latest"><img src="https://img.shields.io/badge/Windows-Installer_.exe-17161c?style=for-the-badge&labelColor=6c5ce7" alt="Download for Windows"></a>
  <a href="https://github.com/Amariless/Socialite/releases/latest"><img src="https://img.shields.io/badge/Linux-AppImage_·_.deb_·_.rpm-17161c?style=for-the-badge&labelColor=6c5ce7" alt="Download for Linux"></a>
  <a href="https://github.com/Amariless/Socialite-source"><img src="https://img.shields.io/badge/Source_code-6c5ce7?style=for-the-badge&labelColor=17161c" alt="Source code"></a>
</p>

<p align="center">
  <a href="https://github.com/Amariless/Socialite/releases/latest"><img src="https://img.shields.io/github/v/release/Amariless/Socialite?label=version&color=6c5ce7" alt="Latest version"></a>
  <a href="https://github.com/Amariless/Socialite/releases"><img src="https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/Amariless/apps/stats/Socialite.json" alt="Installer downloads"></a>
  <img src="https://img.shields.io/badge/license-MIT-3d444d" alt="MIT license">
  <img src="https://img.shields.io/badge/platform-Windows_|_Linux-3d444d" alt="Windows and Linux">
</p>

<p align="center">
  <img src="docs/01-main-dark.png" alt="Socialite with a Personal profile: WhatsApp, Telegram, Discord, Instagram, Bluesky, Mastodon and Outlook in the sidebar" width="100%">
</p>

## What it is

Socialite is a desktop app that keeps WhatsApp, Telegram, Discord, Instagram, Outlook, Slack and about 35 other services in one window. Each service stays signed in between restarts, and each one has its own separate session, so accounts never mix.

Group your services into **profiles**, such as Personal and Work. Every profile has its own set of apps, its own sign-ins and its own color.

## Highlights

<table>
<tr>
<td width="50%"><img src="docs/02-welcome-apps.png" alt="Welcome screen where you pick the apps you use"></td>
<td width="50%"><img src="docs/08-work-profile.png" alt="A Work profile with Slack, Microsoft Teams, LinkedIn and Discord"></td>
</tr>
<tr>
<td><b>Start in a minute.</b> The welcome screen asks for a language, a look and the apps you use. Every step can be skipped.</td>
<td><b>Profiles that stay apart.</b> Personal and Work never share cookies, sign-ins or notifications.</td>
</tr>
<tr>
<td><img src="docs/03-add-network.png" alt="The Add a network window with messaging, social and mail services"></td>
<td><img src="docs/05-search.png" alt="Search with Ctrl+K finding networks, actions and settings"></td>
</tr>
<tr>
<td><b>About 35 services, plus any site.</b> Messaging, social networks, mail, video and work tools. Anything missing can be added as a custom site.</td>
<td><b>Find anything with <kbd>Ctrl</kbd>+<kbd>K</kbd>.</b> Networks in any profile, open tabs, bookmarks, history, settings and actions.</td>
</tr>
<tr>
<td><img src="docs/04-new-tab.png" alt="New tab page with a clock, your networks and shortcuts"></td>
<td><img src="docs/06-notifications.png" alt="Notification settings with a switch per network"></td>
</tr>
<tr>
<td><b>A browser inside.</b> Tabs, bookmarks, history, downloads and private windows, separate for each profile.</td>
<td><b>Notifications on your terms.</b> Turn them on or off for the whole app, a profile or a single network, with a Do not disturb schedule and focus mode.</td>
</tr>
</table>

<p align="center">
  <img src="docs/07-light-theme.png" alt="Socialite in the light theme with Telegram open" width="80%"><br>
  <sub>Light, dark or <i>System colors</i>, which follows your desktop palette.</sub>
</p>

<details>
<summary><b>Everything else</b></summary>

- Extensions from the Chrome Web Store, with a choice of which apps use each one.
- Built-in tracker blocking, no extension needed.
- Unread counter on the app icon and in the system tray.
- Unused networks and tabs go to sleep to save memory, and come back where you left them.
- Custom CSS per network, keyboard shortcuts you can change, and a window that can stay on top.
- A daily backup of your setup (the last seven are kept), and export or import to move it to another computer.

</details>

<details>
<summary><b>What's new in 1.6</b></summary>
<br>

**1.6.3**

- Opening and closing tabs is much lighter, and History, the quick search and Settings open sooner.
- Closed tabs are freed from memory right away.
- Sites from your own network are no longer looked up in Google's icon service.

**1.6.2**

- Sessions and settings survive a missing or damaged settings file: the latest good backup is restored.
- "Sign in with…" windows open as real windows, so the sign-in gets back to the app.
- An app that could not load without a connection tries again on its own.

**1.6.1**

- Newer browser engine with the latest security fixes.
- Private windows also fit on small screens.
- The `.deb` also opens on minimal Ubuntu 24.04 installs.

**1.6.0**

- A welcome screen on first start.
- Private windows: same profile and apps, nothing saved, all erased on close.
- History opens as a tab, with a filter per site and undo.
- A new tab page with your apps and your own shortcuts.
- Extensions from the Chrome Web Store.
- The *System colors* theme.
- Browser tabs ask before a site uses your camera or microphone.
- An `.rpm` package for Fedora and openSUSE.
- The AppImage no longer needs `libfuse2`.

Full list in the [release notes](https://github.com/Amariless/Socialite/releases/latest).

</details>

## Download

Open the [latest release](https://github.com/Amariless/Socialite/releases/latest) and pick the file for your system:

<div align="center">

| Your system | File to download | How to install |
|:---|:---|:---|
| **Windows 10 or 11** | `Socialite-Setup-1.6.3.exe` | Run it. If SmartScreen appears, choose *More info*, then *Run anyway*. |
| **Ubuntu, Debian, Linux Mint** | `Socialite-1.6.3-linux-amd64.deb` | Double-click it, or run `sudo apt install ./Socialite-1.6.3-linux-amd64.deb` |
| **Fedora, openSUSE** | `Socialite-1.6.3-linux-x86_64.rpm` | Double-click it, or run `sudo dnf install ./Socialite-1.6.3-linux-x86_64.rpm` (Fedora) or `sudo zypper install --allow-unsigned-rpm ./Socialite-1.6.3-linux-x86_64.rpm` (openSUSE) |
| **Arch, Manjaro** | `Socialite-1.6.3-linux-x64.pacman` | `sudo pacman -U ./Socialite-1.6.3-linux-x64.pacman` |
| **Any other Linux** | `Socialite-1.6.3-linux-x86_64.AppImage` | Make it executable (`chmod +x`) and open it. Nothing to install. |

</div>

`SHA256SUMS.txt` in the same release lets you check the files.

**Tested on Linux:** version 1.6.3 was installed and opened on Ubuntu 22.04 and 24.04 and Debian 13 (`.deb`), and Fedora 44 and openSUSE Tumbleweed (`.rpm`). The AppImage was opened on Ubuntu 22.04, Debian 13, Fedora 44 and openSUSE Tumbleweed.

**Updates:** Socialite checks for a new version shortly after it opens and every 6 hours, and offers to install it. Installed packages ask for your password. You can also update from *Settings → About*, or run `socialite --update` in a terminal on Linux.

There is no macOS version.

## Privacy

Socialite has no account and no analytics. Your sign-ins and settings stay on your computer, in `~/.config/socialite` on Linux or `%APPDATA%\socialite` on Windows. Apart from the services you open, it only goes online to check for updates, to fetch site icons (from Google's favicon service), to install and update the extensions you add from the Chrome Web Store, and to show suggestions from your chosen search engine while you type an address.

## Languages

<div align="center">
<table>
<tr>
<td align="center"><img src="docs/languages/en.png" width="40" alt="American English"><br><sub>English</sub></td>
<td align="center"><img src="docs/languages/es.png" width="40" alt="Spanish"><br><sub>Español</sub></td>
<td align="center"><img src="docs/languages/pt.png" width="40" alt="Brazilian Portuguese"><br><sub>Português</sub></td>
<td align="center"><img src="docs/languages/fr.png" width="40" alt="French"><br><sub>Français</sub></td>
<td align="center"><img src="docs/languages/de.png" width="40" alt="German"><br><sub>Deutsch</sub></td>
<td align="center"><img src="docs/languages/it.png" width="40" alt="Italian"><br><sub>Italiano</sub></td>
</tr>
</table>
</div>

## Feedback

Found a bug, have an idea or want to say something? Each button opens a short form.

<p align="center">
  <a href="https://github.com/Amariless/Socialite/issues/new?template=bug.yml"><img src="https://img.shields.io/badge/Report_a_bug-6c5ce7?style=for-the-badge" alt="Report a bug"></a>
  <a href="https://github.com/Amariless/Socialite/issues/new?template=idea.yml"><img src="https://img.shields.io/badge/Suggest_an_idea-6c5ce7?style=for-the-badge" alt="Suggest an idea"></a>
  <a href="https://github.com/Amariless/Socialite/issues/new?template=comment.yml"><img src="https://img.shields.io/badge/Leave_a_comment-6c5ce7?style=for-the-badge" alt="Leave a comment"></a>
</p>

## Open source

The code is in **[Amariless/Socialite-source](https://github.com/Amariless/Socialite-source)**, under the MIT license: you can use it, change it and share it, as long as you keep the credit. The libraries it uses and their licenses are listed in [THIRD_PARTY_NOTICES.md](https://github.com/Amariless/Socialite-source/blob/main/THIRD_PARTY_NOTICES.md).

Socialite is not affiliated with WhatsApp, Telegram, Discord or any other service it shows. Their names and logos belong to their owners.

## More apps

<div align="center">
<table>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Sonora"><img src="docs/apps/sonora.png" width="56" alt=""><br><b>Sonora</b></a><br><sub>Music player</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Atelier"><img src="docs/apps/atelier.png" width="56" alt=""><br><b>Atelier</b></a><br><sub>Creative toolbox</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/atelier-mobile-releases"><img src="docs/apps/atelier-mobile.png" width="56" alt=""><br><b>Atelier Mobile</b></a><br><sub>Toolbox for Android</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Waypoint-Explorer"><img src="docs/apps/waypoint.png" width="56" alt=""><br><b>Waypoint Explorer</b></a><br><sub>File manager</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Onyx"><img src="docs/apps/onyx.png" width="56" alt=""><br><b>Onyx</b></a><br><sub>Notes in Markdown</sub></td>
</tr>
<tr>
<td align="center" width="20%"><a href="https://github.com/Amariless/Emojify"><img src="docs/apps/emojify.png" width="56" alt=""><br><b>Emojify</b></a><br><sub>Emoji picker</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Linux-Store"><img src="docs/apps/linux-store.png" width="56" alt=""><br><b>Linux Store</b></a><br><sub>App store for Linux</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Inkling"><img src="docs/apps/inkling.png" width="56" alt=""><br><b>Inkling</b></a><br><sub>Tabbed notepad</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Kalky"><img src="docs/apps/kalky.png" width="56" alt=""><br><b>Kalky</b></a><br><sub>Calculator</sub></td>
<td align="center" width="20%"><a href="https://github.com/Amariless/Dial-Settings"><img src="docs/apps/dial-settings.png" width="56" alt=""><br><b>Dial Settings</b></a><br><sub>Settings for KDE Plasma</sub></td>
</tr>
</table>
</div>
