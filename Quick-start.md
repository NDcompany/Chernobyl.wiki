# Quick start

From nothing to your first approved task in about ten minutes. Each step links to a page with more detail.

You need a Windows 10 or 11 PC, an Android phone with Android 7.0 or later, and both on the same Wi-Fi. At least one [supported agent](Agents) must be installed and signed in on the PC.

## 1. Set up the PC

1. Download `CHERNOBYL-Setup.exe` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest) and open it. Windows may warn you, because the file is not code-signed. [Check the file](Checking-downloads), then choose **More info** and **Run anyway**.
2. Press **Add a folder** and choose a project folder. Your phone can start work only in the folders you add.
3. Leave the agents you want to use ticked and press **Continue**.

![The setup window on the PC with five numbered markers](images/pc-setup.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Folder list | The folders your phone can work in (covered in this picture) |
| 2 | **Add a folder** | Adds a project folder |
| 3 | **Your AI agents** | The agents found on this PC. Version 0.5.0 lists more of them than this picture |
| 4 | **Options** | Keep the PC awake, start with Windows, ask the phone for Claude Code sessions on the PC |
| 5 | **I have my own ngrok address** | For use away from home. You can skip it |

The PC then shows a code. Leave it on the screen.

## 2. Set up the phone

1. On the phone, open the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest) and download `chernobyl-0.5.0-android.apk`.
2. Open the file. Allow the install when Android asks, then tap **Install**.
3. Open CHERNOBYL and tap **Skip** or step through the three slides.
4. On the welcome screen, type your name if you like and tap **Connect your computer**.

![The welcome screen with three numbered markers](images/app-welcome.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **What should we call you?** | Your name. You can leave it empty |
| 2 | **Connect your computer** | Opens the page where you scan the code |
| 3 | **Try the demo** | Opens the app with made-up data. No PC needed |

## 3. Connect them

1. Tap **Scan the code** and allow the camera.
2. Point the phone at the code on the PC. The first connection can take a minute.
3. Allow notifications when Android asks. You need them to hear about requests.

If it does not connect, see [Pairing](Pairing#troubleshooting).

## 4. Start a small task

1. On Home, tap **New task**.
2. Choose an agent.
3. Under **What should it do?**, type something small, for example `Create a folder named drafts`.
4. Check the folder and tap **Start**.

![The new task page with six numbered markers](images/app-new-task.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Agent | Who does the work |
| 2 | Microphone | Say the task instead of typing it |
| 3 | Message | What the agent should do |
| 4 | Name | Optional. A name for the session |
| 5 | Folder | Where the agent works |
| 6 | **Start** | Starts the task on your PC |

An agent can need up to half a minute to start the first time.

## 5. Answer its first request

When the agent wants to run a command, it stops and asks. You see the exact command.

![A request in the conversation with six numbered markers](images/app-request-in-conversation.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Needs you** | The session waits for you |
| 2 | Card header | What kind of action it is |
| 3 | Command | Exactly what will run |
| 4 | **Allow** | Runs it this one time |
| 5 | **Deny** | Stops it. The agent is told |
| 6 | **Stop asking in this session** | Allows everything from now on in this session. Read [Approvals](Approvals#allow-everything-in-one-session) first |

Read the command, then tap **Allow**. The agent goes on and tells you when it is done.

> **Hermes is different.** Hermes runs most commands without asking you. If you use it, read [Hermes](Agents#hermes) before your first task.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| The PC says "No agent found" | Install one of the [agents](Agents), sign in to it once, and open CHERNOBYL again |
| The phone does not connect | [Pairing: troubleshooting](Pairing#troubleshooting) |
| "No agent is accepting tasks" | [Start a task: troubleshooting](Start-a-task#troubleshooting) |
| The agent did something without asking | [Approvals: troubleshooting](Approvals#troubleshooting) |

## Next steps

- [The app at a glance](The-app-at-a-glance)
- [Sessions](Sessions)
- [Use it away from home](Remote-access)
