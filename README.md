<div align="center">

<img src=".github/banner.png" alt="Mainframe — A wall of remote desktops" width="100%">

# Mainframe

### A wall of remote desktops

<a href="https://kvrnl.io/changelog/mainframe/"><img alt="Latest version" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fkvrnl.io%2Fbadge%2Fmainframe.json&style=for-the-badge&labelColor=0d0d0f"></a>
<img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0d0d0f?style=for-the-badge&labelColor=0d0d0f">
<img alt="Price" src="https://img.shields.io/badge/price-FREE-F5A623?style=for-the-badge&labelColor=0d0d0f">
<a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Proprietary%20Freeware-0d0d0f?style=for-the-badge&labelColor=0d0d0f"></a>

<br>

See up to 36 live remote-desktop connections at once in a clean grid — a security-camera wall for your PCs, servers, and VPSes. Every viewport is live but view-only; click one to take full control.

### **[⬇&nbsp; Download Mainframe — free at kvrnl.io](https://kvrnl.io/products/mainframe/)**

</div>

<br>

---

## What it does

Mainframe turns a pile of remote machines into a single wall you can watch at a glance. Add your PCs, servers, and VPSes and they appear as live RDP viewports in a grid you can size from 2×2 all the way to 6×6. The wall is view-only so nothing gets touched by accident; expand any tile for full control, go true-fullscreen, or yank a single screen out into its own free-floating desktop window and place it wherever you like.

A This-PC panel shows your own machine's address, name, and username so you always know exactly what to connect to, and a toast pops the moment any connection drops. Connections are saved with passwords encrypted by Windows and reconnect on launch. It runs from the system tray and updates itself silently. Free to use — claim your license key and download it straight from this page.

## Features

- **Live RDP wall, 2×2 up to 6×6, view-only by default**
- **Expand for full control, true-fullscreen, or pop out to a floating window**
- **This-PC panel + drop alerts so you're never guessing**
- **Saved connections (encrypted), tray, silent auto-updates**

## Download &amp; install

Mainframe is **completely free**. Each install needs its own license key, which you get
with a free KVRNL account.

