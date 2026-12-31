<img src="docs/logo.png" alt="KlinSQL logo" width="96">

# KlinSQL

A local-first desktop SQL workbench for Postgres, MySQL and SQLite.

KlinSQL is **free to use**. It runs on your machine. Connections, query history and saved queries stay in a local profile. There is no account, no cloud workspace and no telemetry.

![KlinSQL screenshot](docs/screenshot.png)

## Features

- Connect to **PostgreSQL**, **MySQL** and **SQLite** from one window
- SQL editor with tabs, syntax highlighting, and run-the-statement-under-the-cursor (`Ctrl+Enter`)
- Schema browser: tables and columns for the active connection; double-click a table to preview rows
- Query history of recent statements, including failures, with timings
- Saved queries in the sidebar
- Result grid with a configurable row limit, Copy rows (TSV) and Export CSV
- EXPLAIN output in a Plan panel
- Safe mode, which asks before a write
- Six built-in themes
- Session restore for open tabs, the selected theme and the last connection
- Passwords stored with the operating system keychain when encryption is available

## Download

Get the latest Windows x64 builds from **[GitHub Releases](https://github.com/s9ss/klinsql-releases/releases)**.

Current release: **[KlinSQL v1.0.3](https://github.com/s9ss/klinsql-releases/releases/tag/v1.0.3)**

| Build | File | SHA-256 |
| --- | --- | --- |
| Installer (per user, no admin prompt) | [KlinSQL-Setup-1.0.3.exe](https://github.com/s9ss/klinsql-releases/releases/download/v1.0.3/KlinSQL-Setup-1.0.3.exe) | `b27c8518cbdbe93727031399f8f4d42e5e7b63c4bdae9d22fc274f345dc314b1` ([file](https://github.com/s9ss/klinsql-releases/releases/download/v1.0.3/KlinSQL-Setup-1.0.3.exe.sha256)) |
| Portable zip | [KlinSQL-1.0.3-win-x64.zip](https://github.com/s9ss/klinsql-releases/releases/download/v1.0.3/KlinSQL-1.0.3-win-x64.zip) | `3dea428ca49b28596895c4f2616351e0bb6dfd830e407f5cc81acd40492b4365` ([file](https://github.com/s9ss/klinsql-releases/releases/download/v1.0.3/KlinSQL-1.0.3-win-x64.zip.sha256)) |

Combined checksums: [`KlinSQL-1.0.3.sha256`](https://github.com/s9ss/klinsql-releases/releases/download/v1.0.3/KlinSQL-1.0.3.sha256)

The installer writes to `%LOCALAPPDATA%\Programs\KlinSQL` by default. The portable zip unpacks anywhere you can write; run `KlinSQL.exe` from that folder. Both builds share the profile in `%APPDATA%\KlinSQL`.

### Windows SmartScreen

These builds are **unsigned**. Windows SmartScreen will usually show a warning the first time you run the installer or `KlinSQL.exe`.

1. Confirm the file matches the SHA-256 published on the release page.
2. In the SmartScreen dialog, choose **More info**.
3. Choose **Run anyway**.

## Source code

The KlinSQL source code is **not public**. This repository publishes official builds and release notes only.

## Issues

Report bugs and ask questions on the [Issues](https://github.com/s9ss/klinsql-releases/issues) tab of this repository. Include the KlinSQL version, the database engine (Postgres, MySQL or SQLite), and the smallest steps that reproduce the problem. Do not paste passwords or other secrets.

## License

KlinSQL is **free to use**, including for personal, educational, classroom and commercial work. It is proprietary freeware, not open source.

You may download, install and use the official, unmodified builds. You may not modify, reverse engineer, rebrand or redistribute KlinSQL, including unmodified copies on download sites, without written permission.

**No warranty.** The software is provided as is, without warranty of any kind. See [LICENSE](LICENSE) for the full terms.

Legal terms and third-party components: [LICENSE](LICENSE) | [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)

Privacy: see [PRIVACY.md](PRIVACY.md). KlinSQL has no account and no telemetry; it connects only to the databases you choose.
