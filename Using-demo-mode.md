# Using demo mode

Demo mode shows the app with made-up data and no PC. Nothing runs anywhere. It is a safe place to try the buttons.

## Start the demo

On the welcome screen, tap **Try the demo**.

![Home in demo mode with three numbered markers](images/app-demo-home.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Demo** | This label stays at the top of every page, so you always know the data is made up |
| 2 | Profile picture | Opens your profile |
| 3 | **Profile** tab | Also has **Leave the demo** |

The app also shows the demo after you disconnect your last computer.

## What to try

1. Open **Approvals** and tap a request. Answer it with **Allow** or **Deny**. Some demo requests run out after 2 minutes; one lasts longer.
2. Open **Sessions** and tap "Refactor billing module". You see a plan, a finished edit and a request in one conversation.
3. Tap the three dots and open **Permission mode**.
4. Start a new task with one of the sample agents.

## What the demo does not have

- [Accounts and limits](Accounts-limits-and-achievements) are not in the demo.
- There are no real answers from an agent.

## Leave the demo

Open **Profile** and tap **Leave the demo**. You are back on the welcome screen. Tap **Connect your computer** to begin for real: [Pairing](Pairing).

## Demo data from the PC

If you start the command-line companion without any settings, it serves demo data of its own. The Windows app and the setup script turn that off. To turn it off by hand, set `"enabled": false` on the `mock` entry in `companion.json`.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| Computers and sessions you do not know | You are in the demo. Look for the **Demo** label | Tap **Leave the demo**, or add your computer |
| A demo request says no answer is needed any more | Its time ran out | Open another one |

## Next steps

- [Quick start](Quick-start)
- [The app at a glance](The-app-at-a-glance)
