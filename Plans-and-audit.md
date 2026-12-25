# Plans and audit

How to follow and approve an agent's plan, and where to look up who allowed what.

## The plan in a conversation

![A conversation with a plan and three numbered markers](images/app-conversation-plan.webp)

*From the demo.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Thought** | What the agent was thinking. Tap to open |
| 2 | **Plan** | The steps. Done ones are crossed out, the circle marks the current one |
| 3 | **Jump to latest** | Goes to the newest part |

The list changes while the agent works. With OpenCode it is OpenCode's own to-do list. Not every agent sends a plan.

## Ask for a plan before any change

Claude Code and Antigravity have a permission mode for this.

1. Open the session, tap the three dots and tap **Permission mode**.
2. Choose **Plan**.
3. Send your message. The agent reads and plans, and changes nothing.
4. When the plan comes, approve it or send it back with what you want changed.

A plan always comes to you, also when the session has **Allow everything** on.

## Your answers on this phone

Open **Profile**, **Approval history**.

![The approval history with four numbered markers](images/app-approval-history.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Answer | **Allowed**, **Denied**, or **Not answered here** |
| 2 | Agent and risk | Who asked, and how risky the kind of action is |
| 3 | Time | When |
| 4 | Command | What it was about |

The page shows your 50 newest answers. They stay on this phone.

## Who answered, on all your devices

Open the **Approvals** tab and look under **Decided**.

![Decided requests with three numbered markers](images/app-approvals-decided.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Request | What was asked |
| 2 | **Allowed** or **Denied** | The answer |
| 3 | Device | The phone or tablet that answered |

No device is named when **Allow everything** answered by itself.

## What the PC keeps

CHERNOBYL on the PC keeps its own record in `%APPDATA%\CHERNOBYL`:

- every command from the phone and what came of it (the newest 5,000);
- requests and answers (the newest 5,000 events, 7 days at most);
- a log of starts, stops, pairings and problems, with an entry for each commit, push, pull and terminal run (the newest 1,000).

Conversations are not in it. See [Privacy and security](Privacy-and-security#what-the-pc-stores).

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| No **Plan** in the permission modes | This agent has no such mode | Write "Make a plan first and wait for my answer" in your message. The agent may not keep to it |
| An answer is missing from the approval history | It was given on another device, or on the PC | Look under **Decided** on the Approvals tab |
| The history is empty after a new install | It is kept only on the phone, and uninstalling deletes it | Nothing to do. The PC still has its own record |

## Next steps

- [Approvals](Approvals)
- [Privacy and security](Privacy-and-security)
