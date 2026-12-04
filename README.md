# Loomoya Desk

**English** | [中文](./README.zh-CN.md)

> **Frozen / experimental — no installers are published.**
>
> This line is kept for reference only. For daily use, use the CLI or the IDE:
>
> - `npm i -g loomoya-cli && loomoya ui . --open` — local console in the browser
> - [loomoya/ide](https://github.com/loomoya/ide) — the flagship desktop IDE
>
> No new releases, signing, or auto-update work is planned. The source stays in the
> Loomoya monorepo under `desktop/` for the record.

The desktop app packages the local console as a standalone application. It binds `127.0.0.1` only:
ingestion reports, asset review, runs and benchmarks all happen on your machine and work offline.
The rules engine lives in the CLI; the desktop app only launches and presents it.

## Current status

| Platform | Status |
| --- | --- |
| macOS | Frozen — last local build 0.2.4, not distributed |
| Windows / Linux | Frozen — not distributed |

## Alternatives

```bash
npm i -g loomoya-cli
loomoya desktop .          # generate a double-clickable launcher
loomoya ui . --open        # or start the local console and open the browser
```

## Related repositories

| | |
| --- | --- |
| CLI | https://github.com/loomoya/cli |
| Editor extensions and LSP | https://github.com/loomoya/ide |
| Cloud | https://github.com/loomoya/cloud |

## Feedback

- This repository is frozen and not actively maintained; issues may go unanswered.
- Security issues: **do not open a public issue**, see [SECURITY.md](./SECURITY.md)
