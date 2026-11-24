# FAQ

## What does CHERNOBYL cost?

Nothing. It is free software under the [GNU General Public License v3.0](https://github.com/NDcompany/Chernobyl/blob/main/LICENSE). The agents themselves use your own accounts with their providers, for example your ChatGPT plan's limits for Codex.

## Do I need an account?

No. There is no CHERNOBYL account, server or sign-in. Your phone pairs straight with the companion on your PC by QR code.

## Which agents does it work with?

Claude Code, Codex, OpenCode and Google Antigravity, on Windows. Ollama can be attached as a model runtime but is not an agent. CHERNOBYL is an independent project, not made by or affiliated with Anthropic, OpenAI or Google.

## Which devices does it run on?

Android 7.0 or later for the phone app, and a separate client for Android 4.4 tablets. The companion runs on Windows (64-bit).

## Is it on Google Play?

No, and not on F-Droid or IzzyOnDroid either. Download it from [GitHub Releases](https://github.com/NDcompany/Chernobyl/releases/latest), and use [Obtainium](Updates-with-Obtainium) for updates.

## Does my code or my prompts go through a CHERNOBYL server?

No. Data moves only between your phone and your PC, encrypted end to end after pairing. The agents still send your prompts to their own providers, as they do at the desk.

## Can I use it away from home?

Yes, through Tailscale or a tunnel you run yourself, such as Cloudflare Tunnel or ngrok. See [Remote access](Remote-access).

## Can someone who steals my token run commands?

Not beyond loopback: commands also need the paired encrypted session, which only your phone holds. Behind a tunnel, start the companion with `--require-e2e` so the same applies there.

## What happens if I lose my phone?

Revoke it on the PC: `chernobyl-companion --revoke <device-id>` (list devices with `--devices`). Its connection closes at once and it is refused from then on. See [Pairing](Pairing#revoke-a-phone).

## Can the phone bypass an agent's permissions?

No. Modes that bypass permissions are never reachable from the phone, and the PC checks every decision before the agent continues. The opt-in terminal is the exception you choose: it runs commands without approval prompts, and it is off unless you turn it on.

## Why is the companion flagged by Windows?

It is not code-signed yet. Each release publishes SHA-256 checksums so you can check that the file is the one published. See [Checking downloads](Checking-downloads).

## Has it been tested on real phones?

Not yet. The release app has been checked on an Android 15 emulator against a real companion (pairing, reconnecting after restarts, losing the network, running in the background and revoking a phone). Camera scanning and phone makers' battery settings still need a physical phone. No independent security assessment has been done.

## Can I see the app before setting up my PC?

Yes. Tap **Explore the demo (Simulation)** on the welcome screen. See [Using demo mode](Using-demo-mode).

## Is there a dark theme?

No. The phone app has one theme, monochrome and light.

## Who makes it?

CHERNOBYL is made by [N&D Co.](https://ndcompany.in). Its founder, Nakshatra Ranjan Saha, designed and built it. Read more on the [project page](https://ndcompany.in/open-source/chernobyl).
