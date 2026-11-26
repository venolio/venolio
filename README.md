# Venolio

**A self-hosted team workspace:** docs and wikis, Notion-style databases, projects, calendar and mail,
with a built-in MCP server for AI assistants. The desktop and Android apps are free; a team's server
runs on its own hardware and is bought once.

[Website](https://venol.io) · [Features](https://venol.io/features) · [Pricing](https://venol.io/pricing) ·
[Help center](https://venol.io/docs) · [Free apps](https://venol.io/download) · [Changelog](https://venol.io/changelog)

> Venolio is closed source. This repository holds no application code. It is the public home for
> questions, bug reports and installation help.

## What it is

- **Pages and wikis** with real-time editing, comments, version history and verified pages that expire.
- **Databases** with table, board, list, gallery, calendar, timeline and chart views, relations,
  rollups and formulas.
- **Projects** with sprints, dependencies, reviews and dashboards.
- **Calendar and mail** in the same workspace: Google, Outlook and CalDAV calendars, IMAP, Gmail and
  Outlook mail.
- **AI on your terms:** optional prepaid Venolio AI credits, or your own provider on Enterprise.
- **MCP server** for Claude, ChatGPT, Codex, Cursor and VS Code, always with each person's own permissions.
- **Free apps** for Windows, Linux and Android that work offline and sync with your server or with
  each other.
- **Import from Notion:** pages, databases, relations, comments and files.

## Running it

Venolio runs as three Docker containers on a 64-bit Linux server. About 2 CPU cores and 8 GB of RAM
serve a team of up to 50, plus disk space for files and backups. A default installation makes no
outbound connections, and the licence is checked on your server.

- [Requirements](https://venol.io/docs/self-hosting/requirements)
- [Install Venolio](https://venol.io/docs/self-hosting/install), also on servers without internet access
- [Upgrades](https://venol.io/docs/self-hosting/upgrades)
- [Backups and restore](https://venol.io/docs/self-hosting/backups-and-restore)
- [What leaves your server](https://venol.io/docs/self-hosting/outbound-connections-and-privacy)

Try every feature for 30 days with a [free trial licence](https://venol.io/trial), no card needed.

## Getting help

- **Questions and bug reports:** open an [issue](https://github.com/venolio/venolio/issues). Please
  leave out anything confidential.
- **Security issues:** do not open an issue; see [SECURITY.md](SECURITY.md).
- **Everything else:** support@venol.io or the [contact form](https://venol.io/contact).

Venolio is made by Mateusz Sury, a sole trader in Poland. See [About](https://venol.io/about).
