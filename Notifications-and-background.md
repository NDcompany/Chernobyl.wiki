# Notifications and background

The app tells you when an agent needs you and when it has finished. The alerts are made on the phone, from its own connection to your PC. No push service is involved.

## What you get

![Android's notification list with three numbered markers](images/app-alerts.webp)

| # | Alert | When |
| --- | --- | --- |
| 1 | An agent needs you | It asks for permission or has a question. The alert names the agent, the computer and the command |
| 2 | **Finished** | An agent has finished its work. The alert names the session and the computer |
| 3 | **Background connection** | Stays while the app is connected in the background. It keeps the alerts coming |

- Tap an alert to open the conversation at the request. There are no Allow or Deny buttons in the alert itself, so you always see the whole command first.
- On a locked screen the content is hidden.
- When you answer on another device, the alert goes away here too.
- While the app is open, a message at the top with an **Open** button comes instead.

## Choose your alerts

1. Allow notifications when Android asks, after the first connection.
2. Open **Profile**, **Notifications**.

![The notification settings with three numbered markers](images/app-notifications.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Notifications** | All alerts on or off |
| 2 | **An agent needs you** | Requests and questions |
| 3 | **An agent has finished** | Finished work |

## When alerts do not come

Alerts stop:

- while the PC is off, asleep or offline;
- after you swipe the app away from the list of recent apps;
- after the phone restarts, until you open the app once.

When the connection returns, the app tells you about requests it missed, up to three.

A session you started at the PC gives a **Finished** alert only when its work took a minute or longer.

## Let it run in the background

Some phones stop apps to save power. If alerts are late or missing:

1. Open the phone's **Settings**, **Apps**, **CHERNOBYL**.
2. Open **Battery** (the name differs from phone to phone).
3. Choose the setting that does not limit the app, often called **Unrestricted**.

How each phone maker handles this has not been checked for this guide.

## Tablet

The Android 4.4 app has its own settings: see [Android 4.4 tablet client](Android-4.4-tablet-client#settings-and-alerts).

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| No alerts at all | Notifications are off in Android or in the app | Check **Profile**, **Notifications**, then the phone's own settings for CHERNOBYL |
| Alerts stop after some hours | The phone stopped the app | [Let it run in the background](#let-it-run-in-the-background) |
| No **Background connection** in the list | The app was swiped away or the phone restarted | Open the app once |
| The PC stops answering at night | It went to sleep | Turn on **Keep this PC awake while CHERNOBYL is on** in **Settings** on the PC |
| "X no longer allows this phone" | The phone was removed on that PC | Scan a new code if it should have access |
| An alert for a request that is already answered | The phone was offline when it was answered | Open the app. The list corrects itself |

## Next steps

- [Approvals](Approvals)
- [Remote access](Remote-access)
