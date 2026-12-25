# Remote access

CHERNOBYL has no cloud relay of its own. You choose how your phone reaches your PC: your home Wi-Fi, the Tor network, a private network such as Tailscale, or a tunnel you run yourself.

Security comes from pairing, not from the network. After pairing, every message between phone and PC is encrypted end to end with a key only those two hold. A router, Tor relay, VPN relay or tunnel in between sees encrypted messages, their timing and their size, but not their content.

## What protects what

- **The pairing key.** The QR code carries a 256-bit key made for that one phone. It is never sent over the network after that. Phone and PC prove to each other that they hold it, and every later message is sealed with ChaCha20-Poly1305. A replayed, altered or out-of-order message closes the connection.
- **The access token.** The token (`HOST_TOKEN`) only lets a connection in. It must be at least 32 characters, and the companion refuses to listen beyond loopback without one. Beyond loopback, a token alone cannot run anything or read any state: the paired encrypted session is required too.
- **Unless the network adds TLS**, a middleman can see the token in the connection request. That is why the token is not enough on its own.

## At home: same Wi-Fi

The [Windows app](Install-the-companion) and [the setup script](Set-up-with-the-script) both set this up for you. To do it by hand with the command-line companion:

1. Start the companion on all interfaces with a token:

   ```powershell
   .\chernobyl-companion.exe --bind 0.0.0.0 --port 8787 --token <your-token>
   ```

2. Create a pairing QR for your PC's LAN address (replace the example address with yours):

   ```powershell
   .\chernobyl-companion.exe --pair --endpoint ws://192.168.1.50:8787
   ```

   If the companion is already running, `--pair` asks it to create the offer, so you do not need to restart it.

3. On the phone, pair as described in [Pairing](Pairing).

## Away from home: the switch in the Windows app

This is the easy way. It needs no account, no router settings and no payment. It is off until you turn it on.

1. In CHERNOBYL on the PC, open **Settings** and turn on **Use it away from home**. Press **Save**.
2. Press **Connect a phone** and scan the new code. A phone you connected before does not know the new way until it scans again.

Your phone still tries your home network first. When nothing nearer answers, it finds your PC over the Tor network. The first connection can take up to half a minute. It does not work on networks that block Tor.

### The direct connection

From version 0.4.0 phone and PC use Tor only to find each other, and then try to talk directly. In our tests a message took about 40 ms that way, instead of 350 to 750 ms over Tor. There is nothing to set up, but both sides need 0.4.0.

- The first time takes up to a minute. After that it takes a few seconds, until CHERNOBYL on the PC restarts.
- Some mobile networks don't allow a direct connection. Then everything stays on Tor and only takes longer.
- When you change from Wi-Fi to mobile data, the app connects over Tor again and looks for a new direct way.

