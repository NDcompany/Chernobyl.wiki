# Sessions

A session is one agent working in one folder on your PC. On the phone you read along, send the next message, answer its requests, and stop or end it.

To begin one, see [Start a task](Start-a-task).

## Find a session

Open the **Sessions** tab.

![The Sessions tab with five numbered markers](images/app-sessions.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **+** | Starts a new task |
| 2 | **Search sessions** | Finds a session by name |
| 3 | Agent filter | One agent only |
| 4 | State filter | One state only |
| 5 | A session | Tap it to open the conversation |

| Badge | Meaning |
| --- | --- |
| **Needs you** | It waits for your answer |
| **Live** | The agent is working |
| **Done** | The last work is finished. You can still write to it unless it was ended |
| **Stopped** | It was stopped before it finished |
| No badge | Nothing is happening. You can write to it |

## The conversation

![A conversation with ten numbered markers](images/app-conversation-parts.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Back | Returns to the list |
| 2 | Title | The session's name, the agent and the computer |
| 3 | Badge | The state |
| 4 | Three dots | Opens the [session menu](#the-session-menu) |
| 5 | Your message | What you asked |
| 6 | **Thought** | What the agent was thinking. Tap to open |
| 7 | Camera | [Attach a photo](Voice-typing-and-photos#attach-a-photo), where the agent takes pictures |
| 8 | Message box | Write the next message |
| 9 | Microphone | [Say it](Voice-typing-and-photos) |
| 10 | **Stop** or **Send** | Stops the work while the agent is busy. Sends your message otherwise |

Every action of the agent has its own card. Tap a card to open it.

![A finished conversation with five numbered markers](images/app-conversation-finished.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Thought** | The thinking, closed |
| 2 | Action card | An opened card with what the agent ran |
| 3 | Output | What the command answered |
| 4 | Answer | What the agent tells you |
| 5 | **Done** | How long it took, and the tokens used when the agent reports them |

A card can also say **Failed** or **Denied**. A failed command is not always a problem. Agents often try something else after it.

![A failed command with four numbered markers](images/app-command-failed.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Failed** | The command ended with an error |
| 2 | **Input** | What was run |
| 3 | Output | Why it failed. Here the folder existed already |
| 4 | Next request | The agent tries again and asks again |

## The agent's plan

Some agents show a list of steps and tick them off as they work.

![A conversation with a plan and three numbered markers](images/app-conversation-plan.webp)

*From the demo.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Thought** | Tap to read |
| 2 | **Plan** | The steps. Done steps are crossed out. The count is at the top right |
| 3 | **Jump to latest** | Goes back to the newest part |

## Send a message

1. Tap the message box and write. The box grows as you type.
2. Tap **Send**.

What happens while the agent is still working depends on the agent. The box tells you:

| Text | Meaning |
| --- | --- |
| "Joins the current turn" | The agent reads your message while it works |
| "Waiting, goes in next" | It is sent when the current work is done |
| No sending until the work is done | Hermes, Goose, Copilot and Crush. Wait, or tap **Stop** first |

Type `/` to see the agent's own commands, where it has them. Commands that would switch off approvals are refused.

## Stop the work

Tap **Stop**. The agent ends what it is doing. The session stays open for your next message.

## The session menu

Tap the three dots at the top right.

![The session menu with seven numbered markers](images/app-session-menu.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Allow everything** | This session stops asking. Read [Approvals](Approvals#allow-everything-in-one-session) first |
| 2 | **Files** | [Look at the folder](Files-and-changes) |
| 3 | **Changes** | [Review, commit and push](Files-and-changes#review-the-changes) |
| 4 | **Permission mode** | [What the agent asks about](#permission-mode) |
| 5 | **Model** | The model it uses from your next message on |
| 6 | **Rename** | [Change the name](#rename-a-session) |
| 7 | **End session** | [Finish it for good](#end-a-session) |

You only see what the agent supports. Other rows can be **MCP servers** (which ones are connected), **Context used** (how full the agent's memory is) and [**Sub-agents and tasks**](Sub-agents-and-tasks) (Claude Code only).

## Permission mode

![The permission mode choices with three numbered markers](images/app-permission-mode.webp)

*From the demo, with a Claude Code session.*

| # | Mode | What the agent does |
| --- | --- | --- |
| 1 | **Ask before edits** | Asks before editing files or running commands |
| 2 | **Accept edits** | Edits files without asking. Commands still ask |
| 3 | **Plan** | Reads and plans only. Nothing changes until you approve the plan |

Not every agent has all three. The [table of agents](Agents#compare-the-agents) shows which. Modes that never ask are not offered on the phone.

## Rename a session

1. Tap the three dots, then **Rename**.
2. Type the new name, up to 80 characters.
3. Tap **Rename**.

![The Rename session window with two numbered markers](images/app-session-rename.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Name | The new name. The line under it says whether it also shows in the agent on the computer |
| 2 | **Rename** | Saves it. Grey until you change something |

## End a session

1. Tap the three dots, then **End session**.
2. Tap **End session** again to confirm.

![The question before a session ends, with two numbered markers](images/app-session-end.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **End session** | Ends it. It takes no more messages |
| 2 | **Cancel** | Goes back |

You can still read it, on the phone and on the PC. A Codex session has no **End session**.

## Go on with an older session

Open it from the list and write a message. The agent starts again and goes on from where it was. The first answer can take longer.

## Sessions you started on the PC

The phone also lists sessions from your folders that you started at the PC.

- **Claude Code**: a session that is running on the PC shows **Live** and you can read along. Your message goes into that same session. If the PC is still working, it waits until that turn ends. The open window on the PC does not show what you wrote from the phone; Claude is told about it with your next message there.
- **Codex**: threads from your folders are listed. If one is open in the Codex app, the phone offers to continue in a copy.
- Other agents: the list comes from the agent's own history.

When the app says "In use on" and the PC's name, tap **Continue in a copy...**. A copy starts on the phone and the original stays as it is. Antigravity, Hermes, Goose, Copilot and Crush cannot make a copy.

To answer the requests of Claude Code sessions on the PC, see [Approvals](Approvals#claude-code-sessions-started-on-the-pc).

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "This session has ended" | It was ended on the phone or the PC | Start a new task. You can still read the old one |
| "Earlier messages are only on the computer" | The phone gets the newest part of a long conversation | Read the rest in the agent on the PC |
| You cannot send while the agent works | This agent takes no messages during its work | Wait, or tap **Stop** |
| "... sessions cannot be forked from the phone" | This agent cannot copy a session | Write to the session when it is no longer in use on the PC |
| "that command switches approvals off, so it only works at the computer" | You typed a command that would stop the agent from asking | Use it at the PC if you really want it |
| A session has a request, but no **Needs you** badge | Seen in 0.5.0 with a Goose session after the PC side had restarted | The request is still on Home and Approvals. Answer it there |
| An unnamed Crush session is called "Untitled Session" | Crush gives it that name | Rename it |
| An OpenCode task in a terminal does not stream | `opencode run` starts its own private server | Run `opencode run --attach http://127.0.0.1:4096 "..."` |
| **Jump to latest** covers a line | It stays visible in some conversations | Scroll a little |

## Next steps

- [Approvals](Approvals)
- [Files and changes](Files-and-changes)
