# Using demo mode

Demo mode shows the whole app with sample data and no PC, so you can look around before you set up your PC. Nothing runs on any machine: there are no real agents, no shell and no sign-in check.

Every screen in demo mode carries a black **Simulation** badge at the top, and every sample host, agent, session and approval is marked **Simulated**, so demo data is never mistaken for a real agent.

## Start the demo

On the welcome screen, tap **Try the demo**.

![CHERNOBYL Home in demo mode with a Simulation badge, 2 hosts online, and overview cards for connected hosts, active agents, running sessions and pending approvals](images/phone-demo-home.png)

*Home in demo mode. The Simulation badge stays at the top of every screen.*

![Lower part of the demo Home screen with pending actions marked Simulated and a Recent activity list](images/phone-demo-home-pending.png)

*Further down: pending approvals and recent activity.*

## What you can try

- Browse hosts, agents and sessions.
- Open a session and follow its conversation, plan and tool cards.
- Approve or reject the sample requests. Demo requests expire after 2 minutes, so some may already show as expired or decided.
- Start a new task with a sample agent.

![New task screen in demo mode with Claude Code selected, a task title, first message, workspace choice and a note that sessions are simulated](images/phone-new-task-demo.png)

*A new task in demo mode. Nothing is executed on any machine.*

- Open every settings section, including the audit history of the decisions you made.

## The companion's own demo data

The companion can serve demo data too. Its default settings (when you start the command-line companion without the setup script) include a demo adapter, and a paired phone then shows those sample hosts, agents and sessions marked **Simulated**, with a note at the top of the tablet client's Home. The Windows app and the setup script turn that adapter off. Demo data is also hidden while a real agent is attached, so it never sits beside live sessions.

![Home on a phone paired with a companion that serves its demo data: Simulation badge, 2 hosts online, 3 running sessions, 2 pending approvals](images/phone-companion-demo-home.png)

*A paired phone showing the companion's demo adapter.*

![Sessions list from the companion's demo adapter with simulated sessions marked Running and Waiting](images/phone-companion-demo-sessions.png)

*Its sample sessions, each marked Simulated.*

## Leave demo mode

- To connect your PC, open **Profile**, **Your computer**, **Connect your computer**, or **Sign Out** and choose **Connect your computer** on the welcome screen. See [Pairing](Pairing).
- **Sign Out** only returns you to the welcome screen. It does not cancel anything the PC is doing.

![A confirmation dialog: Sign out of this device? with a note that in-flight commands are not cancelled by signing out, and Sign Out and Cancel buttons](images/phone-sign-out.png)

*Signing out asks first. The host keeps enforcing what is already running.*

The demo profile shows a sample name and email, blurred in the screenshots here. It is placeholder text: there are no accounts.
