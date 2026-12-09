# Lab setup: Juice Shop, a proxy and your personal CTF key

> **Get a deliberately vulnerable shop running on your machine, put an intercepting proxy in front of it, and learn how your solved challenges are recorded.**

⏱ ~30–45 min
🔗 needs: [Rules of engagement](/2026-09/week-7/00-rules-of-engagement/) · [HTTP & Chrome DevTools](/2026-09/bridge-course/03-http-and-devtools/)

You need three things: the **target** (OWASP Juice Shop), a **proxy** that lets you see and change requests (OWASP ZAP or Burp Suite Community) and a few small helper tools.

## 1. Run Juice Shop

[OWASP Juice Shop](https://owasp-juice.shop/) is an intentionally insecure web shop with 100+ challenges. The version used in this course is **20.x**. Pick one way to run it.

### Option A: Docker (safest)

```bash
docker run --rm -p 127.0.0.1:3000:3000 \
  -e NODE_ENV=ctf -e CTF_KEY="paste-your-personal-key-here" \
  bkimminich/juice-shop
```

The `127.0.0.1:` in the port mapping keeps the shop reachable **only from your own machine**. (I have not run this exact Docker command here. The image name is the project's published one.)

### Option B: the release archive (no Docker)

1. Check your Node version: `node -v`. Juice Shop 20.x supports Node 22 to 26.
2. Download the archive that matches your **operating system and Node major version** from the [releases page](https://github.com/juice-shop/juice-shop/releases) (for example `juice-shop-20.5.0_node24_linux_x64.tgz`). The archive contains prebuilt binaries for that Node version.
3. Unpack it and start it:

```bash
tar xzf juice-shop-20.5.0_node24_linux_x64.tgz && cd juice-shop_20.5.0
NODE_ENV=ctf CTF_KEY="paste-your-personal-key-here" npm start
```

On Windows PowerShell:

```powershell
$env:NODE_ENV = "ctf"; $env:CTF_KEY = "paste-your-personal-key-here"; npm start
```

> ⚠️ **Option B listens on every network interface.** Anyone on your Wi-Fi can reach a deliberately vulnerable app. Only use it on a network you trust, block incoming connections to port 3000 with your firewall, and stop it when you finish. Prefer Option A if you can.

Open <http://localhost:3000>. You should see the shop. The very first challenge is to find the hidden **Score Board** page.

### What `NODE_ENV=ctf` and `CTF_KEY` do

- `NODE_ENV=ctf` loads the project's CTF configuration, which shows a **flag code** in the notification each time you solve a challenge.
- `CTF_KEY` is the secret the shop uses to sign those flag codes. According to the project's source, a flag is the **HMAC-SHA1 of the challenge name, keyed with `CTF_KEY`**, so two people with different keys see different flags for the same challenge.
- **Your personal `CTF_KEY` is on the GA page** for this week. Use your own key, not a friend's.

## 2. See your flag codes

Solved-challenge notifications are easy to miss. This script connects to your running shop and prints every solved challenge with its flag. (Juice Shop replays the earlier solves when you connect.)

```python
# flags.py
import sys
import time

import socketio

URL = sys.argv[1] if len(sys.argv) > 1 else "http://127.0.0.1:3000"
sio = socketio.Client()
seen = {}


@sio.on("challenge solved")
def solved(data):
    seen[data["name"]] = data["flag"]


sio.connect(URL, transports=["polling", "websocket"])
time.sleep(2)
sio.disconnect()
for name, flag in sorted(seen.items()):
    print(f"{name}: {flag}")
print(f"{len(seen)} solved")
```

```bash
uv run --with "python-socketio[client]" --with websocket-client flags.py
```

> 🔎 **Honest limitation:** because the flag is computed from **your own key**, anyone who knows the key could compute flags without solving anything. Flags prove you ran the lab. The **write-up and evidence** you submit is what shows you understood it. Do not skip the write-up.

## 3. Install a proxy

An **intercepting proxy** sits between your browser and the shop. It shows you every request and lets you pause, edit and replay them.

| Tool | Notes |
|---|---|
| [OWASP ZAP](https://www.zaproxy.org/) | Free and open source. Has an automated scanner and a launcher for a pre-configured browser. |
| [Burp Suite Community](https://portswigger.net/burp/communitydownload) | Free edition of the industry standard. Repeater and Intruder are the tools you will use most. Intruder is rate-limited in the free edition. |

Use either one. In the lab you will use only these features:

- **Intercept**: pause a request, change it, send it on.
- **History**: look back at every request and response.
- **Repeater** (Burp) or **Manual Request Editor** (ZAP): resend a request with a small change, many times.

Both ship a built-in browser that is already pointed at the proxy. Use that. It is easier than configuring your own. Both proxies default to port 8080, which is different from Juice Shop's 3000.

## 4. Smoke test

Do all of these before the lab:

```text
[ ] http://localhost:3000 loads
[ ] I can see a request to /rest/products/search in the proxy's history after typing in the shop's search box
[ ] I found the Score Board page (hint: the route is guessable, look at the client JavaScript)
[ ] flags.py prints at least one solved challenge
[ ] I know my personal CTF_KEY and used it to start the shop
```

## Troubleshooting

| Problem | Try |
|---|---|
| `npm start` fails with a native-module error | Your Node major version does not match the archive. Download the archive for your version. |
| Port 3000 already in use | Start with `PORT=3001`, then use `http://localhost:3001`. |
| Flags do not appear | Check you started with `NODE_ENV=ctf` and that `CTF_KEY` has no extra spaces or newline. |
| The browser warns about the proxy certificate | Not needed for plain `http://localhost`. Do not install proxy certificates for real HTTPS sites unless you know why. |

## Next

Start with [OWASP Top 10 (2025)](/2026-09/week-7/02-owasp-top-10-2025/) for the map, then [Injection and XSS](/2026-09/week-7/03-injection-and-xss/).