1. Go to **[kvrnl.io/products/mainframe/](https://kvrnl.io/products/mainframe/)**
2. Create a free account — email verification, nothing else
3. Claim your license key — instant, no waiting
4. Download and install

> [!NOTE]
> Mainframe isn't code-signed yet, so Windows SmartScreen may warn you on first run.
> Click **More info → Run anyway**. Code signing is on the roadmap.

## Your license key

- **Free, one per product**, issued from your KVRNL account.
- **A key activates on one machine.** The first device to activate it claims it.
- **Switching computers?** Hit **Release device** on your
  [account page](https://kvrnl.io/account/) and the key is free to use again.
- Keys are checked over HTTPS at launch. See [Privacy](#privacy).

## Requirements

- **Windows 10 or 11** (64-bit)
- A free [KVRNL account](https://kvrnl.io/signup/) for your license key

## Privacy

Mainframe sends KVRNL only what's needed to validate your license: **the key, the
product name, and a hardware ID**. No telemetry, no analytics, no tracking, and
none of your files. Full policy: **[kvrnl.io/privacy](https://kvrnl.io/privacy/)**

## What's new

**v1.1.25** — 2026-12-17
  - Security update for Live Share: a device you approve is now recognised by a private key that never leaves that device, instead of an ID it simply announces. Devices you have already approved carry over by themselves the first time they connect after updating. A device still on an older Mainframe keeps working for two weeks; after that this PC asks you about it again until it is updated.
  - The approval prompt now warns you when a device gives the ID of one you approved before but cannot prove it is that device, and names shown in the prompt are cleaned up so they cannot mislead.
  - Security update for PCs that Mainframe set up for Remote Desktop on Windows Home: Windows now asks for a valid account and password before it shows the sign-in screen to anyone who connects. The wall already signs in this way, so your screens keep connecting as before.
  - The automatic Remote Desktop repair now runs from its own protected copy of Mainframe that only an administrator can change. The first start after this update asks for permission once to set that up, and from now on the repair is only updated when you approve that prompt or click Fix.
  - New share codes are made in a stronger way. Your current code stays as it is; press New on the Screen Share page if you would like a fresh one.

**v1.1.24** — 2026-10-09
  - Settings has been rebuilt from the ground up: a sharper, cleaner look with crisp edges, and every option sorted into clear sections - General, Wall, Connections, Screens, this PC's Remote Desktop and Live Share, and help.
  - New settings you can change yourself: the desktop size and colour depth each screen is drawn at, sound quality and whether new screens start with sound on, clipboard and printer sharing, where Windows shortcut keys go while you control a screen, and the reconnect rules - automatic reconnect on or off, how long to wait, when to stop after repeated drops, and how long a connect may take.
  - When you sign in at a PC that is on the wall, the wall now lets go instead of fighting you for the desktop. That screen shows "In use at the PC" until you click it to reconnect, so nobody gets bounced off and no countdown prompt appears. The old behaviour is a choice under Connections if you prefer it.
  - Pop-up notes about screens dropping and coming back can now be switched off under General, and the update check lives there too.

**v1.1.23** — 2026-09-26
  - Mainframe now shares a few usage details with KVRNL - which features get used, any errors, its version, and basic facts about the PC such as its Windows version and screen size - so we can see what to fix and improve next. It never sends your screens, their names or addresses, or anything shown on them.
  - You can switch usage details off any time in Settings, General, under Share usage details, and anything still waiting to be sent is deleted when you do. Checking your license keeps working either way.
  - When Mainframe checks your license it now says whether it's just starting or has been running for a while, so a wall left up for days counts as one session instead of a fresh start every six hours.

**v1.1.22** — 2026-09-25
  - Rebuilt the activation window for anyone who got Mainframe outside the KVRNL website. It explains that Mainframe is free and walks through getting a key step by step - create an account, get Mainframe from the store at no cost, and where your key shows up - with a button for each step and a Paste button for the key.
  - Every activation problem now says exactly what happened and what to do next - a key already active on another PC, a key for a different app, a typo, a suspended account - with a button that goes straight to the fix.
  - Fixed Mainframe asking to be activated again whenever the key server had a brief hiccup. Only a real answer about your key counts now; a server problem is treated like being offline, so your activation stays put.
  - Your activation is now tied to this PC, and working offline stays allowed for up to 14 days after the last successful check. The first time Mainframe starts after this update, it checks your key online once.
  - If checking your key takes a moment at startup, a small "Checking your license" window shows instead of nothing at all, and opening Mainframe a second time brings its window to the front. Setting up Remote Desktop now also needs Mainframe to be activated, and the automatic repair finds your key even when Windows asks for a different administrator account.

**v1.1.21** — 2026-09-25
  - Fixed the tray panel closing by itself - and sending an automatic error report - when you rested the pointer on one of its buttons. The button's tip took the keyboard focus as it appeared, and the panel read that as you clicking away.
  - Notifications, tips and the full-screen exit bar no longer pull the keyboard away from what you're doing. A notice popping up while you typed - in a remote session or any other app - could swallow your next keystrokes, and in full screen, moving the pointer near the top edge took the typing away from the remote PC.
  - The "someone is controlling your screen" bar no longer grabs the keyboard when it appears, so the first keys of the person you let in aren't lost, and a pinned tray panel no longer takes the focus when Mainframe starts.

Full history → **[kvrnl.io/changelog/mainframe](https://kvrnl.io/changelog/mainframe/)**

## Documentation

Setup guides and how-tos → **[kvrnl.io/docs/mainframe](https://kvrnl.io/docs/mainframe/)**

## Support

> [!IMPORTANT]
> **We don't use GitHub Issues.** Report bugs from inside the app — it's the
> fastest route to us and it attaches the details we need automatically.

- 🐛 **Found a bug?** Use **Report a Problem** inside Mainframe
- 💬 **Chat with us** → **[Discord](https://discord.gg/Ub4SdAuhu)**
- ✉️ **Anything else** → **[kvrnl.io/contact](https://kvrnl.io/contact/)**
- ❓ **FAQ** → [kvrnl.io/faq](https://kvrnl.io/faq/)

## License

**Proprietary freeware — free to use, not open source.**

This repository hosts the documentation and license for
Mainframe. **The application source code is not published.** See
**[LICENSE](./LICENSE)** for the full terms.

---

<div align="center">
<br>

**[kvrnl.io](https://kvrnl.io)** &nbsp;·&nbsp; **[All products](https://kvrnl.io/products/)** &nbsp;·&nbsp; **[Changelog](https://kvrnl.io/changelog/)** &nbsp;·&nbsp; **[Discord](https://discord.gg/Ub4SdAuhu)** &nbsp;·&nbsp; **[Contact](https://kvrnl.io/contact/)**

<sub>© 2026 <b>KVRNL</b> — an AI-powered software studio shipping free desktop tools.</sub>

</div>
