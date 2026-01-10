# FAQ

## Welche PHP-Version wird benötigt?
Mindestens **PHP 8.4**.

## Welche Datenbanken werden unterstützt?
MariaDB/MySQL und PostgreSQL.

## Kann ich Plesk oder aaPanel verwenden?
Ja, beide werden unterstützt. Siehe [Installation](Installation.md).

## Wie installiere ich das Panel auf Windows?
Es gibt einen Windows-Installer. Siehe [Installation](Installation.md).

## Wo finde ich Logs?
- Webserver-Logs (Nginx/Apache)
- PHP-FPM-Logs
- Panel-Logs
- Agent-Logs via `journalctl -u easywi-agent.service`

## Wie update ich Agent/Runner?
Installer erneut ausführen oder neue Release-Binaries installieren, anschließend Service neu starten.

## Muss ich den Runner installieren?
Nur, wenn du Game-Server oder externe Prozesse ausführen willst.

## Wie mache ich Backups?
Datenbank und Konfiguration sichern. Siehe [Betrieb & Wartung](Betrieb-Wartung.md).