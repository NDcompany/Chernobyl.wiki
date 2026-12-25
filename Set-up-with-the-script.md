# Set up with the script

Most people do not need this page: [the Windows app](Install-the-companion) sets everything up without commands. Use the script if you want OpenCode, the terminal, your own tunnel address or full control over the settings. It needs PowerShell, and it has no switches for Hermes, Goose, Copilot and Crush: [add those by hand](Agents#add-an-agent-by-hand).

Use one or the other. If you run the Windows app later, it takes over what the script set up.

The companion is a small Windows program, `chernobyl-companion.exe`, that runs on the PC where your agents run. It starts or attaches to the agents, enforces every approval, and is the only thing your phone talks to. It is one Rust program with no third-party libraries.

You need:

- Windows on a 64-bit PC.
- At least one [agent](Agents) installed and signed in on that PC. CHERNOBYL uses each agent's own sign-in and never copies it.
- The project folders you want the agents to work in.

## 1. Download

From the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest), download:

- `chernobyl-companion-0.5.0-windows-x64.exe` (the companion)
- `SHA256SUMS.txt`
- **Source code (zip)**, which contains the setup script `scripts\setup-windows.ps1`

[Check the companion against `SHA256SUMS.txt`](Checking-downloads) before you run it. The companion is not code-signed, so Windows SmartScreen may warn the first time. Click **More info**, then **Run anyway**.

You can also build the companion yourself from a checkout of the repository:

```powershell
cargo build --release --manifest-path services/companion-rs/Cargo.toml
```

## 2. Run the setup script

Extract the source zip, open PowerShell in that folder and run the script with your project folders. Point `-Exe` at the companion you downloaded:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup-windows.ps1 -Workspaces 'C:\Projects\my-app' -Exe "$HOME\Downloads\chernobyl-companion-0.5.0-windows-x64.exe"
```

If you built the companion yourself, leave out `-Exe`: the script uses `services\companion-rs\target\release\chernobyl-companion.exe` by default.

Run it from an **administrator** PowerShell if you want the script to add the firewall rule. Without admin rights it skips that step and prints the command to run later.

The script does this, in order:

1. Copies the companion to `%LOCALAPPDATA%\Programs\CHERNOBYL\chernobyl-companion.exe`, so a later rebuild or download never fights the running copy.
2. Writes `%APPDATA%\CHERNOBYL\companion.json`: demo data off, Claude Code on for your folders, listening on your network (port 8787). An existing file is kept as `companion.json.bak`.
3. Creates an access token once and stores it in your user environment variable `HOST_TOKEN`, never in a file.
4. Allows inbound TCP on the port for Private networks (only when run as administrator).
5. Registers start-on-login and starts the companion in the background, without a window.
6. Prints the access token and a pairing QR code for `ws://<this PC's LAN address>:8787`.

Keep the PowerShell window open: you need the QR code for [Pairing](Pairing). Each QR code works once and expires after 5 minutes. For a new one, open **Pair phone with CHERNOBYL** from the Start menu.

The companion and ngrok run under small hidden launchers that start them again about 10 seconds after a crash.

The line that starts with `payload:` above the QR code is the same code as text. Paste it into the app if you cannot scan. Keep both private.

## Setup switches

