# Loomoya Desk

**English** | [中文](./README.zh-CN.md)

> Desktop app: a double-clickable local console.

The desktop app packages the local console as a standalone application. It binds `127.0.0.1` only:
ingestion reports, asset review, runs and benchmarks all happen on your machine and work offline.
The rules engine lives in the CLI; the desktop app only launches and presents it.

## Current status

| Platform | Status |
| --- | --- |
| macOS | Builds available |
| Windows / Linux | Not yet — tell us your use case in Issues |

You can skip the app and generate a launcher from the CLI:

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

- Install, launch, window and packaging issues: open an issue here
- Security issues: **do not open a public issue**, see [SECURITY.md](./SECURITY.md)
