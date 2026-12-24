# CHERNOBYL user guide

CHERNOBYL is a free, open-source Android app to watch, steer and approve the AI coding agents running on your Windows PC: Claude Code, Codex, OpenCode and Google Antigravity.

The phone talks to the CHERNOBYL app on your own PC. There is no cloud server, account or relay in between, and everything after pairing is encrypted end to end. When an agent stops to ask whether it may run a command or edit a file, the request appears on your phone with the exact command and its risk, and you approve or reject it there. The PC enforces every decision.

![The CHERNOBYL window on the PC: Ready, a Connect a phone button, one phone and the Away from home line](images/windows-app-home.png)

*CHERNOBYL on the PC.*

## What you need

- An Android phone on Android 7.0 or later, or an Android 4.4 tablet for the separate tablet client.
- A Windows PC with at least one agent installed and signed in: Claude Code, Codex, OpenCode or Antigravity.
- Your phone and PC on the same Wi-Fi. Away from home you also need your own ngrok address or Tailscale for now.

## Get started

1. [Install CHERNOBYL on your PC](Install-the-companion): run `CHERNOBYL-Setup.exe` and choose your folders.
2. [Install the app](Install-the-app) on your phone.
3. [Scan the code](Pairing) that the PC shows. You do this once.

You can [check the downloads](Checking-downloads) against the published checksums first.

Want to look around first? [Use demo mode](Using-demo-mode): no PC needed.

## Using CHERNOBYL

- [Sessions](Sessions): follow agents live, send prompts, stop runs, browse files and git changes, and the optional terminal.
- [Approvals](Approvals): answer permission requests, on the phone and for Claude Code sessions started on the PC.
- [Plans and audit](Plans-and-audit): the agent's plan, your decision history and the settings screens.
- [Notifications and background](Notifications-and-background): alerts and the background connection.
- [Remote access](Remote-access): home Wi-Fi, Tailscale and tunnels.
- [Android 4.4 tablet client](Android-4.4-tablet-client): an old tablet as a screen for your agents.

## Keep it up to date and safe

- [Updates with Obtainium](Updates-with-Obtainium)
- [Checking downloads](Checking-downloads)
- [Privacy and security](Privacy-and-security)

## Help

- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## Downloads

Everything is on the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest):

| File | What it is |
| --- | --- |
| `CHERNOBYL-Setup.exe` | The Windows app, Windows 10 or 11 |
| `chernobyl-0.3.2-android.apk` | The phone app, Android 7.0 or later |
| `chernobyl-kitkat-0.3.2-android4.4.apk` | The tablet client, Android 4.4 |
| `chernobyl-companion-0.3.2-windows-x64.exe` | The command-line companion on its own, for [the script](Set-up-with-the-script) |
| `SHA256SUMS.txt` | Checksums of the other files |

CHERNOBYL is published only on GitHub Releases. It is not on Google Play, F-Droid or IzzyOnDroid.

## Good to know

- CHERNOBYL is an independent project, not made by or affiliated with Anthropic, OpenAI or Google.
- The app is tested on emulators and is in use on one physical Android phone. Other phones have not been tested.
- No independent security assessment has been done yet.
- The Windows app is not code-signed, so Windows SmartScreen warns before the first run.

About the screenshots: every agent, session and approval shown in this guide is demo data or a sample project made for the guide. Nothing comes from a real project. Versions 0.2.0 and 0.3.1 renamed several buttons and made the headers and the message box smaller, so some pictures still show the older look. The text describes 0.3.1.
