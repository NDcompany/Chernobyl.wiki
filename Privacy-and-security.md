# Privacy and security

CHERNOBYL is local-only. There is no CHERNOBYL cloud, account, relay, hosted database, analytics, crash reporting or telemetry. Data moves only between your PC and your paired phone, over a connection that is end-to-end encrypted after pairing. Away from home it goes directly between the two, or through a service you switched on yourself, such as the Tor network or ngrok, which carries it but cannot read it. See [Remote access](Remote-access). Nothing is sent to N&D Co., because there is no server to send it to.

The agents you connect still send your prompts to their own providers under those providers' terms, as they do when you use them at the desk: Anthropic for Claude Code, OpenAI for Codex, Google for Antigravity, GitHub for Copilot, and the provider you chose in OpenCode, Hermes, Goose or Crush. Each agent keeps its own data under its own policy.

The full list of what is stored, where and for how long is in the repository's [privacy document](https://github.com/NDcompany/Chernobyl/blob/main/docs/PRIVACY.md).

## How the connection is protected

- **Pairing.** The QR code carries a 256-bit key made for one phone. It works once and expires after 5 minutes. On the PC the key is stored protected by Windows (DPAPI), never in plain text.
- **Handshake.** Phone and PC prove to each other that they hold the key, using fresh random values each time, so a recorded handshake cannot be replayed.
- **Key rotation.** The first connection replaces the QR's key with a new one, so the QR code cannot be used again after your phone has paired.
- **Every message sealed.** After the handshake every message is encrypted with ChaCha20-Poly1305 and numbered. A replayed, altered or out-of-order message closes the connection.
- **Token.** Beyond loopback the companion needs an access token of at least 32 characters, and a token alone cannot run commands or read state without the paired session.
- **No browsers.** Connections from a web page are refused.

The companion's own socket is plain `ws://`; the security is in the encrypted session, not in TLS. Someone in the middle sees encrypted messages only.

There is no forward secrecy yet: the session uses the shared key and fresh random values, not a key exchange.

## The direct connection

This is part of **Use it away from home**, which is off until you turn it on. Phone and PC meet over Tor and then try to talk directly. For that, each asks a public server for its own internet address: Cloudflare (`stun.cloudflare.com`), and Google (`stun.l.google.com`) only when Cloudflare doesn't answer.

- That server sees the internet address and the time. It is not told what for or who you connect with, and gets none of your data. Cloudflare's and Google's own privacy policies apply.
- Your internet providers can see that your phone and your PC talk to each other, not what they say.
- The PC tells its address only to a phone that is paired.

## What the PC stores

Everything lives in `%APPDATA%\CHERNOBYL` (or `CHERNOBYL_HOME`).

| Data | Kept |
| --- | --- |
| Settings (`companion.json`) | Until you change or delete it |
| Your name, a small copy of your picture and your theme (`profile.json`) | Until you change them on the phone or delete the file |
| The names you gave to sessions (`titles-<agent>.json`) | The newest 500 |
| Control key (`control.key`), used by `--pair` and `--revoke` to talk to the running companion, in plain text | Until you delete it; recreated at the next start |
| Commands from the phone, including the prompts you send and deny reasons | Newest 5,000 |
| Events sent to the phone, and approvals | Newest 5,000, and no older than 7 days |
| Pairing offers | 5 minutes |
| Paired phones, their names and their keys (protected by Windows) | Until revoked and removed |
| Audit log (start, stop, pairing, problems) | Newest 1,000 entries |

What the PC does **not** store: the access token (it is an environment variable), your agents' conversation history (that stays in each agent's own files), or file contents.

Live conversations are held in memory only, cleaned of known secret formats such as API keys, cut to a size limit, and dropped an hour after a session ends. They are never written to the journal.

Photos you attach to a prompt go through the encrypted connection to the agent on your PC, which sends them to its provider like any image you paste in. The companion keeps only how many images a prompt had.

If you set an OpenCode password in `companion.json` it is stored in plain text. The setup script avoids this: it writes the name of an environment variable instead.

