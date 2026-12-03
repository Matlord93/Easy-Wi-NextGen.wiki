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

### Updates per Release-Manifest (ohne Git)
Wenn das Panel ohne Git installiert wurde, können Updates über ein Release-Manifest erfolgen.
Das Manifest verweist auf das Release-Archiv und optional auf einen SHA256-Hash.

Beispiel für `update/manifest.json`:
```json
{
  "latest": "1.4.2",
  "asset_url": "https://github.com/<OWNER>/<REPO>/releases/download/v1.4.2/webinterface-1.4.2.tar.gz",
  "sha256": "<sha256 des archives>",
  "delta": {
    "from": "1.4.1",
    "asset_url": "https://github.com/<OWNER>/<REPO>/releases/download/v1.4.2/webinterface-update-1.4.1-to-1.4.2.zip",
    "sha256": "<sha256 der delta-datei>",
    "delete": [
      "core/obsolete.php",
      "public/old-assets/"
    ]
  },
  "notes": "kurze release notes"
}
```

**Wichtige Umgebungsvariablen:**
* `APP_CORE_UPDATE_MANIFEST_URL` – URL zum Manifest (Pflicht)
* `APP_CORE_UPDATE_INSTALL_DIR` – Installationspfad (Standard: `/var/www/html`)
* `APP_CORE_UPDATE_RELEASES_DIR` – Release-Verzeichnis für Symlink-Modus (Standard: `/var/www/releases`)
* `APP_CORE_UPDATE_CURRENT_SYMLINK` – Symlink zur aktiven Version (Standard: `/var/www/current`)
* `APP_CORE_UPDATE_EXCLUDES` – Kommagetrennte Exclude-Liste (Standard: `.env,config/local*,var/,storage/,uploads/`)
* `APP_CORE_UPDATE_LOCK_FILE` – Lock-Datei (Standard: `/tmp/webinterface_update.lock`)

CLI-Update:
```bash
php bin/console app:update:check
php bin/console app:update:apply --yes
```

**Hinweis:** Für In-Place-Updates wird `rsync` benötigt. Beim Symlink-Modus sollte der Webroot auf
`/var/www/current` (oder `/var/www/current/public`) zeigen.

### Shared Storage für Gameserver

Die [Shared-Storage-Anleitung](Shared-Storage.md) beschreibt die Speicherprüfung, Installationsarten und täglichen Build-Updates. Für einen bestehenden Node führt die [Anleitung zum Nachrüsten](Shared-Storage-Nachruesten.md) durch die Vorbereitung eines Datenpools und die Prüfung nach dem Umzug.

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

## 7) Messenger Worker (Hintergrundjobs)

Für asynchrone Tasks (z. B. Instance Actions und Job-Dispatch) wird Symfony Messenger genutzt.

1. **Transport konfigurieren** (`.env`/`.env.local`)
   - `MESSENGER_TRANSPORT_DSN` (z. B. `doctrine://default` oder `amqp://...`)
   - Backpressure/Parallelität über die Anzahl der Worker-Prozesse und Worker-Optionen wie `--limit`, `--time-limit` und `--memory-limit` steuern.

2. **Worker starten**
   ```bash
   cd core
   php bin/console messenger:consume async --time-limit=3600 --memory-limit=256M --limit=100 -vv
   ```

> Tipp: Im Produktivbetrieb sollte der Worker über systemd, Supervisor oder einen Container-Scheduler laufen.

Weiter mit: [Fehlerbehebung](Fehlerbehebung.md)
