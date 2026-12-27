# CebeciDesk

A remote desktop app for Windows. This repository only contains the ready-to-run program; the source code is not included.

## Download

Download `CebeciDesk.exe` from the **Releases** section on the right. No installation is needed: just run it. It needs Windows 10 or Windows 11 (64-bit).

Official versions are published **only from this repository**, and every update is digitally signed. Do not trust copies downloaded from anywhere else.

The app keeps itself up to date. When you open it, it looks for a new version and, if nobody is connected, installs it and reopens by itself. If an update arrives while the app is already open, an "Update and restart" button appears on the home screen.

## How to connect

1. Open CebeciDesk on the computer you want to reach. Give the **Device ID** and **Access code** on its home screen to the person who will connect.
2. That person types both into "Connect to a remote computer" and presses **Connect**.
3. An approval window appears on the shared computer. Unless you turned on unattended access, nobody sees your screen until you approve.

The access code works once and changes after every connection.

## What you can do

- See the other screen and control it with mouse and keyboard
- Send files and download files from the other computer
- Chat, share the clipboard and hear the other computer's sound
- Switch between several screens, send special keys such as Ctrl+Alt+Del
- Black out the other screen (people at the shared computer cannot see what is done; the person there can always remove the black screen with Ctrl+Alt+Del)
- Find computers on the same network without a code (the "Visible on this network" switch is in the title bar); the list marks computers you connected to before and warns when a name copies another computer
- Address book, favourites and connection history
- Unattended access and a background service: connect on the lock screen and before anyone signs in
- Light and dark theme; follows the Windows theme by default

When someone at the shared computer uses the mouse or keyboard, they have priority. The connecting side's cursor then moves onto theirs and shows "Someone is using it".

While someone is connected, the main window on the shared computer steps aside and a small bar stays in the corner of its screen. It shows who is connected and for how long, and has **Chat**, **Control** and **End**. After ten seconds it shrinks to a small tab at the edge of the screen; clicking the tab opens it, and the **–** button makes it small again. The connecting side does not see the bar, the tab or the chat on the shared screen, and its clicks there go to whatever is behind them (Windows 10 version 2004 or newer; on older versions they stay visible but cannot be pressed from the other side).

The shared side can turn control off at any time with the **Control** switch on that bar; the screen stays visible, but the mouse, keyboard, file transfers and clipboard sharing stop working. Only one connection is accepted at a time. Received files never overwrite an existing file.

## Chat

The person at the shared computer chats from the **Chat** button on the small bar. A new message opens the bar for ten seconds, unless that person made it small; then only the unread count on the tab goes up. The person connecting uses the **Chat** button at the top of their window; it lights up when a new message arrives.

## Security

- Connections are end-to-end encrypted.
- Every connection needs a single-use access code and the approval of the person at the shared computer, unless you set up unattended access with a password.
- Wrong codes and passwords lock further tries for longer and longer, up to an hour. One device guessing does not lock out the computers you connected from before.
- Unattended access passwords are stored only as a hash, and unattended access can be limited to chosen devices.
- Updates are digitally signed; an update whose signature does not check out is never installed.
- What you copy on the connecting computer is shared only once you switch to the CebeciDesk window.
- Only computers that connected before can see that a computer is busy.

## ⚠ Scam warning

The police, a prosecutor, a bank or any other institution will never ask you to install this program. Never give connection permission to someone you do not know. Never give the unattended access password to anyone who asks for it by phone, message or e-mail.

## Legal

This software may only be used with permission. See [LICENSE](LICENSE) for the terms of use and [PRIVACY.md](PRIVACY.md) for how personal data is handled.
