# Installation

This page describes the installation flow for **Easy-Wi NextGen** panel and agent components.

## Requirements
- Linux server (Debian/Ubuntu, RHEL/Alma/Rocky) or Windows for panel setups
- PHP >= 8.4, web server (Nginx/Apache), MariaDB/MySQL or PostgreSQL
- Composer and Git

## Panel installation (recommended)
Use the provided installer scripts from `installer/` and complete setup through `/install` in the browser.

## Manual installation (summary)
1. Clone repository
2. Install composer dependencies (`core/`)
3. Configure `.env` / `.env.local`
4. Run migrations
5. Set document root to `core/public`

## Agent installation
- Install using the Linux installer script or manually deploy `easywi-agent`.
- Configure API URL and token.
- Start and enable `easywi-agent.service`.

For gameservers with shared builds, see the requirements and setup in [Shared Storage](Shared-Storage.en.md). Use the [retrofit guide](Shared-Storage-Nachruesten.en.md) for existing nodes. The [Hetzner guide](Shared-Storage-Hetzner.en.md) covers Cloud and Dedicated servers.

## Next steps
- [First Steps](Erste-Schritte.en.md)
- [Panel Handbook](Panel-Handbuch.en.md)
- [Troubleshooting](Fehlerbehebung.en.md)
