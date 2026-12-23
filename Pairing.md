# Pairing

Pairing connects your phone to the companion on your PC. It happens once per phone. There are no accounts: the phone's identity is the key it receives when you pair.

Before you start, [install the companion](Install-the-companion) and keep its PowerShell window open. You need the pairing QR code it printed. For a new code at any time, open **Pair phone with CHERNOBYL** from the Start menu.

## How pairing works

- The companion prints a QR code that works **once** and expires after **5 minutes**.
- The QR code carries the PC's address (or several), a host id, a device id, a 256-bit key made for this one phone and, from version 0.1.3, the companion's access token. Keep it to yourself: whoever scans a fresh code can pair with your PC.
- When the phone connects, phone and PC prove to each other that they hold that key. The first connection then replaces the key with a new one, so the same QR code is refused if anyone tries it again.
- From then on every message is encrypted end to end. The key stays in the Android Keystore on the phone and is protected by Windows on the PC.

## Pair the phone

1. Open CHERNOBYL and tap **Pair with a host** on the welcome screen. (If you are already in the app, open **Profile**, **Connected hosts**, **Connect a host**.)
2. Tap **Scan QR code** and allow the camera when Android asks.
3. Point the camera at the QR code on the PC. The app pairs at once.

If the phone is already paired with another PC, the app shows the details first and pairs only when you tap **Pair with this host**.

The app shows "Paired, reconnecting" and returns to Home. When the connection is up, the top of Home says how many hosts are online.

![Connect a host screen with a Scan QR code button and a No camera? Enter it by hand link](images/phone-connect-host.png)

*The Connect a host screen.*

![Android asking whether CHERNOBYL may take pictures and record video, with While using the app, Only this time and Don't allow](images/phone-camera-permission.png)

*The camera is used only to read the pairing QR code.*

![The QR scanner on its own full screen, with a square viewfinder and a Close scanner button](images/phone-scan-qr.png)

*The scanner. Fit the whole code inside the frame. (This capture comes from an emulator's test camera.)*

### If you cannot scan

The companion prints a line that starts with `payload:` above the QR code. Copy everything after `payload:` (the part in curly brackets) to your phone, tap **No camera? Enter it by hand**, paste it into the box, and tap **Pair with this host**. The companion also prints only that line when the QR code would be too large, for example with several addresses.

![The pasted pairing payload, blurred, with the host, device, endpoint and expiry time listed under it above the Pair with this host button](images/phone-pair-paste.png)

*A pasted payload. The app lists every address it will connect to before you pair. The key in the payload is blurred here.*

### A pairing link

If a pairing payload reaches the app as a link (for example a QR code read by the system camera, or a shared link), the app opens this screen with the payload filled in and warns you that it came from another app. It never pairs on its own: you still tap **Pair with this host**. Only continue if you started the pairing yourself.

![Pairing details with a yellow warning reading Opened from another app or link, only continue if you started this pairing](images/phone-pair-from-link.png)

*A payload that arrived as a link carries a warning.*

If the phone is already paired, the screen also says which host the new pairing replaces.

![Pairing details with two warnings: This replaces your current host, and Opened from another app or link](images/phone-pair-replace.png)

*Pairing again replaces the current host.*

![Connect a host screen with a toast at the bottom reading Paired, reconnecting](images/phone-paired-toast.png)

*After you tap Pair with this host.*

## The access token

The setup script turns on an access token, and every connection beyond loopback needs one. From version 0.1.3 the QR code brings it, so there is nothing to type.

You type the token yourself only when the phone app or the companion is older than 0.1.3, or with the [Android 4.4 tablet client](Android-4.4-tablet-client). In the phone app:

1. Open **Connect a host**, tap **No camera? Enter it by hand**, and paste the token into **Access token (optional)**. (Versions before 0.1.3 show the form right under the pairing box.)
2. Scan or paste the pairing QR code. The token is saved with that pairing.

Already paired without the token? Open the same form again, fill in **Name**, **Address** and the token, and tap **Connect host**: the app reconnects with it straight away.

Version 0.1.0 of the app loses a token entered before pairing. Install the latest version instead.

A token belongs to the PC it was entered for. Pairing a different PC deletes it, so the phone never sends one PC's token to another. To check it, open **Profile**, **Security & device**: **Host token** should say **Stored in keystore**.

![The manual form on the Connect a host screen with Name, Address, a masked Access token field, Local and Remote type chips and a Connect host button](images/phone-connect-host-form.png)

*The form for entering a host by hand. Its token field stores the access token in the keystore.*

![Security and device settings showing the pairing with its device id and Host token: Stored in keystore](images/phone-settings-security-token.png)

*Paired, with the token stored.*

## Allow notifications

After the first connection Android asks whether CHERNOBYL may send notifications. Allow it if you want alerts for approval requests and finished sessions. See [Notifications and background](Notifications-and-background).

![Android asking Allow CHERNOBYL to send you notifications, over the app's Home screen](images/phone-notification-permission.png)

*Android 13 and later ask once.*

## Check the pairing

**Profile**, **Connected hosts** shows the paired host marked **Real**, its host id, this phone's device id, every address in dial order, and whether it is connected.

![Connected hosts showing a Paired Host marked Real with its host id, device id, one endpoint and Connected, above the PC's host card](images/phone-settings-hosts-paired.png)

*A paired host. "Real" means a desktop companion, not demo data.*

![Security and device settings showing Pairing: Paired, the device id, Remove stored token and Unpair this host buttons, and the command to revoke this phone from the PC](images/phone-settings-security-paired.png)

*Security & device names this phone's device id and the exact command to revoke it on the PC.*

## Pair again or another phone

Each phone needs its own QR code. On the PC, print a new one:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --pair --endpoint ws://<your PC's LAN address>:8787
```

If the companion is running, `--pair` asks it to create the offer, so you do not need to restart it. Add more `--endpoint` options for other addresses (see [Remote access](Remote-access)).

## Revoke a phone

Revoke a phone from the PC if it is lost, or when you stop using it.

1. List the paired phones:

   ```powershell
   & "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --devices
   ```

2. Revoke one by its device id (the phone shows its own id under **Profile**, **Security & device**):

   ```powershell
   & "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --revoke <device-id>
   ```

If the companion is running, the phone's live connection closes at once, and every later attempt from that phone is refused. A later `--restore` of an older backup keeps the revocation.

![PowerShell listing three paired devices with their pairing time and status, then revoking one, which terminated one live session](images/windows-companion-devices-revoke.png)

*Listing devices and revoking one. The revoked phone's connection closes straight away.*

![CHERNOBYL Home with a red status reading Access denied, re-pair this phone](images/phone-denied.png)

*What a revoked phone shows. It stops trying until it is paired again.*

## Unpair on the phone

**Profile**, **Security & device**, **Unpair this host** deletes the pairing key and token from the phone. The app then falls back to demo data. To pair again you need a new QR code from the PC. Unpairing on the phone does not revoke the phone on the PC; do both if the phone should never connect again.
