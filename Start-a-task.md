# Start a task

A task is a message to one agent about one folder. It opens a session you can follow and answer from the phone.

## Steps

1. Tap **New task** on Home, or the round **+** button on Sessions or Agents.
2. Choose the agent. Swipe the row sideways to see all of them.
3. Say what it should do.
4. Give the session a name if you like.
5. Choose the folder.
6. Tap **Start**.

![The new task page with six numbered markers](images/app-new-task.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | **Agent** | Who does the work. The agents you see are the ones set up on the computer named at the top |
| 2 | Microphone | Say it instead of typing. See [Voice typing](Voice-typing-and-photos) |
| 3 | **What should it do?** | Your message. It goes to the agent as soon as the session starts |
| 4 | **Name (optional)** | Up to 80 characters. Empty: the first words of your message |
| 5 | **Folder** | Only the folders you allowed on the PC are here |
| 6 | **Start** | Starts the session |

Some agents also show **Model** here. For the others you change the model later in the [session menu](Sessions#the-session-menu).

The conversation opens by itself. An agent can need up to half a minute to start the first time.

## Before you start Hermes

![The new task page with Hermes chosen and two numbered markers](images/app-new-task-hermes.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Hermes | The chosen agent |
| 2 | Note | Hermes runs most commands without asking you, and what to do about it |

To be asked every time, run this once in a terminal on the PC:

```powershell
hermes config set approvals.tools.terminal ask
```

See [Hermes](Agents#hermes).

## Write a good first message

- Say what the result should be: "Add a contact page with a form, in the style of the other pages".
- Name files if you know them.
- Ask for a plan first when the work is big. Claude Code and Antigravity also have a **Plan** [permission mode](Sessions#permission-mode).

## Choose which agents you see here

Open **Profile**, **Agents** and switch off the ones you never use. Their sessions stay visible.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| "No agent is accepting tasks" | No agent on this computer is ready, or you switched them all off | Check **Profile**, **Agents**. On the PC, open **Settings** and tick an agent |
| Your folder is not in the list | It was not added on the PC | Add it in the CHERNOBYL window: **Settings**, **Add a folder**, **Save** |
| "Not sure it worked" | The connection dropped while the task was sent | Look in **Sessions** before you start it again, or you may have it twice |
| "too many open ... sessions (3): end one first" | Hermes, Goose, Copilot and Crush each allow three open sessions | End one: [End a session](Sessions#end-a-session) |
| "wait a few seconds before starting another session" | The PC starts one session at a time | Wait five seconds and try again |
| "the agent would act without asking; start a new session" | The agent changed to a mode that never asks, so CHERNOBYL stopped | Start a new session. If it happens again, check the agent's own settings on the PC |
| It takes long to start | The agent's program is slow on its first start | Wait. The app waits up to 100 seconds |

## Next steps

- [Sessions](Sessions)
- [Approvals](Approvals)
