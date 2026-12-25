# Pairing

Pairing connects your phone to your PC. You do it once per phone. There are no accounts.

First [install CHERNOBYL on your PC](Install-the-companion) and [install the phone app](Install-the-app).

## Connect the phone

Your phone and PC must be on the same Wi-Fi the first time, unless you set up a way in from [outside your home](Remote-access).

1. On the PC, open CHERNOBYL and press **Connect a phone**. After the first setup this page opens by itself.
2. On the phone, open CHERNOBYL and tap **Connect your computer**, then **Scan the code**. Allow the camera when Android asks.
3. Point the phone at the code. The app connects by itself.

![The Connect a phone page on the PC: two steps, the place where the code appears, New code and Done](images/windows-app-connect.png)

*The page on the PC. The code is covered in this picture.*

![Connect your computer on the phone, with a Scan the code button and a No camera? Paste the code link](images/phone-connect-host.png)

*The page on the phone.*

If the app is already set up with another computer, it shows the details first and connects only when you tap **Connect to this computer**. The first computer stays connected. See [Several computers](Sessions#several-computers). Before version 0.4.0 a phone could keep only one.

A code works once and for 5 minutes. If it has expired, press **New code** on the PC. Don't share a picture of it: whoever scans a fresh code can control the agents on your PC.

![Android asking whether CHERNOBYL may take pictures and record video, with While using the app, Only this time and Don't allow](images/phone-camera-permission.png)

*The camera is used only to read the code.*

## If it does not connect

On the PC's **Connect a phone** page, open **My phone doesn't connect**:

- **Allow in Windows Firewall** lets the phone in on Private networks. Windows asks for administrator permission once.
- **Open network settings** lets you check that your home network is set to Private. On a Public network Windows keeps the phone out.

More help is in [Troubleshooting](Troubleshooting).

## Allow notifications

After the first connection Android asks whether CHERNOBYL may send notifications. Allow it if you want alerts for approval requests and finished sessions. See [Notifications and background](Notifications-and-background).

![Android asking Allow CHERNOBYL to send you notifications, over the app's Home screen](images/phone-notification-permission.png)

*Android 13 and later ask once.*

## If you cannot scan

The Windows app shows the code as a picture only. To get it as text, open PowerShell on the PC and run this with your PC's address on your Wi-Fi:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --pair --endpoint ws://<your PC's LAN address>:8787
```

Copy everything after `payload:` (the part in curly brackets) to your phone, tap **No camera? Paste the code**, paste it, and tap **Connect to this computer**.

If a code reaches the app as a link, for example from the system camera, the app fills it in and warns you that it came from another app. It never connects by itself in that case. Only continue if you started it yourself.

## Check the connection

**Profile**, **Your computer** shows the connected computer, every address the phone tries, in order, and whether it is connected.

## Remove a phone

If a phone is lost, or you stop using it, open CHERNOBYL on the PC and press **Remove** next to it. Its connection closes at once and it cannot come back without a new code.

If you set up with the script, list the phones and revoke one by its id:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --devices
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --revoke <device-id>
```

The phone shows its own id under **Profile**, **Your computers**. Restoring an older backup later does not bring a removed phone back.

## Disconnect on the phone

**Profile**, **Your computers**, **Disconnect** next to a computer deletes its key from the phone. Other computers stay connected. When none is left, the app goes back to demo data. This does not remove the phone on the PC. Do both if the phone should never connect again.

## How pairing works

- The code carries the PC's addresses, an id for the PC and for this phone, a 256-bit key made for this one phone, and the access key.
- When the phone connects, phone and PC prove to each other that they hold that key. The first connection then replaces it with a new one, so the same code is refused if anyone tries it again.
- From then on every message is encrypted end to end. The key stays in the Android Keystore on the phone and is protected by Windows on the PC.

## The access key

The access key (the `HOST_TOKEN` variable on the PC) lets a connection in. The code brings it, so there is nothing to type. You enter it yourself only with the [Android 4.4 tablet client](Android-4.4-tablet-client), or when the companion is older than 0.1.3.

A key belongs to the computer it came from. The phone keeps one for each computer and sends it only to the addresses that came in the same code. **Profile**, **Security & device** shows whether it is stored.
