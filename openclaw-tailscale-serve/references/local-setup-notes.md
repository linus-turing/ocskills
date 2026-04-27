# Local setup notes

Use this file only when you need the exact command trail and final machine-specific values from Deckard's OpenClaw setup.

## Final working shape

- Gateway bind: `loopback`
- Gateway local URL: `http://127.0.0.1:18789`
- Tailscale mode: `serve`
- Tailnet HTTPS URL: `https://deckard-ideapad-slim-3-15irh8.taile159b5.ts.net`
- HTTPS proxy target: `http://127.0.0.1:18789`

## Final allowed origins

```json
[
  "http://127.0.0.1:18789",
  "http://localhost:18789",
  "https://deckard-ideapad-slim-3-15irh8.taile159b5.ts.net"
]
```

## Commands used

Inspect state:

```bash
openclaw gateway status
tailscale status
tailscale serve status
```

Bring Tailscale up:

```bash
tailscale up
```

Enable Serve for the local gateway:

```bash
tailscale serve --bg --yes 18789
```

Approve a pending Control UI device pairing request:

```bash
openclaw devices approve 3bd3d4f8-c783-4673-a5d6-2cffca6593c1
```

## Failure modes seen on this machine

### Plain LAN bind was not enough

Opening the Control UI over `http://192.168.0.112:18789/` failed because browser device identity needed a secure context. Raw LAN HTTP was therefore the wrong path for Control UI remote access.

### Serve initially failed

Root cause: missing Tailscale operator rights for the local user.

After granting operator rights, this succeeded:

```bash
tailscale serve --bg --yes 18789
```

## Verification signs

Successful `tailscale serve status` showed a tailnet-only HTTPS URL proxying `/` to `http://127.0.0.1:18789`.

Successful end state:

- OpenClaw still loopback-bound locally
- Control UI loaded remotely over Tailscale HTTPS
- device pairing approval completed access
- remote voice-to-text also worked

## Scope note

These are machine-specific notes for Deckard's setup. For the reusable general workflow, follow `../SKILL.md` first.
