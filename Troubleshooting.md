# Troubleshooting

## The phone says "Can't reach your computer" or "Reconnecting"

The app keeps trying by itself. Commands you sent wait and are sent again once it reconnects.

![The phone's Home screen saying Can't reach your computer, with what to check](images/phone-cant-reach.png)

*After about 15 seconds without an answer, the app says what to check.*

- Is the PC on, awake and online? In CHERNOBYL's **Settings** on the PC you can keep it from going to sleep.
- Is CHERNOBYL open on the PC? Look for its icon next to the clock, or open it from the Start menu.
- Is the phone on the same Wi-Fi? Away from home, the **Away from home** line in the PC window must say "Working".
- Have you signed in to Windows since the last restart? CHERNOBYL starts after you sign in.

## The phone says "Not allowed. Scan a new code"

The app stopped trying because the PC refused it.

| Cause | Fix |
| --- | --- |
| The code had expired (5 minutes) or was already used | Press **New code** on the PC and scan again. |
| The phone was removed on the PC (4003) | Connect it again with a new code, if it should have access. |
| CHERNOBYL was removed from the PC with its data, or moved to a new PC | Connect again with a new code. |
| The access key was replaced, or is missing on the phone (4001) | Connect again with a new code. The code brings the key. |
| Phone app and PC speak different versions (4002) | Update both to the latest release. |

## The Windows app says something is wrong

- **"CHERNOBYL can't start"**: the text under it says why. If another program uses the same port or another copy is still running, restart the PC.
- **"No agent found"**: install Claude Code, Codex or Antigravity on this PC, sign in once, and open CHERNOBYL again.
- **"That is a whole drive"** or **"That is your whole user folder"**: pick a project folder inside it.
- **"The ngrok program is not on this PC"**: install ngrok and sign in to it, or leave the address empty.
- **Away from home: "Not working right now"**: check that ngrok is signed in and that the address is yours.

## "Connection refused" from the phone

- With the Windows app, open **Connect a phone**, **My phone doesn't connect**, and press **Allow in Windows Firewall**.
- The command-line companion listens on loopback only unless told otherwise. For a phone on your network it must listen on your LAN: the setup script does this (`bind` `0.0.0.0`). By hand: `--bind 0.0.0.0 --endpoint ws://<lan-ip>:8787`.
- A non-loopback bind **requires** a token; the companion refuses to start without one, and the token must be at least 32 characters.
- Windows Firewall may block port 8787. The setup script adds a rule when run as administrator. Otherwise, in an administrator PowerShell:

  ```powershell
  New-NetFirewallRule -DisplayName 'CHERNOBYL companion' -Direction Inbound -Protocol TCP -LocalPort 8787 -Action Allow -Profile Private -Program "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe"
  ```

  The rule covers Private networks. If Windows treats your Wi-Fi as Public, the phone cannot connect.

## The phone connects but commands are refused

Beyond loopback a token alone is not enough: the phone must complete the encrypted handshake from pairing. Pair the phone with a QR code from `--pair`.

## Windows says "Windows protected your PC"

The file is not code-signed, so SmartScreen warns on first run. [Check the checksum](Checking-downloads), then click **More info** and **Run anyway**, or unblock the file in its Properties.

## The setup script fails

- **"No companion exe at ..."**: pass `-Exe` with the path to the downloaded companion.
- **"Workspace folder does not exist"**: every `-Workspaces` folder must exist.
- **"The companion did not come up"**: run the installed exe in a terminal to see why: `& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe"`.
- **"No LAN IPv4 address with a default gateway found"**: the PC needs a network connection with a gateway for the QR address.
- **A warning that `claude` (or `agy`) is not on PATH**: install that agent and sign in once before you start sessions.
- **"Tunnel check failed"**: run ngrok once in a terminal to see why. Run `ngrok config add-authtoken` first if you have not.

## The companion refuses to start a workspace

Drive roots, your user-profile folder and any folder that contains the CHERNOBYL data folder are refused. For Claude Code a bad folder leaves the entry without driven sessions; for Codex a bad folder stops the companion from starting. Pick a project folder instead.

## No Claude Code, Codex or Antigravity sessions on the phone

- Sign in to the agent on the PC once (`claude`, `codex login`, or `agy`).
- Check that the folder is in the agent's `workspaces` in `companion.json`.
- Codex: leave `binary` out. The companion finds `codex.exe` on PATH or in the Codex app's install; the npm `codex.cmd` shim is refused.
- Antigravity runs commands through PowerShell found on PATH. A companion started with a PATH that lacks `WindowsPowerShell\v1.0` makes every approved command fail.
- A Claude Code session written in the last 2 minutes on the PC is not resumed from the phone; you can fork it instead.

## An OpenCode task in a terminal does not stream to the phone

A plain `opencode run "..."` starts its own private server, so the phone sees it only at the companion's next check (within 15 seconds) and does not stream it. Run it through the server the companion watches:

```bash
opencode run --attach http://127.0.0.1:4096 "..."
```

## No alerts in the background

See [Notifications and background](Notifications-and-background). Alerts stop while the connection is down, after you swipe the app away from recent apps, and after a phone restart until you open the app.

## A console window flashes at login

Older autostart entries did this. Run `--install-autostart` again: it now starts the companion with `--background`, without a window.

## Move to a new PC

A backup restored on another PC cannot use the old pairing keys, because Windows protects them for that PC and user. Install CHERNOBYL on the new PC and connect the phone again.

## Still stuck

Look at the companion's health on the PC (`http://127.0.0.1:9487/health` and `/adapters`, loopback only), or open an issue on [GitHub](https://github.com/NDcompany/Chernobyl/issues). Never paste your token, pairing payload or control key into an issue.