| Switch | What it does |
| --- | --- |
| `-Workspaces 'C:\path\a','C:\path\b'` | Required. The folders the agents may work in. Each must exist. Claude Code is always set up for them. |
| `-Port <n>` | The companion's port. Default `8787`. |
| `-Exe <path>` | The companion exe to install. Default: the release build inside the checkout. |
| `-Codex` | Adds Codex for the same folders. The companion finds `codex.exe` on PATH or in the Codex app's install at every start, so app updates need no change. |
| `-OpenCode` | Adds OpenCode, attached to an `opencode serve` you run, at `-OpenCodeUrl` (default `http://127.0.0.1:4096`). |
| `-OpenCodeUrl <url>` | Where your OpenCode server listens. Used with `-OpenCode`. |
| `-StartOpenCode` | Also runs `opencode serve --port <port> --hostname 127.0.0.1` hidden in the first workspace folder, now and at every login. Implies `-OpenCode`. Loopback addresses only. |
| `-Antigravity` | Adds Google Antigravity (`agy acp`) for the same folders. Install agy and sign in first by running `agy` once. |
| `-AntigravityModel <id>` | The model new Antigravity sessions start on, such as `gemini-3.8-flash-low` (`agy models` lists them). Implies `-Antigravity`. |
| `-PhoneApprovals` | Lets Claude Code sessions you start in a terminal or VS Code ask your phone too. See [Approvals](Approvals#claude-code-sessions-started-on-the-pc). |
| `-EnableTerminal` | Lets the paired phone run shell commands in your workspaces **without approval prompts**. Off unless you pass it. See [Terminal](Terminal). |
| `-TunnelUrl wss://host` | Adds a second address for when you are away from home, a tunnel you run yourself. Turns on `requireE2e` and checks that the tunnel reaches the companion. See [Remote access](Remote-access). |
| `-NgrokDomain <name>.ngrok-free.dev` | Runs an ngrok tunnel for you, now and at every login, and sets `-TunnelUrl`. Run `ngrok config add-authtoken` once yourself first. |
| `-Ngrok <path>` | Where `ngrok.exe` is. Default `C:\ngrok\ngrok.exe`. |
| `-KeepAwake` | Keeps the PC from sleeping on its idle timer while the companion runs, so the phone can reach it. The screen still turns off, and the lid and the Sleep button still work. Uses more power on battery. |
| `-NewToken` | Replaces the access token, for when someone else saw the old one. Phones paired with the old token must pair again. |
| `-ConfigOnly` | Only writes `companion.json` (and the launchers). Installs, starts and registers nothing. Useful to see what setup would write. |
| `-NoAutostart` | Does not register start-on-login for the companion, ngrok or OpenCode. |

For example, Claude Code and Codex in two folders, with phone approvals for terminal sessions:

```powershell
powershell -ExecutionPolicy Bypass -File scripts\setup-windows.ps1 -Workspaces 'C:\Projects\app','C:\Projects\api' -Codex -PhoneApprovals
```

![PowerShell running the setup script with -ConfigOnly, which reports that it wrote companion.json and installed, started and registered nothing](images/windows-setup-config-only.png)

*A dry run with `-ConfigOnly` writes only the settings file.*

## Trust the folders you list

Your phone can start an agent in any folder you list. Claude Code runs there in print mode, which skips its own folder-trust dialog, so that folder's project hooks and MCP servers load when the session starts. Codex runs there without its sandbox and asks the phone before every file change and every command it does not know as read-only. Only list folders you trust.

The companion refuses drive roots, your user-profile folder and any folder that contains its own data folder. Ways to bypass permissions are never reachable from the phone.

## Notes per agent

- **Claude Code.** Install it and sign in once by running `claude` in a terminal. The script warns if `claude` is not on PATH.
- **Codex.** Install the Codex desktop app or the CLI and sign in once (`codex login status` should say "Logged in"). The companion runs one `codex app-server` from start to list your Codex threads (about 200 MB of memory). Turns use your ChatGPT plan's limits.
- **OpenCode.** CHERNOBYL attaches to an `opencode serve` you run and never starts a second server. If your server has a password, set it as the user environment variable `OPENCODE_SERVER_PASSWORD` (and `OPENCODE_SERVER_USERNAME` if it is not `opencode`), then open a new PowerShell before running setup. No password is ever written to `companion.json`. To see a terminal task live on the phone, run it through the watched server: `opencode run --attach http://127.0.0.1:4096 "..."`.
- **Antigravity.** Install the `agy` CLI and sign in once. The phone answers agy's own permission prompts one at a time; the companion never writes agy's settings, so your agy allow-rules still apply.

## Where things live

| What | Where |
| --- | --- |
| The installed companion | `%LOCALAPPDATA%\Programs\CHERNOBYL\chernobyl-companion.exe` |
| Settings | `%APPDATA%\CHERNOBYL\companion.json` |
| Journal, pairings and audit log | `%APPDATA%\CHERNOBYL` (or the folder in `CHERNOBYL_HOME`) |
| Access token | User environment variable `HOST_TOKEN` |

## Companion commands

Run these with the installed exe, for example `& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --devices`.

| Command | What it does |
| --- | --- |
| `--pair --endpoint ws://<address>:8787` | Prints a new single-use pairing QR code, valid for 5 minutes. Repeat `--endpoint` for more addresses. |
| `--devices` | Lists the paired phones. |
| `--revoke <device-id>` | Revokes a phone. Its live connection closes at once. |
| `--agents` | Lists the agents it finds on this PC. |
| `--tui` | Starts with a terminal screen for sessions and approvals on the PC (`j`/`k` move, `a` approve, `x` reject, `r` refresh, `?` help, `q` quit). |
| `--background` | Runs without a window (what start-on-login uses). |
| `--install-autostart` / `--uninstall-autostart` | Adds or removes start-on-login (your user's Run key, no admin rights needed). |
| `--install-hooks` / `--uninstall-hooks` | Adds or removes the Claude Code approval hook for terminal and VS Code sessions. |
| `--backup <file>` / `--restore <file>` | Backs up or restores the journal on the same PC. |
| `--token <t>`, `--bind <address>`, `--port <n>`, `--require-e2e` | Server options. See [Remote access](Remote-access). |

A restore onto a different PC needs the phone to pair again, because the pairing keys in the journal are protected by Windows for that PC and user.

## Demo data in the companion

The companion's default settings, used when you start it without running the setup script, turn on a demo adapter. Its hosts, agents, sessions and approvals appear on the phone as demo data. The setup script turns that adapter off. To turn it off by hand, set `"enabled": false` on the `mock` entry in `companion.json`.

## Update the companion

Download the new exe, check it, and run the setup script again with the same switches as before and `-Exe` pointing at the new file. Your pairing stays.

## Remove it

1. Run `chernobyl-companion.exe --uninstall-autostart` (and `--uninstall-hooks` if you used `-PhoneApprovals`).
2. End the `wscript.exe` processes that run `companion.vbs` and `ngrok-tunnel.vbs` in Task Manager, then `chernobyl-companion.exe` and `ngrok.exe`.
3. Delete `%APPDATA%\CHERNOBYL` and `%LOCALAPPDATA%\Programs\CHERNOBYL`.
4. Delete the **Pair phone with CHERNOBYL** Start menu entry and, if you used `-NgrokDomain`, the `CHERNOBYL ngrok` value in `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
5. Optionally remove the `HOST_TOKEN` user environment variable and the "CHERNOBYL companion" firewall rule.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "No companion exe at ..." | The script does not know where your download is | Add `-Exe` with the full path to the companion |
| "Workspace folder does not exist" | A folder name is wrong | Check each path after `-Workspaces` |
| "The companion did not come up" | It refused to start | Run the installed program in a terminal to read why: `& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe"` |
| It refuses to start after you edited `companion.json` | A comma or bracket is wrong, or a needed part such as `retention` is gone | Undo the change, or copy `companion.json.bak` back |
| "No LAN IPv4 address with a default gateway found" | The PC has no network | Connect it to your network and run the script again |
| A warning that `claude` or `agy` is not on PATH | The agent is not installed for this user | Install it and sign in once |
| "Tunnel check failed" | The tunnel does not reach the PC | Run ngrok once in a terminal to see why. Run `ngrok config add-authtoken` first if you have not |
| The phone gets no connection | The firewall rule is missing | Run the script from an administrator PowerShell, or see [Troubleshooting](Troubleshooting#the-phone-cannot-reach-the-pc) |
| `--help` prints one line only | The program has no longer help text | Use the table under [Companion commands](#companion-commands) |

## Next steps

- [Pairing](Pairing)
- [Agents](Agents)
