# Remote access

Use CHERNOBYL when you are not on your home Wi-Fi. There is no CHERNOBYL server in the middle. You choose the way your phone reaches your PC.

| Way | What you need | For whom |
| --- | --- | --- |
| [Same Wi-Fi](#at-home-same-wi-fi) | Nothing. It works after pairing | Everyone, at home |
| [The switch in the Windows app](#away-from-home-the-switch-in-the-windows-app) | One switch, then a new code | Most people |
| [Your own ngrok address](#away-from-home-ngrok-in-the-windows-app) | A free ngrok account | Networks that block Tor |
| [Tailscale](#away-from-home-tailscale) | Tailscale on both devices | People who use it already |
| [Your own tunnel](#away-from-home-a-tunnel-cloudflare-tunnel-ngrok-caddy-nginx) | A tunnel or a server | People who run one |

Every message between phone and PC is encrypted from end to end with a key that only those two have. A router, relay or tunnel in between sees that messages pass, when and how large they are. It cannot read them.

## Away from home: the switch in the Windows app

It needs no account, no router settings and no payment. It is off until you turn it on.

1. On the PC, open CHERNOBYL and press **Settings**.
2. Turn on **Use it away from home...** and press **Save**.
3. Press **Connect a phone** and scan the new code. A phone you connected before does not know the new way until it scans again.
4. Turn off Wi-Fi on the phone and open the app, to see that it works.

The phone always tries your home network first. When nothing nearer answers, it finds your PC over the Tor network. The first connection can take up to half a minute. It does not work on networks that block Tor.

### The direct connection

Phone and PC use Tor only to find each other, and then try to talk directly. A message then arrives faster than over Tor. There is nothing to set up. Both sides need version 0.4.0 or newer.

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

## At home: same Wi-Fi

The [Windows app](Install-the-companion) and [the setup script](Set-up-with-the-script) set this up for you. There is nothing to do after [pairing](Pairing). To do it by hand with the command-line companion:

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

The next sections are for the command-line companion, for people who set up their own network.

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

## What protects what

- **The pairing key.** The QR code carries a 256-bit key made for that one phone. It is never sent over the network after that. Phone and PC prove to each other that they hold it, and every later message is sealed with ChaCha20-Poly1305. A replayed, altered or out-of-order message closes the connection.
- **The access token.** The token (`HOST_TOKEN`) only lets a connection in. It must be at least 32 characters, and the companion refuses to listen beyond loopback without one. Beyond loopback, a token alone cannot run anything or read any state: the paired encrypted session is required too.
- **Unless the network adds TLS**, a middleman can see the token in the connection request. That is why the token is not enough on its own.

## Troubleshooting

| What you see | Why | What to do |
| --- | --- | --- |
| It works at home, not outside | The phone does not know the outside way | Turn the switch on, press **Save**, and scan a new code |
| **Away from home** says "Not working right now" | The Tor network or ngrok cannot be reached from the PC | Wait a minute. With ngrok, check that it is signed in and the address is yours |
| "The connection from anywhere is still starting. Wait a minute and press New code." | The PC is still connecting | Wait, then press **New code** |
| Connecting takes long | The first connection over Tor can take half a minute | Wait. Later ones are faster |
| Everything is slow outside | The mobile network allows no direct connection, so all goes over Tor | Try another network, or use ngrok or Tailscale |
| It never connects on one network | That network blocks Tor | Use mobile data, ngrok or Tailscale there |
| "The ngrok program is not on this PC" | ngrok is not installed | Install it and sign in, or leave the address empty |
| It stopped when the PC was left alone | The PC went to sleep | Turn on **Keep this PC awake while CHERNOBYL is on** |
| "Not allowed" | The PC refuses this phone | Scan a new code. See [Troubleshooting](Troubleshooting#not-allowed) |

## Next steps

- [Privacy and security](Privacy-and-security)
- [Several phones and computers](Several-phones-and-computers)
