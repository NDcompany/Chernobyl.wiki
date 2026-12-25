# Install CHERNOBYL on your PC

The PC side is one Windows app. It runs next to your agents and passes their requests to your phone. There are no commands to type.

You need:

- Windows 10 or 11, 64-bit.
- At least one agent installed and signed in on that PC. See [Agents](Agents) for the list and what each one needs. CHERNOBYL uses each agent's own sign-in and never copies it.
- The project folders you want to work in from your phone.

If you use OpenCode, or want the terminal or your own tunnel, [use the setup script](Set-up-with-the-script) as well or instead.

## 1. Download

Download `CHERNOBYL-Setup.exe` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest).

The file is not code-signed, so Windows may say "Windows protected your PC". [Check the file](Checking-downloads) first, then choose **More info** and **Run anyway**.

## 2. Choose folders and agents

1. Open the file.
2. Press **Add a folder** for each project folder.
3. Look at **Your AI agents** and leave the ones you want ticked.
4. Choose the options and press **Continue**.

![The Set up CHERNOBYL window with five numbered markers](images/pc-setup.webp)

*This picture is from an earlier version. Version 0.5.0 also finds Hermes, Goose, Copilot and Crush, and has a switch for use away from home. The folder is covered.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Folder list | The folders your phone can work in. **Remove** takes one off the list |
| 2 | **Add a folder** | Adds a project folder |
| 3 | **Your AI agents** | The agents CHERNOBYL found on this PC |
| 4 | **Options** | See the table below |
| 5 | **I have my own ngrok address** | For use away from home with your own address |

| Option | What it does |
| --- | --- |
| Keep this PC awake while CHERNOBYL is on | The PC does not go to sleep by itself, so your phone can reach it. The screen can still turn off. Closing the lid or choosing Sleep still puts it to sleep |
| Start CHERNOBYL when I sign in to Windows | It is ready after a restart, once you have signed in |
| When Claude Code on this PC asks for permission, ask my phone too | Sessions you start in a terminal or VS Code ask your phone as well. See [Approvals](Approvals#claude-code-sessions-started-on-the-pc) |
| Use it away from home | Your phone reaches this PC from outside your Wi-Fi. Off until you turn it on. See [Remote access](Remote-access) |

## 3. Connect your phone

The window now shows a code. [Scan it with the phone app](Pairing).

## The CHERNOBYL window

![The CHERNOBYL window with six numbered markers](images/pc-home.webp)

*This picture is from an earlier version. The window now also greets you by name when you have set one on your phone.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Status | Whether CHERNOBYL is ready and a phone is connected |
| 2 | **Connect a phone** | Shows a new code |
| 3 | **Your phones** | Every phone you connected, by its name. **Remove** shuts one out at once |
| 4 | **Away from home** | Whether your phone can reach this PC from outside your Wi-Fi |
| 5 | **Settings** | Brings back the folders and options |
| 6 | **Turn off** | Stops CHERNOBYL until you open it again |

You can close the window. CHERNOBYL keeps running, with an icon next to the clock.

## Adding a folder means trusting it

Your phone can start an agent in any folder on the list. An agent loads what it finds there: Claude Code, for example, starts the folder's own hooks and MCP servers without its usual question about trust. Codex runs without its sandbox and asks the phone before every file change and every command it does not know as read-only. Only add folders you trust.

CHERNOBYL refuses whole drives, your user folder and any folder that contains its own files.

## Add an agent later

1. Install the agent and sign in to it once, in a terminal or in its own app.
2. Open CHERNOBYL on the PC and press **Settings**.
3. Tick the new agent and press **Save**.

## Update

Download the new `CHERNOBYL-Setup.exe` and open it. Your phones and settings stay.

If you used the setup script before, the Windows app takes over its folders and settings, and connected phones stay connected. Other settings in `companion.json`, such as an OpenCode server, stay as they are.

## Remove it

Open Windows **Settings**, **Apps**, find **CHERNOBYL** and choose **Uninstall**. It asks whether to delete the list of phones, the history and the settings too. Your project folders are not touched.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "Windows protected your PC" | The file is not code-signed | [Check the file](Checking-downloads), then **More info**, **Run anyway** |
| "No agent found" | CHERNOBYL found none of the agents it knows | Install one, sign in to it once, and open CHERNOBYL again |
| An agent is missing from the list | It is not installed where CHERNOBYL looks | Open a new terminal and type its name, for example `goose --version`. If Windows does not know it, install it again. OpenCode never shows here: [use the script](Set-up-with-the-script) |
| "That is a whole drive" or "That is your whole user folder" | Those are too wide | Choose a project folder inside it |
| "CHERNOBYL can't start" | The text under it gives the reason. Often another program uses the same port, or another copy is running | Restart the PC and open CHERNOBYL again |
| "That phone could not be removed. Try again in a few seconds." | The background program was busy or starting | Wait and press **Remove** again |

More help: [Troubleshooting](Troubleshooting).

## Next steps

- [Pairing](Pairing)
- [Agents](Agents)
