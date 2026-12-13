# Contributing to CYB VI

Thanks for wanting to help. This page is short; everything you need is here.

## Three places to contribute

1. **Measurements and testing** — the fastest way to help. Join the [Discord](https://discord.gg/cybvi), press the button in `#beta-role`, run a session, post your native and DLSS FG numbers in `#session-logs` with your GPU model. We especially need AMD and Intel numbers.
2. **Bug reports and feature requests** — file an issue with the [bug report](https://github.com/cyb-studio/CYB-VI/issues/new/choose) form. Attach a sanitised `agent.log` from `%LOCALAPPDATA%\CYB\MVI\logs`.
3. **Code and docs** — the engine source ships with each release under GPL-3.0-or-later; see the engine's release package for the source tree. MVI's own source lives in a private repo until 0.17.0 opens for public contribution.

## Ground rules

- Keep the repo English.
- Preserve upstream credits in any file you touch; do not remove names from `NOTICE.md`.
- Hit `cargo +1.98.1 check --offline -j 2` before opening a PR against engine code; MVI has its own `cargo test --workspace`.
- No game files. Do not include binaries, scripts, assets, or links to them.

## Review and merge

- One maintainer review approves. Two are needed if the change touches the shared protocol (`net/crates/mvi-proto`) or the launcher's signing path.
- All commits land squashed with a signed-off-by line.
- Credits land in `NOTICE.md` on the second commit involving a new contributor.

## Discord etiquette

- Short, specific questions get better answers. "Crashes on startup" with a log attached beats "it does not work".
- `#session-logs` is for numbers, not for discussion; open a `#support` thread or a GitHub issue for a conversation.
- Ping a role, not individual maintainers.
