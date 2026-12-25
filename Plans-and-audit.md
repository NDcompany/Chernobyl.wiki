# Plans and audit

## The agent's plan

In a live conversation the agent's plan appears as a checklist that updates as it works: done steps are ticked, the current one is marked in progress. For OpenCode the plan is its to-do list. Sessions without a live conversation show their steps above the Output, Files and Activity tabs.

![A conversation with the request to split a billing module, the agent's collapsed reasoning and a plan of four steps with three done](images/phone-conversation-plan.png)

*A plan with three of four steps done (demo data).*

If you set a Claude Code session's permission mode to **Plan**, the agent only reads and plans; nothing changes until you approve the plan.

## Audit history on the phone

Every approval decision you make is recorded on the phone: the decision, the agent, the risk, the command and when. Open **Profile**, **Audit history**. The newest 1,000 decisions are kept, in the app's local database only.

![Audit history listing approved requests from Codex and OpenCode with their risk, command and how long ago](images/phone-audit-history.png)

*Every approval decision recorded on this device, newest first.*

## What the PC keeps

The companion keeps its own record in its journal in `%APPDATA%\CHERNOBYL`:

- every command the phone sent, with its outcome (newest 5,000), so that a repeated command returns its first result instead of running twice;
- the permission requests and their decisions (newest 5,000 events, 7 days at most);
- an audit log of starts, stops, pairings and problems (newest 1,000 entries), plus one entry for each git commit, push or pull and each terminal run.

Live conversations are not part of it: they are held in memory only. See [Privacy and security](Privacy-and-security).

## Profile and settings

The **Profile** tab leads to every settings section.

![Profile tab with Connected hosts, Agent integrations, Notification settings, Appearance, Security and device, Audit history and a Sign Out button; the sample name is blurred](images/phone-profile.png)

*Profile. The demo's sample name and email are blurred.*

| Section | What it holds |
| --- | --- |
| Your computers | Every connected computer with its addresses, **Add another computer** and **Disconnect** |
| Agent integrations | Which kinds of agent can be picked for a new task |
| Notification settings | Push notifications, approval alerts and session-finished alerts |
| Appearance | The theme (same as the phone, light or dark) and Reduce motion |
| Security & device | Whether a computer is connected and the access key is stored, and Remove the saved access key |
| Audit history | Your approval decisions |

![Agent integrations with switches for Claude Code, OpenCode, Codex, Antigravity, Browser automation, Local agent and Custom agent](images/phone-settings-integrations.png)

*Agent integrations.*

![Appearance settings: Theme monochrome light, fixed, and a Reduce motion switch that follows the system setting](images/phone-settings-appearance.png)

*Appearance (an older picture, from before the dark theme). Reduce motion follows the system unless you switch it on.*

![Connected hosts in demo mode: three simulated hosts with addresses, platform and status, and a Connect a host button](images/phone-settings-hosts-demo.png)

*Your computer in demo mode (an older picture, when it was called Connected hosts).*

![Security and device settings when not paired: This device active, Pairing not paired, Host token not stored](images/phone-settings-security-unpaired.png)

*Security & device before pairing.*
