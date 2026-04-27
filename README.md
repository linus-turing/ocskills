# openclaw-skills

Starter repo for OpenClaw skills published from the `linusturing` GitLab account.

## Included

- `openclaw-tailscale-serve/` — source skill folder
- `openclaw-tailscale-serve.skill` — packaged skill artifact

## Current skill

### `openclaw-tailscale-serve`

A reusable OpenClaw skill for securely exposing the OpenClaw Control UI over Tailscale Serve.

It documents the supported pattern:
- keep the gateway bound to loopback
- use Tailscale Serve for HTTPS on the tailnet
- add the exact HTTPS origin to `gateway.controlUi.allowedOrigins`
- handle common failures like `origin not allowed`, secure-context/device-identity issues, and device pairing approval

The source folder also includes:
- `references/local-setup-notes.md` — exact commands and final values from the machine where the workflow was validated

## Publishing notes

This repo is meant to be the clean public/home repo for skill work under the `linusturing` account, separate from any earlier test repo.
