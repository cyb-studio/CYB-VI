# CYB VI changelog (public)

Milestones only. For engineering records, see the engine's internal records and the launcher project.

## 13 December 2026 — CYB engine 0.63.9 + MVI 0.16.13

- **First multiplayer session on two PCs.** MVI 0.16.13 live with engine 0.63.9 (beta channel, required).
- Passenger seating: press F near another player's car and sit beside him; the driver stays at the wheel.
- Remote players' copies in a shared car join the player's group so the game's AI never throws anyone out.
- Loading-screen latch so moving before it goes no longer keeps it up.
- Workspace rename to `cyb-*` (12 crates, `cyb.exe`); legacy `larp-*` paths and environment variables still read for existing installs.
- Measured on an RTX 5060 Ti: ~28 FPS average, peaks ~33 (native); 100–130 FPS with DLSS frame generation 4x.
- Public release page: https://github.com/cyb-studio/CYB-VI/releases/tag/v0.63.9-mvi-0.16.13

## 12 December 2026 — MVI 0.16.12 + CYB engine 0.63.8

- Smooth remote players: walk orders only when something changes; small gaps closed a few centimetres a tick; placements past 8 m by native `SET_ENTITY_COORDS`; headings in radians; fallen copies put back.
- Server-authoritative damage, death and respawn (protocol v4): hit on a copy measured by the shooter's game; server keeps per-mille health, declares death, respawns; dead copies stay down until the server says live.
- F6 overlay with per-remote-player network quality.

## 4 December 2026 — Launcher 0.7.2

- Discord-gated private beta with self-service Beta Tester role via a bot button.
- RSA-2048 device identity sealed with DPAPI; Ed25519-signed launcher permits; RSA-signed release envelopes.
- Engine at rest encrypted (DPAPI-sealed `.cyb` vault), decrypted into a per-session folder at play time.
- Hash-verified self-repair; signed launcher updates in-place with rollback.

## 2 December 2026 — Public page opened

- Repository published at <https://github.com/cyb-studio/CYB-VI> (docs only; no engine source in the public repo).
- Discord community opens.

