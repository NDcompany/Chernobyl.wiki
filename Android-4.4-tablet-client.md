# Android 4.4 tablet client

An old tablet can sit beside your desk and show your agents. This is a separate, small app for Android 4.4 (KitKat). It pairs and encrypts like the phone app and needs no Google services. For Android 7.0 or later, use the [phone app](Install-the-app).

The pictures on this page were made in a window the size of a tablet on a newer Android version. On Android 4.4 the bars at the edges look different. Version 0.5.0 has not been confirmed on a real Android 4.4 tablet yet.

## What it can do

| It has | It does not have |
| --- | --- |
| Sessions, live conversations, new sessions | Several computers. It keeps one |
| Approvals, with **Allow everything** | Achievements |
| Files, changes, commit, pull, push, terminal | The app's demo mode |
| Accounts and limits | Dark mode |
| Sub-agents and tasks (Claude Code) | |
| Your name and picture, and a name for the tablet | |
| Voice typing and photos | |
| Alerts for requests and finished sessions | |

## Install

1. Download `chernobyl-kitkat-0.5.0-android4.4.apk` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest). [Check it](Checking-downloads) if you like.
2. On the tablet, open **Settings**, **Security** and turn on **Unknown sources**.
3. Copy the file to the tablet over USB and open it in a file manager.
4. Open **CHERNOBYL**. It starts on the **Pair** page.

## Pair

1. On the PC, open CHERNOBYL and press **Connect a phone**.
2. On the tablet, tap **Scan QR** and point the camera at the code.
3. If the camera cannot read it, [get the code as text](Pairing#if-you-cannot-scan), paste it into the first field and tap **Pair and connect**.

![The tablet's Pair page with four numbered markers](images/tablet-pair.webp)

*Already paired. The tablet's id and address are covered.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Code | Paste the text of the code here |
| 2 | **Access token (optional)** | Leave it empty. The code brings the token. Type one only if the PC has a new token and you keep the pairing |
| 3 | **Pair and connect**, **Scan QR** | Connect with the pasted text, or scan |
| 4 | **Unpair** | The tablet forgets the PC |

The line under the name on the left says **Online** when it is connected.

## Home

![The tablet's Home with five numbered markers](images/tablet-home.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | State | **Online** when the PC answers |
| 2 | Numbers | Agents, running sessions and waiting requests. "Hosts online" counts agents too, not computers |
| 3 | Agents | Each agent and its state |
| 4 | **Accounts and limits** | [Who each agent is signed in as](Accounts-limits-and-achievements), and what is left |
| 5 | **Recent activity** | What happened lately |

## Sessions

The list is on the left, the conversation on the right.

![A session on the tablet with six numbered markers](images/tablet-session.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **New** | Starts a session |
| 2 | A session | Tap it to open it |
| 3 | Buttons | **Allow everything**, **Files**, **Changes**, the model, **Rename**, **End session**. Claude Code also has **Sub-agents and tasks** |
| 4 | A request | Answer it here |
| 5 | **Photo**, **Speak** | Add a photo, or say your message |
| 6 | **Stop**, **Send** | Stop the work, or send your message |

### Start a session

![The New session window with six numbered markers](images/tablet-new-session.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Agent** | Who does the work |
| 2 | **Workspace** | The folder |
| 3 | **Model** | The model, or the PC's own setting |
| 4 | **Task title** | A name, 3 to 80 characters |
| 5 | **First prompt** | What the agent should do |
| 6 | **Start** | Starts it |

### Speak a message

Tap **Speak**. The tablet's own speech screen opens and writes your words into the box. Read them and tap **Send**. The tablet needs a speech service, usually Google's, and the sound may go to its servers. If there is none, the button is not there.

## Approvals

![The tablet's Approvals page with five numbered markers](images/tablet-approvals.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Request | Who wants to do what |
| 2 | Risk | How risky this kind of action is |
| 3 | **Allow**, **Deny**, **More...** | Your answer |
| 4 | "Open" and the session's name | Goes to the conversation |
| 5 | **Decided** | Earlier answers |

**Allow everything** works as on the phone: it asks first, covers one session and stays on until you turn it off. Read [Approvals](Approvals#allow-everything-in-one-session).

## Files and changes

![The tablet's Files and changes page with five numbered markers](images/tablet-changes.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Folder | Choose one of your folders |
| 2 | **Files**, **Changes**, **Terminal** | Three views of the folder. The terminal must be [turned on at the PC](Terminal#turn-it-on) |
| 3 | **Stage** | Puts the file in the next commit |
| 4 | **Commit message** | What you changed |
| 5 | **Commit staged**, **Pull**, **Push** | Save, get and send changes |

See [Files and changes](Files-and-changes) for what each step does.

## Settings and alerts

![The tablet's Settings with six numbered markers](images/tablet-settings.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **What should we call you?** | Your name, shared with your PC and other phones |
| 2 | **Add a picture** | Your picture |
| 3 | **What is this tablet called?** | The name the PC shows |
| 4 | **Alerts** | Requests and finished sessions |
| 5 | **Keep the connection awake while the screen is off** | Alerts come at once, and the battery empties faster |
| 6 | **Audit history** | Your answers on this tablet |

Without number 5, Android 4.4 may let Wi-Fi sleep when the screen is off. Alerts then come when it wakes up.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "Refused: unauthorized" | The token is wrong | Pair again with a new code. The code brings the right token |
| "Refused: unknown device", or the offer expired | The code was used or ran out | Press **New code** on the PC and pair again |
| "Refused: device revoked" | The tablet was removed on the PC | Pair again with a new code |
| "Camera unavailable" | The camera is in use or missing | Paste the code as text |
| It asks to pair again by itself | Removing or changing the lock screen can delete Android 4.4's stored keys | Pair again |
| A certificate error in the status | Your tunnel uses a certificate the app does not know. ngrok addresses work | Use an ngrok address, or a certificate from Let's Encrypt |
| "The terminal is off on this PC" | It is off until you turn it on | [Turn it on](Terminal#turn-it-on) |
| "Wait for this turn to finish" | This agent takes no messages during its work | Wait, or tap **Stop** |
| No **Speak** button | The tablet has no speech service | Type instead |

## Next steps

- [Approvals](Approvals)
- [Several phones and computers](Several-phones-and-computers)
