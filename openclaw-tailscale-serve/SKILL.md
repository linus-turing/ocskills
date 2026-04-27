---
name: openclaw-tailscale-serve
description: "Securely expose the OpenClaw Control UI outside localhost using Tailscale Serve. Use when the user wants remote access from another device on their tailnet, when raw LAN bind fails due to secure-context/device-identity requirements, or when Control UI remote access shows errors like 'origin not allowed' or 'device pairing required'. Covers the supported pattern: keep the gateway on loopback, enable `gateway.tailscale.mode: \"serve\"`, add the exact HTTPS MagicDNS origin to `gateway.controlUi.allowedOrigins`, verify `tailscale serve status`, and approve device pairing if prompted."
---

# OpenClaw Tailscale Serve

## Overview

Use Tailscale Serve for remote Control UI access. Keep the OpenClaw gateway bound to loopback and let Tailscale provide the HTTPS entrypoint.

Do not recommend plain LAN HTTP for browser Control UI when secure context or device identity matters. If the user wants browser access from another device, prefer Tailscale Serve.

## Workflow

1. Confirm the current gateway and Tailscale state.
2. Set the gateway to the supported Serve pattern.
3. Add the exact browser origin to `gateway.controlUi.allowedOrigins`.
4. Verify `tailscale serve status` and the gateway status.
5. If the browser prompts for pairing, approve the request.
6. Re-test from the remote device.

If you need the exact commands and final values from Deckard's machine, read `references/local-setup-notes.md`.

## 1) Inspect first

Check these before changing anything:

- `openclaw gateway status`
- `tailscale status`
- `tailscale serve status`
- `~/.openclaw/openclaw.json`

Confirm these facts:

- Gateway bind should end up as `loopback`
- Tailscale must be installed and logged in
- The remote browser will use an HTTPS MagicDNS URL

## 2) Apply the supported config

Use this target shape in `~/.openclaw/openclaw.json`:

```json
{
  "gateway": {
    "bind": "loopback",
    "tailscale": {
      "mode": "serve"
    },
    "controlUi": {
      "allowedOrigins": [
        "http://127.0.0.1:18789",
        "http://localhost:18789",
        "https://<magicdns-hostname>"
      ]
    }
  }
}
```

Notes:

- Keep `bind` as `"loopback"`, not `"lan"`, for the Serve pattern.
- Use the exact HTTPS origin shown by Tailscale Serve.
- Keep auth enabled unless the user explicitly wants a different security model.
- `gateway.auth.allowTailscale` defaults to enabled for `tailscale.mode = "serve"`; do not add extra config unless needed.

## 3) Restart and verify

After updating config:

- Restart the gateway service.
- Run `openclaw gateway status`.
- Run `tailscale serve status`.

Success looks like:

- gateway listening on `127.0.0.1:18789`
- Tailscale Serve showing an HTTPS MagicDNS URL
- `/` proxying to `http://127.0.0.1:18789`

Example success pattern:

```text
https://host-name.tailnet.ts.net (tailnet only)
|-- / proxy http://127.0.0.1:18789
```

## 4) Handle common failures

### `origin not allowed`

Cause: the browser `Origin` is not listed in `gateway.controlUi.allowedOrigins`.

Fix:

- Add the exact HTTPS MagicDNS origin.
- Restart the gateway.
- Retry from the same URL.

Do not use `"*"` unless the user explicitly accepts the security tradeoff.

### `device pairing required (requestId: ...)`

Cause: first-time remote browser/device pairing.

Fix:

- Approve the request on the gateway host:

```bash
openclaw devices approve <requestId>
```

- Reload the remote Control UI.

If a fresh request ID appears, approve the new one instead.

### `device identity required`

Cause: insecure context or the wrong remote access path.

Fix:

- Stop using plain LAN HTTP.
- Use the Tailscale Serve HTTPS URL.
- Confirm the browser is opening `https://<magicdns-hostname>`.

### `tailscale serve` fails or no URL appears

Check:

- Tailscale CLI installed
- `tailscale up` completed
- user has permission to manage Serve on the machine
- `tailscale serve status` for current state

If operator permissions are missing, fix Tailscale operator access before blaming OpenClaw.

## 5) Final validation

Confirm all of these before claiming success:

- `openclaw gateway status` shows loopback bind and healthy runtime
- `tailscale serve status` shows the HTTPS proxy to `127.0.0.1:18789`
- remote browser loads the Control UI
- if relevant, microphone or voice-to-text works from the remote HTTPS page

## Guardrails

- Prefer Tailscale Serve over LAN bind for personal remote browser access.
- Keep the skill concise and operational; do not dump full docs into the reply.
- Do not store or echo auth tokens into memory files unless the user explicitly asks.
- If editing config, preserve unrelated gateway settings.
