# FAQ

## What does CHERNOBYL cost?

Nothing. It is free software under the [GNU General Public License v3.0](https://github.com/NDcompany/Chernobyl/blob/main/LICENSE). The agents themselves use your own accounts with their providers, for example your ChatGPT plan's limits for Codex.

## Do I need an account?

No. There is no CHERNOBYL account, server or sign-in. Your phone connects straight to your PC after you scan one code.

## Which agents does it work with?

Claude Code, Codex and Google Antigravity with the Windows app, and OpenCode too if you [set up with the script](Set-up-with-the-script). Ollama can be attached as a model runtime but is not an agent. CHERNOBYL is an independent project, not made by or affiliated with Anthropic, OpenAI or Google.

## Which devices does it run on?

Android 7.0 or later for the phone app, and a separate client for Android 4.4 tablets. The PC side runs on Windows 10 and 11 (64-bit).

## Is it on Google Play?

No, and not on F-Droid or IzzyOnDroid either. Download it from [GitHub Releases](https://github.com/NDcompany/Chernobyl/releases/latest), and use [Obtainium](Updates-with-Obtainium) for updates.

## Does my code or my prompts go through a CHERNOBYL server?

No. Data moves only between your phone and your PC, encrypted end to end after pairing. The agents still send your prompts to their own providers, as they do at the desk.

## Can I use it away from home?

Yes. Turn on **Use it away from home** in the Windows app and scan a new code. It needs no account. Phone and PC find each other over the Tor network and then talk directly when your networks allow it. When they don't, it stays on Tor and is slower.

Both sides need version 0.4.0 for the direct connection. Your own ngrok address, Tailscale or another tunnel works too. See [Remote access](Remote-access).

## Can I use it with more than one computer?

Yes, from version 0.4.0. See [Several computers](Sessions#several-computers).

## Can someone who steals my token run commands?

Not beyond loopback: commands also need the paired encrypted session, which only your phone holds. The Windows app applies the same rule behind a tunnel. If you start the companion yourself, add `--require-e2e`.

## What happens if I lose my phone?

Open CHERNOBYL on the PC and press **Remove** next to the phone. Its connection closes at once and it is refused from then on. See [Pairing](Pairing#remove-a-phone).

## Can the phone bypass an agent's permissions?

No. Modes that bypass permissions are never reachable from the phone, and the PC checks every decision before the agent continues. The opt-in terminal is the exception you choose: it runs commands without approval prompts, and it is off unless you turn it on.

## Why does Windows warn me about the file?

It is not code-signed yet. Each release publishes SHA-256 checksums so you can check that the file is the one published. See [Checking downloads](Checking-downloads).

## Has it been tested on real phones?

Not yet. The release app has been checked on an Android 15 emulator against a real companion (pairing, reconnecting after restarts, losing the network, running in the background and revoking a phone). Camera scanning and phone makers' battery settings still need a physical phone. No independent security assessment has been done.

## Can I see the app before setting up my PC?

Yes. Tap **Try the demo** on the welcome screen. See [Using demo mode](Using-demo-mode).

## Is there a dark theme?

Yes. Choose **Same as the phone**, **Light** or **Dark** under **Profile**, **Appearance**. The Windows app follows the phone from version 0.4.0.

## Who makes it?

CHERNOBYL is made by [N&D Co.](https://ndcompany.in). Its founder, Nakshatra Ranjan Saha, designed and built it. Read more on the [project page](https://ndcompany.in/open-source/chernobyl).
