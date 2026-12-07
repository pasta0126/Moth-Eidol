<p align="center">
  <img src="assets/branding/moth-eidol-social-preview.png" alt="Moth-Eidol — log tracking &amp; monitoring" width="840">
</p>

# MOTH-EIDOL

**SYSTEM OBSERVABILITY COMPOUND**

*For the treatment of undiagnosed system anomalies.*
Continuous monitoring · Trace analysis · Event detection

Moth-Eidol is a cross-platform desktop application that follows log files in real time, groups
them per project and alerts you by log level, so you know when something goes wrong without reading
raw log files all day. Everything stays on your computer: no accounts, no telemetry, and your logs
are read with your own OS user permissions and never modified.

![Dashboard with one status tile per project](packaging/store-listing/screenshots/01-dashboard.png)

## Features

- **Dashboard** with one status tile per project: is anything pending?
- **Real-time follow** of log files, or of the newest file matching a pattern in a folder, local or
  on network shares; handles rotation and truncation.
- **Alerts by log level**: info is shown but never alerts, warnings alert depending on the project,
  errors always alert. Immediate alerts with a cooldown, or a periodic summary.
- **Readable events** in the spirit of Sentry: grouped by cause, clear titles instead of raw lines,
  relative times, trends and *New* / *Regressed* badges.
- **Event detail** with the ordered stack trace, the log lines right before the error and an
  occurrence timeline; copy a summary with one click.
- **Live tail** with colors per level and a level filter.
- **Runs from the tray**, can start with your session, and notifies with an in-app toast, a tray
  counter and sound.
- Two themes: **Moth** (dark) and **Vesper** (light).

| Events | Event detail | Live tail |
|---|---|---|
| ![Events grouped by cause](packaging/store-listing/screenshots/02-events.png) | ![Stack trace, context before the error and timeline](packaging/store-listing/screenshots/03-event-detail.png) | ![Live tail with colors and filters](packaging/store-listing/screenshots/04-live-tail.png) |

Built for Serilog-style text logs.

## Install

- **Windows**: Microsoft Store, or the self-contained `win-x64` zip from
  [Releases](https://github.com/pasta0126/Moth-Eidol/releases) (unzip and run: no .NET, no
  installer, no admin).
- **macOS / Linux**: build the zip yourself with `scripts/publish.sh` (see below).

## Build and run

Requires the .NET SDK (current LTS).

```sh
dotnet build
dotnet test
dotnet run --project src/MothEidol.App     # or scripts/run.sh (scripts\run.cmd on Windows)

scripts/publish.sh [win-x64|osx-arm64|osx-x64|linux-x64 ...]   # self-contained zips in artifacts/
```

Stack: C# on .NET, [Avalonia](https://avaloniaui.net/) for the UI and tray, SQLite for local storage,
xUnit for tests.

## Contributing

The project follows spec-driven development: definitions live in `openspec/` and the spec comes
before the code. Contributor and agent guidance is in [`AGENTS.md`](AGENTS.md); user-facing changes
are listed in [`CHANGELOG.md`](CHANGELOG.md).

### Test logs and simulator

`tools/MothEidol.LogSim` anonymizes real logs into committable fixtures and
simulates a running application writing logs (no extra packages needed).

```sh
# Anonymize logs/<project>/*.log into tests/fixtures/logs (needs the private logs/anonymize.json,
# see tools/MothEidol.LogSim/anonymize.sample.json; the run fails if anything sensitive survives)
dotnet run --project tools/MothEidol.LogSim -- anonymize --input logs --output tests/fixtures/logs --config logs/anonymize.json

# Write new plausible entries, a daily rollover, a partial line, truncation, rotation or a disappearing file
dotnet run --project tools/MothEidol.LogSim -- generate --target /tmp/live.log --samples tests/fixtures/logs --count 50 --mix INF=70,WRN=20,ERR=10
dotnet run --project tools/MothEidol.LogSim -- rollover --target /tmp/logs --name Demo --samples tests/fixtures/logs
```

Run without arguments to list every command. `logs/` is git-ignored: real logs and the private
term list never leave the machine.

## Privacy

See the [privacy policy](docs/privacy.md).

## License

Public domain ([Unlicense](LICENSE)).
