# Approvals

When an agent wants to run a command, edit a file or open a network connection, it can stop and ask. CHERNOBYL puts that request on your phone with the exact command and its risk, and you answer there.

Your answer goes back to the companion on the PC, which checks it before the agent continues. The PC enforces every decision, not the phone. A request that has expired can no longer be approved, on either side.

## The Approvals tab

The **Approvals** tab lists every request waiting for you, newest first, with the agent, host and session, a risk label (**Low**, **Medium** or **High risk**), the exact command and how long is left. The tab's badge counts them.

![Approvals tab listing a high risk shell command from Claude Code and a medium risk npm install from OpenCode, each with the exact command and time left](images/phone-approvals.png)

*Requests waiting for an answer, with their risk and time left (demo data).*

![Approvals tab on a phone paired with a companion serving demo data: a medium risk npm install and a low risk file write](images/phone-companion-demo-approvals.png)

*A low risk request (writing a file) next to a medium risk one.*

## Answer a request

Tap a request to see it in full: why the agent asks, the exact command, the folder and the time left.

![Approval request screen: Open network connection, High risk, from Codex, with why the agent asks and the exact GET request](images/phone-approval-request.png)

*An approval request in full.*

![The decision part of the approval request: Approve Once and Reject buttons, and a separate Approve for Session action](images/phone-approval-request-decision.png)

*Approve once, reject, or approve for the whole session.*

- **Approve Once** lets this exact command run one time. The next ask is a new request.
- **Reject** stops the action. The agent adapts or stops the task.
- **Approve for Session** is a separate action: the same command stays allowed until the session ends, with no further prompts for it.

![The Approvals tab with a toast reading Approved for this run](images/phone-approved-toast.png)

*A confirmation after you decide.*

## Stop asking in one session

From version 0.3.1 you can let one session run without asking you. Open the session, tap the three dots and turn on **Approve everything in this session**, or tap **Stop asking in this session** on a request. The app asks you to confirm.

- **It covers that session only**, and it is off until you turn it on. While it is on, the session's header says "approving everything". You turn it off in the same menu.
- **It stays on until you turn it off**, also after the PC restarts and while your phone is offline.
- **The agent can then do anything it could do after your tap**, such as deleting files or pushing code. Use it for work you would have said yes to anyway.
- **Questions and plans still come to you**, and so does a request that only offers a permanent rule.
- Each request is approved once and recorded on the PC. No rule is saved, and no permission mode or settings file is changed.
- It also works for Claude Code sessions in a terminal or VS Code on the PC, when the approval hook below is installed.
- An agent that another agent starts, for example `agy` run by Claude, still follows its own settings and may refuse a command by itself.

Both the phone app and the Windows app must be 0.3.1 or newer. It has been tested with Claude Code, not yet with Codex, OpenCode or Antigravity.

## Approvals inside a live conversation

In a live Claude Code, Codex, OpenCode or Antigravity conversation, the request appears inside the tool card, with the agent's own options. **Allow** and **Deny** are always there; **More** shows the rest.

![A Claude Code conversation waiting for approval to run npm test with Allow, Deny and More buttons](images/phone-conversation-approval.png)

*A request inside the conversation, with the command, folder and the agent's reason.*

![The More options opened: always allow npm test in this project, which saves a rule on the PC, and deny and tell Claude why](images/phone-conversation-approval-options.png)

*More answers: a saved rule for the project, or a deny with a reason the agent reads.*

What the options can be, depending on the agent:

| Agent | Options on the phone |
| --- | --- |
| Claude Code | Allow once, allow for the session, a saved rule after a confirm that names the rule and the file it goes in, or deny with a reason |
| Codex | Exactly the options Codex lists, such as allow, a proposed command rule that stays in force, deny, and stop; file changes can also be allowed for the session |
| OpenCode | Allow once, always allow the offered pattern until OpenCode restarts, or deny with an optional reason |
| Antigravity | Allow once or deny. Antigravity's "always" options are never offered, and the companion never changes agy's settings |

Questions an agent asks (for example OpenCode's question tool) are answered in the same place.

When a session is waiting, its screen shows a banner that leads to the request.

![A session screen with an Approval needed banner for npm run check above the session's steps](images/phone-session-approval-needed.png)

*A session waiting for your approval.*

## How long a request waits

- Live requests from the agents wait up to **24 hours** (none of the agents expires its own requests).
- Demo requests expire after **2 minutes**.
- An expired request shows as expired and can no longer be decided.

## Approvals for Claude Code sessions started on the PC

Claude Code sessions you start yourself in a terminal or VS Code can ask your phone too. Install the approval hook once on the PC:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --install-hooks
```

or tick **When Claude Code on this PC asks for permission, ask my phone too** in the Windows app, or pass `-PhoneApprovals` to the setup script. The hook is added to `%USERPROFILE%\.claude\settings.json`, after a backup to `settings.json.chernobyl-backup`.

- The phone gets **Allow** or **Deny** for those prompts while it is connected, for sessions in your allow-listed folders.
- If the phone does not answer within **120 seconds**, or no phone is connected, the PC asks as usual, unless you turned on [Approve everything](#stop-asking-in-one-session) for that session. `--install-hooks --timeout <seconds>` changes the wait.
- Questions and plan approvals of PC sessions stay on the PC.

To remove the hook:

```powershell
& "$env:LOCALAPPDATA\Programs\CHERNOBYL\chernobyl-companion.exe" --uninstall-hooks
```

## What is never reachable from the phone

Modes that bypass permissions are never offered on the phone. Allow-listing a folder still means trusting it: see [Install the companion](Install-the-companion#allow-listing-a-folder-means-trusting-it).

## On the PC

The companion's terminal screen (`chernobyl-companion.exe --tui`) also lists sessions and approvals on the PC: `a` approves, `x` rejects, `j` and `k` move, `r` refreshes, `?` shows help and `q` quits.

Next: [Plans and audit](Plans-and-audit).
