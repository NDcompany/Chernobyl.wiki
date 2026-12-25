# Agents

CHERNOBYL works with eight AI coding agents. They run on your PC with your own accounts. CHERNOBYL adds no account of its own and does not install or update them.

> **Read this if you use Hermes.** Hermes decides by itself which commands it asks about, and it runs most of them without asking. To be asked every time, run this once in a terminal on the PC:
>
> ```powershell
> hermes config set approvals.tools.terminal ask
> ```
>
> **OpenClaw is not supported.**

## Compare the agents

| Agent | Set it up with | Permission modes on the phone | What asks you |
| --- | --- | --- | --- |
| [Claude Code](#claude-code) | Windows app or script | Ask before edits, Accept edits, Plan | What Claude Code's own rules do not allow already |
| [Codex](#codex) | Windows app or script | None | Every file change, and every command it does not know as read-only |
| [OpenCode](#opencode) | Script or settings file only | OpenCode's own two, for building and planning | What OpenCode's own settings say |
| [Antigravity](#antigravity) | Windows app or script | Ask before edits, Accept edits, Plan | What Antigravity's own rules do not allow already |
| [Hermes](#hermes) | Windows app | Ask before edits, Accept edits | File edits, and only few commands unless you change one setting |
| [Goose](#goose) | Windows app | Ask before edits | Commands and edits |
| [GitHub Copilot CLI](#github-copilot-cli) | Windows app | None | Commands and edits |
| [Crush](#crush) | Windows app | None | Commands and edits, except a short list of read-only commands and what its settings allow |

| Agent | Write while it works | Copy a session (fork) | End from the phone | Accounts and limits | Sub-agents and tasks |
| --- | --- | --- | --- | --- | --- |
| Claude Code | Yes | Yes | Yes | Yes | Yes |
| Codex | Yes | Yes | No | Yes | No |
| OpenCode | It waits its turn | Yes | Yes | No | No |
| Antigravity | Yes | No | Yes | Yes | No |
| Hermes, Goose, Copilot, Crush | No | No | Yes | No | No |

You can stop the work and see the history of every agent. A new version of an agent can change how it behaves.

![The list of agents with four numbered markers](images/app-agents.webp)

*How the list looks with eight agents set up.*

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Computer | Agents belong to a computer |
| 2 | **+** | New task |
| 3 | Search | Find an agent |
| 4 | An agent | Its state. Tap it for its sessions and folder |

## Set up an agent

These steps are the same for every agent except OpenCode.

1. Install the agent on the PC, from its maker.
2. Start it once in a terminal. Sign in, or choose the AI provider it should use. Ask it something, to see that it works.
3. Open CHERNOBYL on the PC and press **Settings**.
4. Tick the agent under **Your AI agents** and press **Save**.
5. On the phone, the agent appears on the **Agents** tab.

If it does not appear, see [An agent is missing](#an-agent-is-missing).

## Claude Code

CHERNOBYL starts Claude Code for tasks from the phone, and also shows the sessions you started in a terminal or VS Code.

**Set-up:** install Claude Code, run `claude` once and sign in, then tick it in CHERNOBYL. To answer requests of your terminal and VS Code sessions on the phone, also tick **When Claude Code on this PC asks for permission, ask my phone too**.

**Good to know**

- It has the most on the phone: modes, model, MCP servers, context used, saved rules and [sub-agents](Sub-agents-and-tasks).
- Rules you saved before, on the PC or the phone, still count. What they allow does not ask.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| A session of the PC cannot be continued | It was in use in the last two minutes. Wait, or continue in a copy |
| "sessions can run at once; end one first" | End a session you no longer need |
| Requests from VS Code do not arrive | [Turn the option on](Approvals#claude-code-sessions-started-on-the-pc) and add the folder |

## Codex

CHERNOBYL talks to the Codex program that comes with the Codex app or its command line version.

**Set-up:** install Codex and sign in once (`codex login status` should say "Logged in"), then tick it.

**Good to know**

- It runs without its sandbox and asks the phone instead.
- You choose the model inside the session, not on the new task page.
- There is no **End session**, no permission mode and no list of commands for Codex.
- The work uses the limits of your own plan.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| Codex is not found although it is installed | A `codex.cmd` file from npm is not enough. Install the Codex app or the program itself |
| A thread is open in the Codex app | Continue in a copy, or close it there |

## OpenCode

CHERNOBYL connects to an OpenCode server that you run. It never starts a second one. The Windows app does not list OpenCode.

**Set-up:** use the script with `-OpenCode` or `-StartOpenCode`: see [Set up with the script](Set-up-with-the-script). Or add this entry to the list of adapters in `%APPDATA%\CHERNOBYL\companion.json`:

```json
{ "id": "opencode-1", "type": "opencode", "enabled": true, "endpoint": "http://127.0.0.1:4096" }
```

**Good to know**

- On the phone, OpenCode's main agent is called **OpenCode**. Its other agents have their own name behind it, for example **OpenCode plan**.
- Its folder is the one the server was started in.
- "Always allow" lasts until OpenCode restarts.
- **End session** closes it for CHERNOBYL only. OpenCode on the PC keeps the session.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| **Offline** | Start the server: `opencode serve --port 4096 --hostname 127.0.0.1` |
| The server has a password | Set the Windows variable `OPENCODE_SERVER_PASSWORD` and restart CHERNOBYL |
| A task from a terminal does not stream | Run it through the server: `opencode run --attach http://127.0.0.1:4096 "..."` |

## Antigravity

**Set-up:** install the `agy` command line program, run `agy` once and sign in, then tick it.

**Good to know**

- You can allow once or deny. "Always" is never offered, and CHERNOBYL does not change Antigravity's settings. Rules you made there still count.
- A session cannot be copied.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| Every command it runs fails | It needs PowerShell on the Windows PATH. Restart the PC, so CHERNOBYL starts with the normal PATH |
| Nothing in its list of sessions | Run `agy` once in a terminal and check that you are signed in |

## Hermes

> Hermes asks before it edits files, but it runs most commands without asking. This is how Hermes works, and the phone cannot change it.

**Be asked every time:** run this once in a terminal on the PC, then start a new session:

```powershell
hermes config set approvals.tools.terminal ask
```

The app shows the same note when you choose Hermes for a new task:

![The new task page with Hermes chosen and two numbered markers](images/app-new-task-hermes.webp)

| # | Area | What it is for |
| --- | --- | --- |
| 1 | Hermes | The chosen agent |
| 2 | Note | The warning and the command to run |

**Set-up:** install Hermes, set it up once in a terminal, then tick it.

**Good to know**

- The first start takes about half a minute.
- You cannot write while it works.
- Its command `/yolo`, which switches questions off, is refused from the phone.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| It ran a command without asking | Run the command above, then start a new session |
| It does not start | Run `hermes acp` in a terminal. If an extra package is missing, it prints the name. Install that and try again |

## Goose

**Set-up:** install Goose, run `goose configure` in a terminal to choose the AI provider, then tick it.

**Good to know**

- By itself Goose approves everything. CHERNOBYL starts it in the mode that asks, for its own sessions only.
- The first start takes about 20 seconds.
- You cannot write while it works. Its `/mode` command is refused from the phone.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| It answers with an error about a provider or a key | Run `goose configure` again |
| It asks for the same command twice | Open the card and read the output. The first try may have failed |

## GitHub Copilot CLI

**Set-up:** install the Copilot command line program, run `copilot` once and sign in, then tick it.

**Good to know**

- It unpacks itself on its first run, so the first start takes about half a minute.
- It has no permission modes on the phone. It asks for commands and edits.
- Its commands `/allow-all`, `/yolo`, `/permissions` and `/autopilot` are refused from the phone.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| "is a shell script" | CHERNOBYL found a script and not the program. Write the full path of `copilot.exe` as `"binary"` in its entry in `companion.json` |
| It does not start the first time | Run `copilot` once in a terminal, so it can finish unpacking |

## Crush

**Set-up:** install Crush, start it once in a terminal and choose a provider and model, then tick it.

**Good to know**

- Crush does not ask for a short list of read-only commands. It also does not ask for what is in `allowed_tools` in its own settings.
- It does not report tokens.
- Its commands `yolo` and `sysadmin` are refused from the phone.

**Troubleshooting**

| What you see | What to do |
| --- | --- |
| It says no provider is configured | Start `crush` in a terminal and choose one |
| It ran something without asking | Look at `allowed_tools` in Crush's settings and take out what you want to be asked about |
| A session is called "Untitled Session" | [Rename it](Sessions#rename-a-session) |

## Add an agent by hand

The Windows app does this for you. If you use the script, it has switches for Claude Code, Codex, OpenCode and Antigravity. For the others, add an entry to the list of adapters in `%APPDATA%\CHERNOBYL\companion.json` and restart CHERNOBYL:

```json
{ "id": "goose-1", "type": "goose", "enabled": true, "workspaces": ["C:\\Projects\\my-app"] }
```

- `type` is one of `claude`, `codex`, `antigravity`, `hermes`, `goose`, `copilot`, `crush`.
- `workspaces` are the folders it may work in. Write each `\` twice.
- `"binary": "C:\\path\\to\\goose.exe"` is needed only when Windows does not find the program by its name.

## An agent is missing

1. Open a new terminal on the PC and type the agent's name. If Windows does not know it, install it again.
2. In CHERNOBYL on the PC, press **Settings** and check that it is ticked.
3. Restart CHERNOBYL: **Turn off**, then open it again. It looks for new programs when it starts.
4. On the phone, check the computer's name at the top.
5. For new tasks, check **Profile**, **Agents** on the phone.

## Next steps

- [Start a task](Start-a-task)
- [Approvals](Approvals)
