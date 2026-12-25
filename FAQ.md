# FAQ

## The basics

### What does CHERNOBYL cost?

Nothing. It is free software under the [GNU General Public License v3.0](https://github.com/NDcompany/Chernobyl/blob/main/LICENSE). The agents use your own accounts, and their limits and prices apply.

### Do I need an account?

No. There is no CHERNOBYL account or sign-in. You scan one code on your PC.

### Which agents does it work with?

Claude Code, Codex, OpenCode, Antigravity, Hermes, Goose, GitHub Copilot CLI and Crush. They differ in what they ask you and what they can do from the phone: see [Agents](Agents#compare-the-agents). OpenCode needs [the script](Set-up-with-the-script). CHERNOBYL is an independent project and not affiliated with the makers of these agents.

### Does it work with OpenClaw?

No.

### Which devices does it run on?

Phones with Android 7.0 or later, and Android 4.4 tablets with [their own app](Android-4.4-tablet-client). The PC side runs on Windows 10 and 11, 64-bit. There is no version for iPhone, Mac or Linux.

### Is it on Google Play?

No, and not on F-Droid or IzzyOnDroid. Download it from [GitHub](https://github.com/NDcompany/Chernobyl/releases/latest) and use [Obtainium](Updates-with-Obtainium) for updates.

### Can I see the app before I set up my PC?

Yes. Tap **Try the demo** on the welcome screen: [Using demo mode](Using-demo-mode).

### Who makes it?

[N&D Co.](https://ndcompany.in) Read more on the [project page](https://ndcompany.in/open-source/chernobyl). You can help: the code is on [GitHub](https://github.com/NDcompany/Chernobyl).

## Using it

### Must my PC be on?

Yes. The agents run there. In the Windows app you can keep the PC awake while CHERNOBYL is on.

### Can I use it away from home?

Yes. Turn on **Use it away from home** on the PC and scan a new code. See [Remote access](Remote-access).

### Can I use several phones or several computers?

Yes, both. See [Several phones and computers](Several-phones-and-computers).

### Can I see sessions I started at the PC?

Yes, for the folders you added. How far you can go on with them depends on the agent: [Sessions](Sessions#sessions-you-started-on-the-pc).

### Can I edit files on the phone?

No. You can read them and review, commit and push changes. Ask an agent to edit.

### Can I send pictures from my gallery?

No. You can take a photo with the camera: [Attach a photo](Voice-typing-and-photos#attach-a-photo).

### Is there a dark theme?

Yes: **Profile**, **Appearance**. The CHERNOBYL window on the PC changes with it.

### Why does an agent not ask me?

Each agent decides what it asks about. Hermes runs most commands without asking unless you [change one setting](Agents#hermes). See also [Approvals](Approvals#troubleshooting).

## Safety

### Does my code go through a CHERNOBYL server?

No. There is none. Data moves between your phone and your PC, encrypted from end to end. The agents send your prompts to their own providers, as they do at the desk.

### What happens if I lose my phone?

On the PC, open CHERNOBYL and press **Remove** next to the phone. It is shut out at once. See [Pairing](Pairing#remove-a-phone).

### Can someone with my access token run commands?

Not from outside the PC. They also need the key that only your phone has. If you run your own tunnel, start the companion with `--require-e2e`: see [Remote access](Remote-access#away-from-home-a-tunnel-cloudflare-tunnel-ngrok-caddy-nginx).

### Can the phone switch off an agent's questions?

Only with **Allow everything**, for one session, after you confirm. The agents' own modes that never ask are not offered. The [terminal](Terminal) is a separate case: it never asks, and it is off until you turn it on at the PC.

### Why does Windows warn me about the file?

It is not code-signed. [Check its checksum](Checking-downloads) before you run it.

### Has it been tested on real phones?

Most tests run on an Android 15 emulator. The app is in daily use on one real phone. Other phones, and version 0.5.0 of the tablet app on a real Android 4.4 tablet, have not been confirmed. No independent security check has been done.
