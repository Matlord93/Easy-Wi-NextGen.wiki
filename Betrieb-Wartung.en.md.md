# Operations, Updates & Maintenance

This page covers safe day-to-day operations.

## Updates
- Pull latest code, install dependencies, run migrations, clear cache if needed.
- Restart agent service after agent updates.

## Backups
- Always back up database and environment/config files.
- Periodically test restore procedures.

## Monitoring
- Watch webserver/PHP logs, application logs and `journalctl -u easywi-agent.service`.
- Track panel and agent health checks.

## Gameserver Shared Storage

The [Shared Storage guide](Shared-Storage.en.md) covers storage diagnostics, installation modes and daily build updates. For an existing node, the [retrofit guide](Shared-Storage-Nachruesten.en.md) covers preparing a storage pool and checking it after the migration.

## Security
- Enforce TLS, firewall least-open ports, strong credentials and token hygiene.

## Next
- [Troubleshooting](Fehlerbehebung.en.md)