For this, phone and PC each ask a public server for their own internet address: Cloudflare's, and Google's if Cloudflare's doesn't answer. No server of ours is involved. See [Privacy and security](Privacy-and-security#the-direct-connection).

### Who can see what

The Tor relays pass on encrypted data and cannot read it. The first relay sees your internet address and that you use Tor. Your internet provider can see that you use Tor too, and some countries restrict that.

## Away from home: ngrok in the Windows app

You need your own free ngrok account for this.

1. Sign up at ngrok.com, install the ngrok program on your PC and sign in to it.
2. In CHERNOBYL on the PC, open **Settings**, then **I have my own ngrok address**, and enter the address ngrok gave you, such as `my-name.ngrok-free.app`. Press **Save**.
3. **Away from home** in the CHERNOBYL window should now say "Working".
4. Press **Connect a phone** and scan the new code. The code now holds both addresses. A phone you connected before does not know the new one until it scans again.

CHERNOBYL starts ngrok for you and keeps it running. ngrok sees encrypted messages, not their content.

The sections below are for the command-line companion.

## Away from home: Tailscale

Tailscale lets your phone reach the PC from any network without opening ports on your router.

1. Install Tailscale on the PC and the phone and sign in to both. Note the PC's tailnet address (`100.x.y.z`) or its MagicDNS name.
2. Start the companion on that address (or `0.0.0.0`) with a token:

   ```powershell
   .\chernobyl-companion.exe --bind 100.x.y.z --port 8787 --token <your-token>
   ```

3. Create the pairing QR for the tailnet address:

   ```powershell
   .\chernobyl-companion.exe --pair --endpoint ws://100.x.y.z:8787
   # or with MagicDNS:
   .\chernobyl-companion.exe --pair --endpoint ws://my-desktop.tailnet-name.ts.net:8787
   ```

## Away from home: a tunnel (Cloudflare Tunnel, ngrok, Caddy, Nginx)

A tunnel or reverse proxy gives you a public `wss://` address that forwards to the companion on loopback.

1. Point the tunnel at `ws://127.0.0.1:8787` (for ngrok, `http://127.0.0.1:8787`).
2. Start the companion on loopback with a token and `--require-e2e`:

   ```powershell
   .\chernobyl-companion.exe --bind 127.0.0.1 --port 8787 --token <your-token> --require-e2e
   ```

3. Create the pairing QR with the public address:

   ```powershell
   .\chernobyl-companion.exe --pair --endpoint wss://agents.example.com
   ```

**Always use `--require-e2e` behind a tunnel.** The tunnel connects to the companion from loopback, and without the flag the companion treats loopback connections as local. With it (or `"server": {"requireE2e": true}` in `companion.json`), every command and every state snapshot needs the paired encrypted session, as on a LAN bind. The companion also treats a connection that carries proxy headers (such as `X-Forwarded-For` or ngrok's own headers) as remote, but a proxy that strips those headers gets none of that protection, so keep the flag.

### The setup script can do this for you

- `-TunnelUrl wss://host` adds your tunnel as a second address in the QR, turns on `requireE2e`, and checks that the tunnel reaches the companion.
- `-NgrokDomain <name>.ngrok-free.dev` runs `ngrok http <port> --url <domain>` hidden, now and at every login, and sets `-TunnelUrl` for you. Run `ngrok config add-authtoken` once yourself first; the script never handles your ngrok token. Use `-Ngrok <path>` if `ngrok.exe` is not at `C:\ngrok\ngrok.exe`.

See [Set up with the script](Set-up-with-the-script).

## More than one address in one QR

`--endpoint` can be repeated. The phone tries the addresses in the order you give them, so put the home address first:

```powershell
.\chernobyl-companion.exe --pair --endpoint ws://192.168.1.50:8787 --endpoint ws://100.x.y.z:8787
```

If the first address cannot be reached (you left home), the phone moves on to the next. Once it has connected, it starts from the first address again next time.

If the addresses make the payload too long for a terminal QR code, the companion prints the `payload: {...}` line and you paste that into the app instead of scanning.

## Hardening checklist

- Always set a token of at least 32 characters for anything beyond loopback.
- Limit the firewall rule for port 8787 to your private network or your Tailscale interface. The setup script adds a rule for Private networks only. The diagnostics port (9487) only ever listens on `127.0.0.1`.
- Browsers cannot connect: a WebSocket request that carries a browser `Origin` header is refused.
- Revoke a lost phone at once: see [Pairing](Pairing#remove-a-phone).

## Reconnecting or not allowed

The app shows two different states when it loses the companion.

| State | What the app does | Usual causes |
| --- | --- | --- |
| **Reconnecting** | Retries on its own, working through the addresses in the QR. Commands you sent wait and are sent again once it reconnects. | A Wi-Fi drop, switching networks, the companion restarting, or missed heartbeats. |
| **Not allowed** | Stops trying until you act. | Wrong or missing token, a revoked phone, an expired or already used pairing, a version mismatch. |

What to do for each reason is in [Troubleshooting](Troubleshooting).
