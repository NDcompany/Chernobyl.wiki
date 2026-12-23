# Notifications and background

CHERNOBYL alerts you on the phone when an agent asks for approval and when a session finishes. The alerts are created by the app itself from its own connection to your PC. There is no push service (no Firebase Cloud Messaging), so alert content never leaves your phone and PC.

## Turn alerts on

1. Allow notifications when Android asks after the first connection (Android 13 and later).
2. Open **Profile**, **Notification settings** and choose what you want:
   - **Push notifications**: device-level alerts on or off.
   - **Approval alerts**: when an agent requests permission.
   - **Session finished**: when a task completes.

![Notification settings with switches for Push notifications, Approval alerts and Session finished, and a note about the background connection](images/phone-settings-notifications.png)

*Notification settings.*

![An Android notification from CHERNOBYL: Approval needed, Claude Code wants to run shell command: npm run check](images/phone-notification-approval.png)

*An approval alert. Tap it to open the app.*

## The background connection

While a host is paired, a foreground service keeps the connection open with the app in the background. Android shows it as an ongoing notification, **Background connection**, "Connected to your desktop companion".

![An ongoing Android notification: Background connection, Connected to your desktop companion](images/phone-notification-background.png)

*The ongoing notification that keeps alerts coming while the app is in the background.*

Alerts do **not** arrive:

- while that connection is down (for example the PC is off or out of reach);
- after you swipe the app away from recent apps;
- after the phone restarts, until you open the app again.

The app has been tested on emulators so far. How phone makers' own battery settings affect the background connection has not yet been checked on physical phones.

## Connection states

The status at the top of Home tells you where the connection stands.

![Home with a yellow status reading Reconnecting](images/phone-reconnecting.png)

*Reconnecting: the app retries on its own. Commands you sent wait and are sent again once it reconnects.*

![Home with a red status reading Access denied, re-pair this phone](images/phone-denied.png)

*Not allowed (called Access denied before 0.2.0): the app stops trying until you act. See [Troubleshooting](Troubleshooting).*

## Tablet client

The Android 4.4 tablet client has its own alert settings and a **Keep the connection awake** option. See [Android 4.4 tablet client](Android-4.4-tablet-client).
