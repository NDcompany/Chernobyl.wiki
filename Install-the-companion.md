# Install CHERNOBYL on your PC

The PC side is one Windows app. It runs next to your agents, asks your phone for approvals and is the only thing your phone talks to. There are no commands to type.

You need:

- Windows 10 or 11, 64-bit.
- At least one agent installed and signed in on that PC: Claude Code, Codex or Google Antigravity. CHERNOBYL uses each agent's own sign-in and never copies it.
- The project folders you want to work in from your phone.

If you use OpenCode, or want to set every option yourself, [use the setup script](Set-up-with-the-script) instead.

## 1. Download

Download `CHERNOBYL-Setup.exe` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest).

The file is not signed with a paid certificate yet, so Windows may say "Windows protected your PC". [Check the file](Checking-downloads) first, then click **More info** and **Run anyway**.

## 2. Choose your folders

Open the file. Under **Folders your phone can work in**, press **Add a folder** for each project folder. New work can only start inside these folders.

CHERNOBYL finds the agents on your PC by itself. Leave the ones you want ticked.

![The Set up CHERNOBYL window with a folder list, ticked boxes for Claude Code, Codex and Antigravity, and three options](images/windows-app-setup.png)

*The setup window. The folder in this picture is covered.*

The options:

| Option | What it does |
| --- | --- |
| Keep this PC awake while CHERNOBYL is on | The PC does not go to sleep by itself, so your phone can reach it. The screen can still turn off. Closing the lid or choosing Sleep still puts it to sleep. |
| Start CHERNOBYL when I sign in to Windows | It is ready after a restart, once you have signed in. |
| When Claude Code on this PC asks for permission, ask my phone too | Sessions you start in a terminal or VS Code ask your phone as well. See [Approvals](Approvals#approvals-for-claude-code-sessions-started-on-the-pc). |
| Use it away from home | Your phone finds this PC over the Tor network and talks to it directly when it can. Off until you turn it on. See [Remote access](Remote-access#away-from-home-the-switch-in-the-windows-app). |
| I have my own ngrok address | For use away from home. See [Remote access](Remote-access#away-from-home-ngrok-in-the-windows-app). |

Press **Continue**.

## 3. Connect your phone

The window now shows a code. [Scan it with the phone app](Pairing) and you are done.

## The CHERNOBYL window

![The CHERNOBYL window: Ready, a Connect a phone button, one phone with a Remove button, and the Away from home line](images/windows-app-home.png)

*The window after a phone was added.*

- The box at the top says whether a phone is connected.
- **Your phones** lists every phone you connected. **Remove** shuts one out at once.
- **Away from home** says whether your phone can reach this PC from outside your Wi-Fi.
- **Settings** brings back the folders and options.
- **Turn off** stops CHERNOBYL until you open it again.

You can close the window. CHERNOBYL keeps running, with an icon next to the clock. If its background program stops, the app starts it again after a few seconds.

## Allow-listing a folder means trusting it

Your phone can start an agent in any folder you list. Claude Code runs there in print mode, which skips its own folder-trust dialog, so that folder's project hooks and MCP servers load when the session starts. Codex runs there without its sandbox and asks the phone before every file change and every command it does not know as read-only. Only list folders you trust.

CHERNOBYL refuses whole drives, your user folder and any folder that contains its own files. Ways to bypass permissions are never reachable from the phone.

## If you used the setup script before

Run `CHERNOBYL-Setup.exe`. It takes over the folders and settings from the script, and connected phones stay connected. Other settings in `companion.json`, such as an OpenCode server, stay as they are.

## Update the companion

Download the new `CHERNOBYL-Setup.exe` and open it. Your phones and settings stay.

## Remove it

Open Windows **Settings**, **Apps**, find **CHERNOBYL** and choose **Uninstall**. It asks whether to delete the list of phones, the history and the settings too. Your project folders are not touched.

Next: [Pairing](Pairing).
