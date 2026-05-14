> **This repository is used for bug reports and feature requests only.**
> To report a bug or request a feature, open an [issue](https://github.com/mdiskuze/mailer-plugin-issues/issues).

---

# Mailer

Development-only fake SMTP server. Accepts any inbound email, stores it in SQLite, and lets you browse it via a modern web UI or an IntelliJ IDEA plugin.

## Quick start — standalone service

### Prerequisites

- Java 17+
- Linux (Debian / Ubuntu / Mint) with systemd

### Install

Download `mailer_*_all.deb` from [Releases](https://github.com/mdiskuze/mailer-plugin-issues/releases/latest) and install:

```bash
sudo dpkg -i mailer_*_all.deb
sudo systemctl enable --now mailer
```

Web UI is available at **http://localhost:8025** after installation.

### Uninstall

```bash
sudo dpkg -r mailer
```

### Configuration

Edit `/etc/mailer/env` (created on first install, never overwritten on upgrade):

| Variable | Default | Description |
|---|---|---|
| `MAILER_DB` | `/var/lib/mailer/messages.db` | SQLite database path |
| `MAILER_HTTP_HOST` | `0.0.0.0` | HTTP bind address |
| `MAILER_HTTP_PORT` | `8025` | Web UI port |
| `MAILER_SMTP_HOST` | `0.0.0.0` | SMTP bind address |
| `MAILER_SMTP_PORTS` | `25` | Initial SMTP ports (comma-separated) |
| `MAILER_MAX_SIZE` | `26214400` | Max message size in bytes (25 MB) |
| `MAILER_PGP_PUBLIC_KEYRING` | _(empty)_ | Path to ASCII-armored `.asc` public keyring |
| `MAILER_PGP_SECRET_KEYRING` | _(empty)_ | Path to ASCII-armored `.asc` secret keyring |
| `MAILER_PGP_PASSPHRASE` | _(empty)_ | Passphrase for the PGP secret key |
| `MAILER_SMIME_KEYSTORE` | _(empty)_ | Path to PKCS12 keystore (`.p12`) |
| `MAILER_SMIME_PASSWORD` | _(empty)_ | PKCS12 keystore password |

Restart after changes: `sudo systemctl restart mailer`

### Port 25

The systemd service uses `AmbientCapabilities=CAP_NET_BIND_SERVICE` — no root needed at runtime. For local dev use port ≥ 1024 (e.g. `MAILER_SMTP_PORTS=2525`).

Additional SMTP ports can be added/removed at runtime via the web UI or REST API without restart.

## Quick start — IntelliJ IDEA plugin

1. Download `mailer-plugin-*.zip` from [Releases](https://github.com/mdiskuze/mailer-plugin-issues/releases/latest)
2. In IntelliJ: **Settings → Plugins → ⚙ → Install Plugin from Disk…** → select the ZIP
3. Restart IDE
4. Open the **Mailer** tool window at the bottom

Plugin stores emails per-project in `${IDE_SYSTEM_DIR}/mailer/{projectName}/messages.db` (typically `~/.config/JetBrains/IntelliJIdea<version>/mailer/…`).

Settings: **Settings → Tools → Mailer** (SMTP port, auto-start on project open).

## Features

### Web UI
- **Inline preview pane** — list and email body visible at the same time, separated by a draggable split (position is persisted)
- **Read / unread tracking** — unread rows are bold with a blue dot; opening a message marks it read; "N unread" pill in the toolbar
- **Bulk actions** — row checkboxes plus floating bar with Mark read / Mark unread / Delete; "Mark all read" shortcut in pagination
- Message list with sorting by all columns (From, To, Subject, Date, Size, Port)
- Full-text search, per-mailbox filter (sidebar), pagination
- Detail/preview tabs: rendered HTML (iframe), plain text, raw source
- **Email rendering theme** — Auto / Light / Dark toggle next to the preview tabs (Auto follows the app theme)
- Attachment download via chip links
- Per-mailbox and global "Clear all"
- Security badge on messages with PGP/S/MIME/DKIM protection
- Action bar in preview: **Mark read/unread**, **Delete**, **Download .eml**, **Print / PDF**
- **Keyboard shortcuts** — `j`/`k` between messages, `Esc` clears selection, `Delete`/`Backspace` removes the open message
- **Server Logs** — real-time log viewer (sidebar → Server Logs); level filter ALL/ERROR/WARN/INFO; auto-scroll; live via SSE
- Light/dark theme; dates rendered in `DD.MM.YYYY HH:MM:SS` (24h)

### IntelliJ IDEA plugin
- Embedded SMTP server, configurable ports and per-project DB
- Sortable message table; **mailbox filter** combo; **pagination** (50/page)
- **Read / unread tracking** — unread rows render in bold; selecting a message marks it as read
- Detail panel: rendered HTML (JCEF), plain text, raw source, **Security analysis** tab
- Attachment bar with per-file download buttons
- Action bar: **Delete**, **Save .eml**, **Save PDF**, **Analyze security** (verifies signatures, decrypts)
- Security key settings: PGP keyrings and S/MIME keystore in **Settings → Tools → Mailer**
- Shared DB mode: point plugin at `/var/lib/mailer/messages.db` to share with the standalone service

### Cryptography (PGP / S/MIME)
Mailer detects cryptographic protection on incoming emails and can optionally verify/decrypt them using Bouncy Castle.

**Detected automatically (no keys needed):**
- PGP/MIME signed (RFC 3156, `multipart/signed`)
- PGP/MIME encrypted (RFC 3156, `multipart/encrypted`)
- Inline PGP (`-----BEGIN PGP MESSAGE-----` in body)
- S/MIME signed (RFC 5751, `multipart/signed` with `application/pkcs7-signature`)
- S/MIME encrypted (`application/pkcs7-mime; smime-type=enveloped-data`)
- DKIM (`DKIM-Signature` header present)

**Verification/decryption (requires key configuration):**
- PGP: configure ASCII-armored public keyring (`.asc`) and/or secret keyring + passphrase
- S/MIME: configure a PKCS12 keystore (`.p12`) with certificate and private key

Key paths are set in **Settings → Tools → Mailer → Security** (plugin) or via environment variables (standalone — see configuration section).

## REST API

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/messages` | List (params: `q`, `mailbox`, `page`, `per_page`, `sort`, `order`) |
| GET | `/api/messages/{id}` | Message detail |
| DELETE | `/api/messages/{id}` | Delete one |
| DELETE | `/api/messages` | Delete all (optional `?mailbox=`) |
| POST | `/api/messages/bulk-delete` | Delete many — body `{ "ids": [...] }` |
| POST | `/api/messages/read` | Mark read/unread — `{ "ids": [...], "read": bool }` or `{ "all": true, "read": bool }` |
| GET | `/api/messages/{id}/source` | Raw RFC 822 source (inline) |
| GET | `/api/messages/{id}/eml` | Download as `.eml` file |
| GET | `/api/attachments/{id}` | Download attachment |
| GET | `/api/mailboxes` | Mailboxes with message counts |
| GET | `/api/ports` | Active SMTP ports |
| POST | `/api/ports` | Add port `{"port": 2525}` |
| DELETE | `/api/ports/{port}` | Stop SMTP on port |
| GET | `/api/stats` | Aggregate statistics (incl. `unread`) |
| GET | `/api/version` | Application version |
| GET | `/api/logs` | Last 500 server log entries |
| GET | `/api/events` | SSE stream (new messages, deletes, reads, log entries) |
| GET | `/api/health` | Health check |

Non-numeric path parameters return **400 Bad Request**.

## Requirements

- Java 17+ (runtime)
- IntelliJ IDEA 2024.1+ (for plugin)
