# Install the app

The CHERNOBYL phone app runs on Android 7.0 or later. For Android 4.4 tablets there is a separate client: see [Android 4.4 tablet client](Android-4.4-tablet-client).

CHERNOBYL is not on Google Play. You install it from GitHub, and you can keep it updated with [Obtainium](Updates-with-Obtainium).

## 1. Download the APK

1. On your phone, open the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest).
2. Download `chernobyl-0.1.0-android.apk` (the version number changes with each release).
3. If you want to check the file first, see [Checking downloads](Checking-downloads).

## 2. Install it

1. Open the downloaded file from your browser's downloads or a file manager.
2. Android asks you to allow installs from that app the first time. Allow it, go back and tap **Install**.
3. Open **CHERNOBYL**.

The app ID is `in.ndcompany.chernobyl`.

## 3. First run

The first time, the app shows three short introduction slides. Tap **Next** to step through them, or **Skip**.

![CHERNOBYL first introduction slide: an illustration of connected agents on a monitor, the heading Your agents. Under control. and a Next button](images/phone-onboarding-1.png)

*The first of three introduction slides. The Simulation badge shows the app is not connected to a PC yet.*

![Second introduction slide showing sample Claude Code and OpenCode agent cards under the heading Connect your agents](images/phone-onboarding-2.png)

*Slide two: the agents you can connect.*

![Third introduction slide showing a sample high risk shell command card under the heading Approve from anywhere, with a Get Started button](images/phone-onboarding-3.png)

*Slide three: approvals with the exact command and its risk.*

Then the welcome screen gives you two choices. There is no account and no sign-in.

![CHERNOBYL welcome screen with a Pair with a host button, an Explore the demo (Simulation) button and a note that no account is needed](images/phone-welcome.png)

*The welcome screen: pair with your PC, or look around the demo first.*

- **Pair with a host** connects the app to the companion on your PC. Set up the companion first: [Install the companion](Install-the-companion), then [Pairing](Pairing).
- **Explore the demo (Simulation)** opens the app with sample data and no PC. See [Using demo mode](Using-demo-mode).

## Permissions the app asks for

- **Camera**, only to scan the pairing QR code. If you refuse, you can paste the pairing line instead.
- **Notifications**, so the app can alert you about approval requests and finished sessions. See [Notifications and background](Notifications-and-background).

The app has no storage permission and does not ask to draw over other apps. App data is excluded from Android backups.

## Uninstall

Uninstalling the app deletes its pairing key, token and settings from the phone. To stop the PC accepting the phone as well, [revoke it on the companion](Pairing#revoke-a-phone).
