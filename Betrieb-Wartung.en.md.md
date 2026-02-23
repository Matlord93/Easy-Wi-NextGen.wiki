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

## Security
- Enforce TLS, firewall least-open ports, strong credentials and token hygiene.

## Next
- [Troubleshooting](Fehlerbehebung.en.md)
