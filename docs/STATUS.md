# CYB VI — status

*Updated 4 December 2026. Self-reported from CYB STUDIO's internal records. Independent verification: available to trackers on request.*

Performance **target: 60+ FPS**. Target, not a measured result.

## Launcher 0.7.2 (private beta)

| | |
|---|---|
| Distribution | Discord-gated private beta through [`#announcements`](https://discord.gg/MFzUYYh4UA); own installer, no third-party installer tool |
| Discord bot | Self-service beta role, staff commands and activity logs |
| Service | Hosted on Railway; HTTPS only; released envelopes carry Ed25519-signed permits and RSA-signed release metadata |
| Game discovery | Reads the player's own extracted game folder; the launcher finds it on fixed drives when the folder was moved |
| Preparation | Shaders prepared from the player's files; progress and counts shown live; resumable |
| Engine | Phase 43 build packaged and delivered as a signed release through the beta channel; source accompanies the binary (GPL-3.0-or-later) |
| Hardware check | Direct3D 12 feature-level and shader-model check; vendor detection (NVIDIA, AMD, Intel); page-file guidance |
| Self-repair | Hash-verified engine files; damaged files restored from the signed package without a redownload |
| Auto-update | Signed launcher updates, in-place with rollback; Setup handles install, upgrade and uninstall per user |

## Protection landed in 0.7.2

| | |
|---|---|
| Device identity | RSA-2048 keypair made on first start, DPAPI-sealed to this Windows account on this PC |
| Permits | Each permit seals the device's public key; every protected call carries a signed nonce bound to the route and the permit's digest |
| Account limit | Two devices per Discord account in thirty days; staff can list and reset through `/beta devices` and `/beta clear-devices` |
| Engine at rest | The engine executable on disk is a `.cyb` vault (DPAPI + device fingerprint). Decrypted into a per-session folder at play time, wiped at launcher exit |
| GPL compliance | The engine's corresponding source ships in plain inside the engine package |

## Engineering

[docs/EVIDENCE.md](EVIDENCE.md).

## What is public

- This documentation repository: [`cyb-studio/CYB-VI`](https://github.com/cyb-studio/CYB-VI).
- Official Discord: [`discord.gg/MFzUYYh4UA`](https://discord.gg/MFzUYYh4UA).
- PortWatch private-listing request: [`4lwayz/portwatch-vi#406`](https://github.com/4lwayz/portwatch-vi/issues/406).

The launcher binary and Setup are posted in `#announcements` on the Discord server (beta role required). The engine binary is
delivered by the launcher itself and never posted as a download. CYB STUDIO does not share game files or any derived data.

## Hardware (development PC)

NVIDIA GeForce RTX 5060 Ti (8 GB) · AMD Ryzen 5 7600 · 32 GB RAM · Windows 11.
