# Android 4.4 tablet client

The main app needs Android 7.0 or later. For older tablets on Android 4.4 (KitKat) there is a separate client written in plain Java. It is about 300 KB, needs no Google Play services, and pairs and encrypts exactly like the phone app, so an old tablet can sit beside your desk as a screen for your agents.

It has the phone app's main tools: sessions, live conversations, approvals, alerts, files and git, plus the session chips (model, permission mode, context, rename, End), "/" commands, camera photos, the MCP sheet, PC sessions (Live on PC, fork), git pull and, when the PC turned it on, the Terminal.

The screenshots on this page come from an Android 4.4 emulator paired with a companion serving its demo data, so the agents and sessions are marked **Simulated**.

## Install

1. Download `chernobyl-kitkat-0.2.0-android4.4.apk` from the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest) (app ID `in.ndcompany.chernobyl.kitkat`). [Check it](Checking-downloads) if you like.
2. On the tablet, open **Settings**, **Security** and turn on **Unknown sources**.
3. Copy the APK to the tablet over USB and open it in a file manager, or install it from a PC with `adb install chernobyl-kitkat-0.2.0-android4.4.apk`.
4. Open **CHERNOBYL**. It starts on **Pair**.

## Pair

1. On the PC, with the companion running, create an offer for an address the tablet can reach:

   ```powershell
   & "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --pair --endpoint ws://<your PC's LAN address>:8787
   ```

   or use your tunnel's `wss://` address. Offers expire after 5 minutes and work once.
2. Paste the `payload: {...}` line into the first field (or tap **Scan QR** and point the camera at the QR code).
3. Type the access token into the second field. [The setup script](Set-up-with-the-script) prints it. The Windows app does not show it, so the tablet works with the script setup only. Unlike the phone app, the tablet takes the token on the same screen.
4. Tap **Pair and connect**.

The rail on the left shows **Online** and Home fills in. "Keys stored in" on the Pair screen says whether the Android Keystore protects the stored key (the normal case) or only app-private storage.

![Tablet Pair screen with an instruction line, Status Not paired, keys stored in the Android Keystore, a payload field, an access token field and Pair and connect and Scan QR buttons](images/tablet-pair.png)

*The Pair screen, where the tablet client starts.*

![Tablet Pair screen with a pasted payload, blurred, and a masked access token](images/tablet-pair-filled.png)

*Payload and token filled in. The key in the payload is blurred here.*

![Tablet Pair screen after pairing: Status Connected, the device id, the endpoint, and Pair and connect, Scan QR, Reconnect and Unpair buttons](images/tablet-pair-connected.png)

*Once paired, the Pair screen shows the status, device and addresses, and adds Reconnect and Unpair.*

To change only the token later, type the new one and leave the payload field empty: the pairing is kept.

## Home and sessions

![Tablet Home: Connected, a note that the companion runs its mock adapter, tiles for hosts online, agents, running sessions and pending approvals, and a list of five simulated agents](images/tablet-home.png)

*Home on the tablet.*

![Tablet sessions list with running, idle and completed sessions and a New button, and a prompt to pick a session](images/tablet-sessions.png)

*Sessions, with a **New** button to start one.*

![The tablet's sessions list beside a Claude Code conversation splitting a billing module, with Stop and Send under a message box](images/tablet-conversation.png)

*A live conversation beside the sessions list.*

![New session dialog on the tablet with an agent picker, optional project, task title and first prompt, and Cancel and Start buttons](images/tablet-new-session.png)

*Starting a new session.*

## Approvals

![A tablet conversation with an inline approval card: run shell command npm run check, medium risk, with Allow once, Allow for session and Deny](images/tablet-inline-approval.png)

*An approval inside a live session: the exact command, its risk and the answers the agent offers.*

![Tablet Approvals screen after deciding: nothing waiting, and the decided request listed under Decided](images/tablet-approvals-decided.png)

*The Approvals screen lists what is waiting and what you decided.*

## Files and changes

The **Files** tab shows each workspace with **Files**, **Changes** and, when the PC turned it on, **Terminal**.

![Tablet Files and changes screen with the demo-app workspace selected and its folders and files listed](images/tablet-files.png)

*Browsing a workspace on the tablet.*

![Tablet Changes view: branch main with no upstream, one changed file with a Stage button, a commit message box and Commit staged, Pull, Push and Refresh](images/tablet-changes.png)

*Changes on the tablet.*

![Tablet Terminal view with a warning that commands run on the PC without approval prompts, a command box and a Run button](images/tablet-terminal.png)

*The terminal, shown only when the PC turned it on.*

## Settings and alerts

![Tablet Settings: alerts for approval requests and finished sessions, a Keep the connection awake option, and an audit history with one approved request](images/tablet-settings.png)

*Alerts, the keep-awake option and the tablet's own audit history.*

- **Approval alerts** and **Session finished** turn the two kinds of alert on or off.
- A foreground notification keeps the connection while the app is in the background. When the screen is off, Android 4.4 may sleep the CPU and Wi-Fi, and alerts then arrive when it wakes. Tick **Keep the connection awake** for instant alerts; it costs battery.
- **Audit history** lists every approval decision made on the tablet, stored in app-private storage on the tablet only.

## Good to know

- `wss://` works on Android 4.4: the app turns on TLS 1.2 itself and carries the Let's Encrypt (ISRG) root certificates that Android 4.4 lacks, so ngrok addresses validate. A certificate error in "Status" means the tunnel uses some other certificate authority.
- Android 4.4 has no ChaCha20-Poly1305 built in, so the client carries its own implementation of the same encryption as the phone app.
- Removing or changing the lock screen can wipe Android 4.4's keystore; the app then asks you to pair again.

## Status messages

| Status | Meaning | What to do |
| --- | --- | --- |
| Refused: unauthorized | Wrong or missing token | Type the right token and leave the payload field empty to keep the pairing |
| Refused: unknown device, or offer expired | The pairing offer was not found or ran out | Make a new offer on the PC and pair again |
| Refused: device revoked | The PC revoked this tablet | Pair again with a new offer |

![Tablet Pair screen with the rail showing Refused and the status Refused: device revoked](images/tablet-revoked.png)

*A revoked tablet. The rail and the Pair screen both say so.*