## What the phone stores

| Data | Where | Kept |
| --- | --- | --- |
| The pairing (host id, addresses, device id, key) and the optional token | Android Keystore | Until you unpair |
| App settings | App database | Until you uninstall or clear data |
| Your approval decisions (command, decision, risk, time) | App database | Newest 1,000 |
| Live sessions, conversations, files and diffs | Memory | Not saved |
| Your last 20 terminal command lines per workspace | App storage | Until you clear data |

Notifications are created by the app on the phone. There is no push service, so notification content never leaves the device.

## Your name and your picture

What you type under **You and this phone** goes to your own computers and to your other phones, and nowhere else. See [Your name and phone name](Your-name-and-phone-name).

## The microphone

The microphone button uses your phone's own speech service, which on most phones is Google's. If your language is installed on the phone, the sound stays on it. If not, that service may send the sound to its servers. The app says so and asks before the first use. CHERNOBYL keeps no sound, and the words go to your computer only when you tap **Send**. The Android 4.4 app uses the tablet's own speech screen in the same way.

## Accounts and limits

**Profile, Accounts and limits** shows which account each agent is signed in to, the plan and how much of each limit is left. Your computer asks the agent's own program for this. It opens no login file, stores nothing about the account, and sends the answer only to your paired phone.

## Achievements

Points, achievements and ranks are counted on the phone and stay there.

## Files and git

Folder listings, file content, git status and diffs are read only when the phone opens them, sent only to that phone and never written to the journal. File content and diffs are cleaned of known secret formats, and every value in a `.env` file is masked.

The git commands you run (stage, unstage, commit with its message, push, pull) are recorded like any command, and commits, pushes and pulls add an audit entry.

## The terminal

The terminal is off unless you turn it on. When it is on, the command line you run is recorded (cleaned of known secret formats) and its output goes only to the phone that started it, up to 1 MiB, and is never stored on the PC.

## Delete your data

- **Remove a phone from the PC:** press **Remove** next to it in CHERNOBYL, or run `chernobyl-companion --revoke <device-id>` if you use the script. See [Pairing](Pairing#remove-a-phone).
- **Disconnect on the phone:** Profile, Your computers, **Disconnect** next to the computer. This deletes its pairing key and token from the phone. Other computers stay connected.
- **Erase everything on the PC:** stop the companion, run `--uninstall-autostart`, and delete the CHERNOBYL folder.
- **Erase everything on the phone:** uninstall the app or clear its storage.

## Known limits

- Most testing is done on emulators, and the app is in use on one real phone. Battery settings of other phone makers, the direct connection on mobile networks and version 0.5.0 of the Android 4.4 app on a real tablet are not yet confirmed.
- Which actions an agent asks about is the agent's own decision. Hermes runs most commands without asking unless you [change one setting](Agents#hermes).
- No independent security assessment has been done. Automated tests and our own review are not a substitute for one.
- The Windows companion is not code-signed. [Check its checksum](Checking-downloads) before you run it.
- The Android app includes Google's ML Kit barcode scanner, which the camera library uses to read the QR code, and Google Play services libraries that the notifications library brings in.

## Common questions about safety

| Worry | Answer |
| --- | --- |
| I lost my phone | On the PC, open CHERNOBYL and press **Remove** next to it. Do this on every PC it was connected to |
| Somebody saw my pairing code | A used or expired code is worthless. If it was fresh, look at **Your phones** on the PC and remove any phone you do not know |
| Somebody saw my access token | Run the setup script with `-NewToken`, or see [Set up with the script](Set-up-with-the-script#setup-switches). A token alone cannot run commands |
| Someone else uses my phone | They can answer requests while the phone is unlocked. Use a screen lock |
| I want to report a security problem | Read the [security policy](https://github.com/NDcompany/Chernobyl/security/policy) and do not post details in a public issue |

## Next steps

- [Pairing: remove a phone](Pairing#remove-a-phone)
- [Remote access](Remote-access)
