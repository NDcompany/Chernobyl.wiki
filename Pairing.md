# Pairing

Pairing connects your phone to your PC with a code. You do it once per phone and computer. There are no accounts.

First [install CHERNOBYL on your PC](Install-the-companion) and [install the phone app](Install-the-app). For the first connection, phone and PC must be on the same Wi-Fi, unless you have set up a way in from [outside your home](Remote-access).

## 1. Show the code on the PC

Open CHERNOBYL and press **Connect a phone**. After the first setup this page opens by itself.

![The Connect a phone page on the PC with four numbered markers](images/pc-connect.webp)

*The code is covered in this picture.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | The code | Scan this with the app. It works once and for 5 minutes |
| 2 | **New code** | Makes a new one when the old one has expired |
| 3 | **Done** | Closes the page |
| 4 | **My phone doesn't connect** | Firewall and network help |

Do not share a picture of the code. Whoever scans a fresh code can control the agents on your PC.

## 2. Scan it with the phone

1. Open CHERNOBYL on the phone and tap **Connect your computer**. If you already have a computer, open **Profile**, **Your computers**, **Add another computer**.
2. Tap **Scan the code** and allow the camera.
3. Point the phone at the code.

The app says "Code accepted" and then "Connected to" with the name of your PC. The first time can take a minute.

If the app shows the details of the code first, check the name of the computer and tap **Connect to this computer**:

![The page for connecting a computer, with six numbered markers](images/app-add-computer.webp)

*This code was opened as a link. The phone's id and the address are covered.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Scan the code** | Opens the camera |
| 2 | Warning | The code came from another app or a link. Go on only if you started this yourself |
| 3 | **Computer** | The PC the code belongs to |
| 4 | **Code works until** | After this time you need a new code |
| 5 | **Connect to this computer** | Connects |
| 6 | **No camera? Paste the code** | Opens a box for the code as text |

## If you cannot scan

The Windows app shows the code as a picture only. To get it as text:

1. Open PowerShell on the PC and run this with your PC's address on your Wi-Fi:

   ```powershell
   & "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --pair --endpoint ws://<your PC's LAN address>:8787
   ```

2. Send everything after `payload:` (the part in curly brackets) to your phone in a private way.
3. On the phone, tap **No camera? Paste the code**, paste it and tap **Connect to this computer**.

## Check the connection

The dot next to the computer's name on Home is green when it is connected. **Profile**, **Your computers** shows the state of each one:

![Your computers with six numbered markers](images/app-your-computers.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Name and system | The computer |
| 2 | State | **Connected**, **Connecting** or **Not allowed** |
| 3 | **Show** | Puts this computer on the screen |
| 4 | **Disconnect** | This phone forgets the computer |
| 5 | **On screen now** | The one you are looking at |
| 6 | **Add another computer** | Scan another code |

**Profile**, **Connection details** lists every address the phone tries, from the top, and the phone's id. It helps when you ask for help.

## Remove a phone

If a phone is lost, or you stop using it:

1. Open CHERNOBYL on the PC.
2. Under **Your phones**, press **Remove** next to it.

Its connection closes at once and it needs a new code to come back. Restoring an older backup later does not bring a removed phone back.

If you set up with the script, list the phones and remove one by its id:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --devices
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --revoke <device-id>
```

## Disconnect on the phone

**Profile**, **Your computers**, **Disconnect** makes the phone forget that computer. Work that is already running on the PC goes on. The PC still has the phone on its list, so press **Remove** there too if the phone should never connect again.

When you disconnect the last computer, the app shows demo data. A **Demo** label is at the top.

## How it works

- The code carries the PC's addresses, a 256-bit key made for this one phone, and the PC's access key.
- Phone and PC prove to each other that they hold the key, without sending it. The first connection then replaces it, so the same code is refused if someone tries it again.
- From then on every message is encrypted from end to end. The phone keeps its key in Android's secure storage, and Windows protects the PC's copy.
- A phone keeps a separate access key for each computer and sends it only to the addresses from the same code.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "This code has expired. Open a new one on the computer." | A code works for 5 minutes | Press **New code** on the PC |
| "This is not a CHERNOBYL code" | You scanned another QR code | Scan the one on the **Connect a phone** page |
| "This code needs a newer CHERNOBYL app" | The PC is newer than the phone app | [Update the app](Updates-with-Obtainium) |
| "X is connected already. This gives it a new key" | You scanned a code of a computer you already have | Go on if you want that. Nothing is lost |
| The phone keeps trying and never connects | Firewall, or another network | On the PC, open **My phone doesn't connect** and press **Allow in Windows Firewall**. Windows asks for permission once |
| It still does not connect | Windows treats your Wi-Fi as Public | Press **Open network settings** and set your home network to Private |
| It works at home but not outside | The phone does not know the outside address | Turn on [use away from home](Remote-access), then scan a new code |
| "The connection from anywhere is still starting. Wait a minute and press New code." | The PC is still connecting to the Tor network | Wait and press **New code** |
| "Not allowed" | The phone was removed, or its key is no longer valid | Scan a new code |

## Next steps

- [The app at a glance](The-app-at-a-glance)
- [Several phones and computers](Several-phones-and-computers)
