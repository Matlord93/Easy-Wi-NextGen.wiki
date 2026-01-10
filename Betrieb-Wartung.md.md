# Betrieb, Updates & Wartung

Diese Seite beschreibt den sicheren Betrieb von Easy-Wi NextGen im Alltag.

## 1) Updates

### Panel aktualisieren
1. Code aktualisieren
   ```bash
   cd /var/www/easywi
   git pull
   ```
2. Abhängigkeiten aktualisieren
   ```bash
   cd core
   composer install --no-dev --optimize-autoloader
   ```
3. Migrationen ausführen
   ```bash
   php bin/console doctrine:migrations:migrate
   ```
4. Cache leeren (falls nötig)
   ```bash
   php bin/console cache:clear
   ```

### Agent/Runner aktualisieren
- Installer erneut ausführen **oder** neue Release-Binaries installieren
- Systemd-Service neu starten:
  ```bash
  systemctl restart easywi-agent.service
  ```

## 2) Backups

### Was gesichert werden sollte
- **Datenbank** (Pflicht)
- **core/.env.local** oder `.env`
- **Konfigurationen** (z. B. `core/config`)
- **Uploads/Assets** (falls vorhanden)

### Beispiel: DB-Backup (MySQL)
```bash
mysqldump -u easywi -p easywi > /backup/easywi-$(date +%F).sql
```

### Beispiel: DB-Backup (PostgreSQL)
```bash
pg_dump -U easywi -F c easywi > /backup/easywi-$(date +%F).dump
```

## 3) Monitoring & Logs

### Logs
- Webserver-Logs (Nginx/Apache)
- PHP-FPM-Logs
- Panel-Logs (Symfony)
- Agent-Logs: `journalctl -u easywi-agent.service`

### Health Checks
- HTTP-Status des Panels
- Datenbank erreichbar
- Agent verbunden

## 4) Sicherheit

- **TLS aktivieren** (Let’s Encrypt)
- **Firewall** auf notwendige Ports beschränken
- **Regelmäßige Updates** einspielen
- **Starke Passwörter** / 2FA
- API-Tokens nur für notwendige Rollen

## 5) Performance

- OPcache aktivieren
- PHP-FPM Tuning (Max Children, Memory)
- Datenbank-Indexe prüfen

## 6) Wartungsmodus

Wenn verfügbar:
- Wartungsmodus aktivieren
- Benutzer informieren

Weiter mit: [Fehlerbehebung](Fehlerbehebung.md)
