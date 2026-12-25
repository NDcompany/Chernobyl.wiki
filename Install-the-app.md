# Install the app

The phone app runs on Android 7.0 or later. For Android 4.4 tablets there is a separate app: see [Android 4.4 tablet client](Android-4.4-tablet-client).

CHERNOBYL is not on Google Play. You install it from GitHub, and [Obtainium](Updates-with-Obtainium) can keep it updated.

## 1. Download the file

1. On your phone, open the [latest release](https://github.com/NDcompany/Chernobyl/releases/latest).
2. Download `chernobyl-0.5.0-android.apk`. The number changes with each release.
3. To check the file first, see [Checking downloads](Checking-downloads).

## 2. Install it

1. Open the downloaded file from your browser's downloads or a file manager.
2. The first time, Android asks you to allow installs from that app. Allow it, go back and tap **Install**.
3. Open **CHERNOBYL**.

## 3. First start

Three short slides explain the app. Tap **Next** or **Skip**, then **Get Started**. The welcome screen follows. There is no account and no sign-in.

![The welcome screen with three numbered markers](images/app-welcome.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **What should we call you?** | Optional. The app and your computer use it to greet you. You can change it later: see [Your name and phone name](Your-name-and-phone-name) |
| 2 | **Connect your computer** | Opens the page where you scan the code. Set up the PC first: [Install CHERNOBYL on your PC](Install-the-companion) |
| 3 | **Try the demo** | Shows the app with made-up data: [Using demo mode](Using-demo-mode) |

## What the app asks permission for

| Permission | When | If you refuse |
| --- | --- | --- |
| Camera | To scan the code, and to take a photo for an agent | You can [paste the code](Pairing#if-you-cannot-scan). Photos do not work |
| Notifications | After the first connection, on Android 13 and later | You get no alerts. See [Notifications](Notifications-and-background) |
| Microphone | The first time you use voice typing | You can still type. See [Voice typing and photos](Voice-typing-and-photos) |

The app has no permission to read your files, and Android backups leave its data out.

## Uninstall

Uninstalling deletes the phone's key and all settings of the app. To stop the PC accepting this phone, also [remove it on the PC](Pairing#remove-a-phone).

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| Android blocks the install | The browser or file manager is not allowed to install apps | Tap **Settings** in that message, allow it, and go back |
| "App not installed" during an update | The file is signed with another key, for example one you built yourself | Uninstall the old app first. You must connect your computers again |
| The app asks for a newer Android version, or does not install on an old tablet | The phone app needs Android 7.0 | Use the [tablet client](Android-4.4-tablet-client) for Android 4.4 |

## Next steps

- [Install CHERNOBYL on your PC](Install-the-companion)
- [Pairing](Pairing)
