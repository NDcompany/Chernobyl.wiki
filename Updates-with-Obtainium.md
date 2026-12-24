# Updates with Obtainium

CHERNOBYL is published only on [GitHub Releases](https://github.com/NDcompany/Chernobyl/releases/latest). It is not on Google Play, F-Droid or IzzyOnDroid.

To get app updates on your phone without checking GitHub yourself, use [Obtainium](https://github.com/ImranR98/Obtainium), a free Android app that installs and updates apps straight from their GitHub releases.

## Add CHERNOBYL to Obtainium

1. Install Obtainium from its own GitHub page.
2. Open Obtainium and choose to add an app.
3. Paste the repository address:

   ```text
   https://github.com/NDcompany/Chernobyl
   ```

4. Add the app. Obtainium reads the latest release.

Each release carries two APK files:

| File | For |
| --- | --- |
| `chernobyl-0.3.2-android.apk` | Phones on Android 7.0 or later (app ID `in.ndcompany.chernobyl`) |
| `chernobyl-kitkat-0.3.2-android4.4.apk` | Android 4.4 tablets (app ID `in.ndcompany.chernobyl.kitkat`) |

If Obtainium asks which APK to install, pick the one for your device. The version numbers in the file names change with each release.

## What to expect

- Updates are signed with the same release key as the first install, so Android installs them over the old version. An APK signed with a different key is refused; see [Checking downloads](Checking-downloads#check-the-android-apps-signature).
- Your pairing stays across app updates.
- A release can change only one part. For example, release 0.1.1 updated the Windows companion and left both apps at the same version, so there was nothing new to install on the phone.

## Update the Windows companion

Obtainium only covers the Android apps. For the PC, see [Install CHERNOBYL on your PC](Install-the-companion#update-the-companion).
