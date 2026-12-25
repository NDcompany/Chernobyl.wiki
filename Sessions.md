# Sessions

A session is one agent working on one task in one folder on your PC. From the phone you can follow it as it runs, send the next instruction, stop it, and start new ones.

## Home, agents and sessions

**Home** shows what waits for you, your newest sessions, how much of each agent's limits is left and recent activity. The name of your computer is at the top. The search box at the top finds agents and sessions.

![CHERNOBYL Home on a paired phone: 1 host online, one active agent, no running sessions and no pending approvals](images/phone-paired-home.png)

*Home on a phone paired with a PC running Claude Code.*

**Agents** lists every agent with its host, status and number of sessions. Tap an agent to see its details, capabilities, workspaces, sessions and recent activity, and to start a session.

![Agents list in demo mode with Claude Code, OpenCode, Codex, Browser Agent and Local Agent, each with its computer and a status badge](images/phone-agents.png)

*The agents list (demo data).*

![Claude Code agent screen in demo mode: type, host, status and active sessions, then capabilities such as read and edit files, shell commands and plan mode](images/phone-agent-detail.png)

*An agent's details and capabilities (demo data).*

![Claude Code agent screen on a paired phone: type, host, status, active sessions, a Start Session button and the demo-app workspace with Files, Changes and Terminal buttons](images/phone-agent-live.png)

*A real Claude Code agent and its allow-listed workspace.*

![Lower part of the Claude Code agent screen: Start Session, the demo-app workspace with Files, Changes and Terminal, no sessions yet and no recent activity](images/phone-agent-workspace.png)

*Each workspace has Files, Changes and, when turned on, Terminal.*

**Sessions** lists every session. Filter by **All**, **Running**, **Waiting** or **Completed**, or search.

![Sessions list in demo mode with filters, a New task button and sessions marked Needs you and Live](images/phone-sessions.png)

*The sessions list (demo data).*

## Several computers

From version 0.4.0 one phone can stay connected to several computers. To add one, open **Profile**, **Your computers**, **Add another computer** and scan its code.

- One computer is on screen at a time. Its name is at the top of Home, Sessions, Agents and Approvals. Tap the name to change to another one.
- Everything you see and do belongs to that computer: its sessions, its agents, a new task, an answer to a request.
- The other computers stay connected. Their notifications say which computer they come from and open the app on it. A card on Home and Approvals tells you when another computer waits for you.

Each connected computer uses a little more battery. **Disconnect** next to a computer takes only that one away.

## Start a new task

1. Tap **New task** on the Sessions or Agents screen, or **Start Session** on an agent.
2. Pick the agent.
3. Write the first message. It is sent to the agent as soon as the session starts. The name is optional.
4. For a live agent, pick the workspace (one of the folders you allow-listed on the PC) and, where offered, the model.
5. Tap **Start session**.

![New task screen for a live Claude Code agent with task title, first message, the demo-app workspace selected and a model picker with Default, Sonnet, Opus and Haiku](images/phone-new-task-live.png)

*A new Claude Code task. Claude Code starts only in folders allow-listed on your PC.*

## Follow a live conversation

For Claude Code, Codex, OpenCode and Antigravity sessions, the session screen is a live conversation: the agent's text as it streams, its reasoning (shown as "Thought", collapsed), tool cards with their input, output and diffs, and the agent's plan.

![A Claude Code conversation: the request, collapsed reasoning, and a plan with three steps done and the billing tests in progress](images/phone-conversation-plan.png)

*The agent's plan and reasoning as it works (demo data).*

The session has one row at the top. The three dots open its menu, with **Files**, **Changes** and the session's settings. What you find there depends on the agent:

- **MCP** shows how many MCP servers are connected. Tap it to see them, sign in, or reconnect one. Adding or removing servers stays on the PC.
- **Permission mode** switches between **Ask before edits**, **Accept edits** (file edits apply without asking; commands still ask) and **Plan** (read and plan only until you approve the plan). Modes that bypass permissions are never offered.
- **Allow everything** stops the approval requests for this session. See [Approvals](Approvals#stop-asking-in-one-session).
- **Sub-agents and tasks** shows who works for a Claude Code session. See [Sub-agents and tasks](#sub-agents-and-tasks).
- **Model**, **context** use, **rename** and **End session**, where the agent supports them.

![A bottom sheet titled Permission mode with Ask before edits, Accept edits and Plan, each with a one-line description](images/phone-permission-mode.png)

*Permission modes for a Claude Code session.*

![A bottom sheet titled MCP servers listing one server, github, as Connected, with a note that adding or removing servers stays on the PC](images/phone-mcp-servers.png)

*MCP server status.*

### Send, stop and end

- Type in the message box and tap **Send**. The box is one line and grows as you write, up to five lines. A message sent while the agent is working joins the current turn (or, for OpenCode, runs as its own turn afterwards).
- Tap the microphone to say the message instead of typing it. The words appear in the box and nothing is sent until you tap **Send**. See [Privacy and security](Privacy-and-security#the-microphone).
- You can attach photos from the camera and run the agent's slash commands, where the agent supports them.
- **Stop** interrupts the current turn. The session stays open for your next message.
- **End session** ends it (asks first). Not every agent can be ended from the phone.

### Sub-agents and tasks

From version 0.4.0 the menu of a Claude Code session has **Sub-agents and tasks**. It shows:

- the sub-agents: what each one does, how long it has been working and how it ended. Tap one to read its conversation;
- commands running in the background, and messages planned for later;
- the hooks and commands the session has. Of a hook you see only the name of its program, because the full command can hold a password.

This is for looking only. You can't stop a sub-agent or write to it from the phone. It works for sessions started on the phone and at the computer. Codex, OpenCode and Antigravity don't show this yet.

### Sessions started on the PC

With Claude Code workspaces configured, the phone also lists the newest Claude Code sessions in those folders, including ones you started in a terminal or VS Code. A session that is running on the PC right now shows **Live** and streams as it runs. Your message goes into that same session: if the PC is still working, it waits until the turn ends, and the phone shows it as waiting. The open window on the PC does not show what you wrote from the phone, but Claude is told about it with your next message there. For a session of another agent that is open on the PC, the phone offers to continue in a copy instead. Codex threads in your workspaces, including the Codex app's, are listed the same way, and Antigravity's history comes from agy's own list.

To answer the permission prompts of terminal and VS Code sessions from the phone as well, see [Approvals](Approvals#approvals-for-claude-code-sessions-started-on-the-pc).

## Sessions without a live conversation

Other sessions show **Output**, **Files** and **Activity** tabs, a progress bar with the agent's steps, the last prompt, a message box and **Stop**.

![A running Codex session with a progress bar at 45 percent, three steps, Output, Files and Activity tabs, test output and a Stop button](images/phone-session-running.png)

*A running session (demo data).*

![The Files tab of a session listing one changed test file with lines added and removed](images/phone-session-files-tab.png)

*Files the session changed.*

![The Activity tab of a session with two events, an expired network request and a resumed test suite](images/phone-session-activity-tab.png)

*The session's activity.*

## Files and changes

From an agent's workspace (the agent screen, or the Files and Changes chips on a live conversation) you can browse the allow-listed folder and review its git changes. The phone never edits files.

![The demo-app folder on the phone: a Changes button and the src and test folders and four files with sizes and times](images/phone-files.png)

*Browsing a workspace, read-only.*

![A file viewer showing invoice.js](images/phone-file-view.png)

*A text file opened on the phone.*

![The .env file opened on the phone with a warning that every value is hidden and the value replaced by a redacted marker](images/phone-file-env-masked.png)

*Every value in a `.env` file is masked before it leaves the PC. Content is also cleaned of known secret formats.*

The **Changes** screen shows the branch, the changed files and their diffs. You can stage and unstage, commit with a message, pull and push:

- **Pull** is fast-forward only from the branch's upstream. It never creates a merge commit or rebases.
- **Push** sends the current branch to its upstream, never forced.
- Both ask you to confirm. Pushes rely on a git credential helper or SSH key that already works on the PC without asking, because the companion never opens a prompt.
- Git actions need the workspace to be the repository's root folder.

![Changes screen for demo-app: branch main with no upstream, one modified file with a Stage button, a commit message box, and disabled Pull and Push buttons](images/phone-changes.png)

*Changes waiting to be staged.*

![The diff of src/invoice.js expanded on the Changes screen, with four lines added](images/phone-changes-diff.png)

*Tap a file to see its diff.*

## Terminal

The terminal is **off by default**. It appears only if you turned it on on the PC (`-EnableTerminal` in the setup script, or `"terminal": {"enabled": true}` in `companion.json`).

It runs one command line at a time in the workspace through the PC's shell (`cmd.exe`), **without the agents' approval prompts**. A run lasts two minutes at most, **Stop** ends it, the output is limited to 1 MiB and cleaned of known secret formats, and every run is logged on the PC. The phone keeps your last 20 command lines per workspace.

![Terminal screen for demo-app with a warning that commands run on the PC without approval prompts, a command box and a Run button](images/phone-terminal.png)

*The terminal warns that commands run without approval prompts.*

![The terminal after running git log --oneline, showing one commit, exit code 0 and the command under Recent](images/phone-terminal-run.png)

*A finished command with its output and exit code.*

Only turn the terminal on if you accept that anyone holding your paired phone can run any command in those folders.
