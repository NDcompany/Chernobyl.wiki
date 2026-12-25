# Approvals

When an agent wants to run a command or change a file, it can stop and ask. The request comes to your phone with the exact command. The PC enforces your answer, not the phone.

> **Not every agent asks about everything.** Hermes runs most commands without asking unless you change one setting. Crush does not ask for a short list of read-only commands. See [how each agent asks](Agents#compare-the-agents).

## Where requests appear

- As an [alert](Notifications-and-background) on the phone.
- On **Home**, under **Waiting for you**.
- On the **Approvals** tab.
- Inside the conversation, at the action it is about.

![The Approvals tab with six numbered markers](images/app-approvals.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Agent and session | Who asks |
| 2 | Command or file | What it wants to do |
| 3 | Risk | See the table below |
| 4 | "Expires in" | How long the request waits |
| 5 | **Decided** | What was answered before |
| 6 | Number on the tab | How many requests wait |

| Risk | Usually |
| --- | --- |
| **High risk** | A command |
| **Medium risk** | A change to a file, opening a web address, or another tool |
| **Low risk** | Reading and searching |

The label only goes by the kind of action. It does not know what a command does. Always read the command.

## Answer a request

Tap the request. The conversation opens at that place.

![A request in the conversation with six numbered markers](images/app-request-in-conversation.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Needs you** | The session waits |
| 2 | Card header | The kind of action |
| 3 | Command | Exactly what will run, and the folder under it |
| 4 | **Allow** | Runs it this one time |
| 5 | **Deny** | It does not run. The agent is told and may try another way |
| 6 | **Stop asking in this session** | [Allows everything](#allow-everything-in-one-session) from now on |

You then see "Allowed once" or "Denied". An agent may ask again for the same command after a denial.

## A request to change a file

![A request to change a file with five numbered markers](images/app-request-file-change.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Edit** | The agent wants to change a file |
| 2 | File | Its name, and how many lines are added and removed |
| 3 | The change | Lines with + are new, lines with - go away |
| 4 | **Allow** | Makes this change |
| 5 | **Deny** | Leaves the file as it is |

## More answers

Some agents offer more than Allow and Deny. Tap **More...** to see them.

![More answers to a request with three numbered markers](images/app-more-options.webp)

*From the demo, with a Claude Code session.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **More...** | Opens the extra answers |
| 2 | Always allow | Saves a rule on the PC, so this kind of command is not asked again. The text under it names the file |
| 3 | **Deny and tell Claude why** | Your reason goes to the agent, so it can do it another way |

| Agent | Answers you can give |
| --- | --- |
| Claude Code | Allow, deny, deny with a reason, allow for this session, save a rule |
| Codex | What Codex itself offers, such as allow, a rule for this kind of command, deny, stop |
| OpenCode | Allow, always allow until OpenCode restarts, deny with a reason |
| Antigravity, Hermes, Goose, Copilot, Crush | Allow once or deny. Their "always" answers are never shown on the phone |

## The request page

A request without a live conversation opens on its own page. This happens for Claude Code sessions in a terminal or VS Code on the PC, and in the demo.

![The request page with seven numbered markers](images/app-request-page.webp)

*From the demo.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | What it is | The action, the agent, the session and the risk |
| 2 | **Why it asks** | The agent's own reason |
| 3 | Command | Exactly what will run |
| 4 | "Expires in" | Time left |
| 5 | **Allow for this session** | The same command runs without asking until the session ends |
| 6 | **Allow** | This one time |
| 7 | **Deny** | Not at all |

## Questions and plans

An agent can also ask you a question or show you a plan.

- A question has choices. Tap one, or **Other answer...** to write your own.
- A plan can be approved or sent back.

These always come to you, also when **Allow everything** is on.

## Allow everything in one session

With this on, one session stops asking. The agent can then run commands and change or delete files without you. Use it for work you would have said yes to anyway.

1. Open the session and tap the three dots.
2. Turn on **Allow everything**. You can also tap **Stop asking in this session** on a request.
3. Read the text and tap **Allow everything**.

![The question before everything is allowed, with four numbered markers](images/app-allow-everything-confirm.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | What it can do | The agent acts without asking |
| 2 | Limits | Only this session. Questions and plans still come |
| 3 | **Allow everything** | Turns it on. A request that is waiting is allowed at once |
| 4 | **Cancel** | Changes nothing |

![A session that allows everything, with two numbered markers](images/app-allow-everything-on.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | "Allows everything" | Stays at the top while it is on |
| 2 | Switch | Turns it off again |

- It covers this one session only.
- It stays on until you turn it off, also after the PC restarts and while your phone is offline.
- Every action it allows is recorded on the PC.
- A request that only offers a permanent rule still comes to you.
- An agent started by another agent follows its own settings.

## How long a request waits

- A live request waits up to 24 hours. After that it can no longer be answered.
- Requests from Claude Code sessions in a terminal or VS Code wait 120 seconds on the phone. Then the PC asks as usual.
- Some demo requests end after 2 minutes.

When you have several phones, the first answer counts. The others show who answered. See [Several phones and computers](Several-phones-and-computers#who-answers-first).

## Claude Code sessions started on the PC

Claude Code in a terminal or VS Code can ask your phone too.

1. On the PC, open CHERNOBYL and press **Settings**.
2. Tick **When Claude Code on this PC asks for permission, ask my phone too** and press **Save**.

With the script, use `-PhoneApprovals`, or run:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --install-hooks
```

This adds a hook to `%USERPROFILE%\.claude\settings.json` and keeps a copy of the old file. `--uninstall-hooks` takes it out again. `--install-hooks --timeout <seconds>` changes the 120 seconds.

- It works for sessions in the folders you added.
- When no phone is connected, the PC asks as usual.
- Questions and plans of these sessions stay on the PC.

## What the phone can never do

Modes that switch an agent's questions off are not offered on the phone, and commands that do so are refused. Adding a folder still means trusting it: see [Install on your PC](Install-the-companion#adding-a-folder-means-trusting-it).

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| The agent ran a command without asking | The agent decided it did not need to ask, or a saved rule allows it, or **Allow everything** is on | Look for "Allows everything" at the top. For Hermes, change [one setting](Agents#hermes). For Crush, see [Crush](Agents#crush). Rules are in the agent's own settings on the PC |
| "No answer needed any more" | It expired, or someone answered it on the PC or another phone | Nothing. The agent asks again if it still needs to |
| The request is gone before you opened it | Another device was first | See **Decided** on the Approvals tab. It names the device |
| You allowed it and nothing happens | The agent is slow, or it asks again for the next step | Look at the bottom of the conversation. "Waiting for you" means there is a new request |
| It keeps asking for the same command | The command failed, or you denied it and the agent tries again | Open the card to read the output. Write a message that says what to do instead, or tap **Stop** |
| Requests from VS Code do not come to the phone | The option is off, the folder is not on the list, or no phone was connected | Turn the option on and add the folder |
| No alert for a request | See [Notifications](Notifications-and-background#troubleshooting) | |

## Next steps

- [Plans and audit](Plans-and-audit)
- [Agents](Agents)
