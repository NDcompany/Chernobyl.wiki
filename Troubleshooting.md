# Troubleshooting

Find what you see, read why, and try the fix. Each page of this guide also has its own table for that feature.

**Go to:** [The phone cannot reach the PC](#the-phone-cannot-reach-the-pc) · [Not allowed](#not-allowed) · [Pairing](#pairing) · [Agents and tasks](#agents-and-tasks) · [Requests and alerts](#requests-and-alerts) · [Files, git and terminal](#files-git-and-terminal) · [Voice and photos](#voice-and-photos) · [The Windows app](#the-windows-app) · [The setup script](#the-setup-script)

## The phone cannot reach the PC

The top of Home says "Connecting to" and the PC's name. The app keeps trying by itself. Messages you sent wait and go out when it is connected again.

| Symptom | Cause | Fix |
| --- | --- | --- |
| It never connected | Windows Firewall | On the PC: **Connect a phone**, **My phone doesn't connect**, **Allow in Windows Firewall** |
| It never connected, and the firewall is allowed | Windows treats your Wi-Fi as Public | On the same page: **Open network settings**, and set your home network to Private |
| It worked before | The PC is off or asleep | Wake it. Turn on **Keep this PC awake while CHERNOBYL is on** |
| It worked before the PC restarted | Nobody has signed in to Windows yet | Sign in. CHERNOBYL starts after that |
| It worked before, and the PC is on | CHERNOBYL is turned off | Look for its icon next to the clock, or open it from the Start menu |
| It works at home only | The phone does not know the outside way | [Turn on use away from home](Remote-access#away-from-home-the-switch-in-the-windows-app) and scan a new code |
| Phone and PC are on the same Wi-Fi and still do not see each other | A guest network keeps devices apart | Put both on your normal network |
| The PC got a new address from the router | The code held the old address | Press **Connect a phone** and scan a new code |

To allow the port by hand, run this in an administrator PowerShell:

```powershell
New-NetFirewallRule -DisplayName 'CHERNOBYL companion' -Direction Inbound -Protocol TCP -LocalPort 8787 -Action Allow -Profile Private -Program "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe"
```

If you start the command-line companion yourself, it listens on the PC only, unless you add `--bind 0.0.0.0` and a token of at least 32 characters. See [Remote access](Remote-access#at-home-same-wi-fi).

## Not allowed

The phone says "Not allowed on" and the PC's name. It has stopped trying, because the PC refused it.

| Cause | Fix |
| --- | --- |
| The code had expired or was used before | Press **New code** on the PC and scan it |
| The phone was removed on the PC | Scan a new code, if it should have access |
| CHERNOBYL was removed with its data, or you have a new PC | Scan a new code |
| The access key was replaced | Scan a new code. It brings the new key |
| Phone and PC have versions that do not fit | [Update both](Updates-with-Obtainium) |

## Pairing

| Symptom | Fix |
| --- | --- |
| "This code has expired" | Press **New code**. A code works for 5 minutes |
| "This is not a CHERNOBYL code" | Scan the code on the **Connect a phone** page |
| "This code needs a newer CHERNOBYL app" | Update the phone app |
| The camera does not start | Allow the camera in the phone's settings, or [paste the code](Pairing#if-you-cannot-scan) |

More: [Pairing](Pairing#troubleshooting).

## Agents and tasks

| Symptom | Cause | Fix |
| --- | --- | --- |
| An agent is missing | Not installed, not ticked, or another computer is on the screen | [An agent is missing](Agents#an-agent-is-missing) |
| "No agent is accepting tasks" | No agent is ready, or all are switched off in the app | Check **Profile**, **Agents**, then **Settings** on the PC |
| **Offline** | CHERNOBYL cannot start the agent | Start the agent in a terminal and read what it says |
| Your folder is not in the list | It was not added | **Settings** on the PC, **Add a folder**, **Save** |
| "That is a whole drive" or "That is your whole user folder" | Such folders are refused | Choose a project folder |
| "too many open ... sessions" | The agent has its limit of open sessions | [End one](Sessions#end-a-session) |
| "wait a few seconds before starting another session" | Two starts at once | Try again after five seconds |
| "... is a shell script; set "binary" to the program itself" | CHERNOBYL found a script, not the program | [Name the program by hand](Agents#add-an-agent-by-hand) |
| The first start takes long | The agent unpacks or loads | Wait up to 100 seconds |
| "Not sure it worked" | The connection dropped while sending | Look in **Sessions** before you try again |
| An OpenCode task in a terminal does not stream | It runs on its own private server | `opencode run --attach http://127.0.0.1:4096 "..."` |

Each agent has its own table: [Claude Code](Agents#claude-code), [Codex](Agents#codex), [OpenCode](Agents#opencode), [Antigravity](Agents#antigravity), [Hermes](Agents#hermes), [Goose](Agents#goose), [Copilot](Agents#github-copilot-cli), [Crush](Agents#crush).

## Requests and alerts

| Symptom | Cause | Fix |
| --- | --- | --- |
| The agent acts without asking | **Allow everything** is on, a saved rule allows it, or the agent does not ask about it | See [Approvals](Approvals#troubleshooting). For Hermes, [change one setting](Agents#hermes) |
| "No answer needed any more" | It expired or was answered elsewhere | Nothing to do |
| VS Code or terminal requests do not reach the phone | The option is off | [Turn it on](Approvals#claude-code-sessions-started-on-the-pc) |
| No alerts | They are off, or Android stopped the app | [Notifications](Notifications-and-background#troubleshooting) |
| No alerts after a restart of the phone | The app has not been opened since | Open it once |
| A session has a request but no **Needs you** badge | Seen in 0.5.0 after a restart of the PC side | Answer it on Home or Approvals |

## Files, git and terminal

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Git said" and something about your name and email | Git does not know who you are | [Set both once](Files-and-changes#troubleshooting) |
| The push is refused | The online branch is ahead | **Pull**, then **Push** |
| "No change history here" | Not a git project | Run `git init` on the PC, if you want one |
| Values show as hidden | They are secrets | This is on purpose |
| "The terminal is off on" and the PC's name | Off until you turn it on | [Terminal](Terminal#turn-it-on) |

## Voice and photos

| Symptom | Fix |
| --- | --- |
| "CHERNOBYL may not use the microphone" | Tap **Settings** and allow the microphone |
| "Nothing was heard. Try again" | Speak right after you tap |
| "Speech recognition needs the internet right now" | Connect, or install your language on the phone |
| No camera button | This agent or model takes no pictures |

More: [Voice typing and photos](Voice-typing-and-photos#troubleshooting).

## The Windows app

| Symptom | Cause | Fix |
| --- | --- | --- |
| "Windows protected your PC" | Not code-signed | [Check the file](Checking-downloads), **More info**, **Run anyway** |
| "CHERNOBYL can't start" | The text under it says why. Often the port is in use | Restart the PC |
| "No agent found" | None of the known agents is installed | [Set up an agent](Agents#set-up-an-agent) |
| "The ngrok program is not on this PC" | ngrok is not installed | Install it and sign in, or leave the address empty |
| **Away from home** says "Not working right now" | No way to the Tor network or to ngrok | [Remote access](Remote-access#troubleshooting) |

## The setup script

See [Set up with the script](Set-up-with-the-script#troubleshooting). If a black window flashes when you sign in, run `--install-autostart` again: older versions started with a window.

## Move to a new PC

Install CHERNOBYL on the new PC and connect the phone again. Old keys do not work there, because Windows protects them for the old PC.

## Still stuck

1. Note the versions: the phone app's is at the bottom of **Profile**.
2. Open **Profile**, **Connection details** on the phone.
3. On the PC, open `http://127.0.0.1:9487/health` and `http://127.0.0.1:9487/adapters` in a browser. They show the state of CHERNOBYL and of each agent, on that PC only.
4. Open an issue on [GitHub](https://github.com/NDcompany/Chernobyl/issues) and say what you did and what you saw.

Never put a pairing code, access token or control key in an issue or a picture.
