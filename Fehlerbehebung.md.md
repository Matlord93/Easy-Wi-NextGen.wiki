# Fehlerbehebung (Troubleshooting)

Hier findest du typische Fehler und deren Lösungen.

## 1) Installation schlägt fehl

### Problem: `composer install` bricht ab
**Ursache:** Falsche PHP-Version oder fehlende Erweiterungen.

**Lösung:**
- PHP >= 8.4 sicherstellen
- Fehlende Extensions installieren (z. B. `php-mysql`, `php-intl`, `php-xml`)

### Problem: „Unsupported distribution“
**Ursache:** Installer erkennt Distribution nicht.

**Lösung:**
- Manuelle Installation verwenden
- OS-Version prüfen

## 2) Panel nicht erreichbar

### Problem: HTTP 500
**Ursache:** PHP-Fehler oder fehlende ENV

**Lösung:**
- Webserver-/PHP-Logs prüfen
- `.env`/`.env.local` prüfen
- Cache leeren (`php bin/console cache:clear`)

### Problem: 404 auf `/install`
**Ursache:** Document Root falsch gesetzt

**Lösung:**
- Webroot auf `core/public` setzen

## 3) Datenbankfehler

### Problem: `SQLSTATE[HY000]` oder `could not connect`
**Ursache:** DB-Credentials falsch oder DB nicht erreichbar

**Lösung:**
- `DATABASE_URL` prüfen
- DB-Server erreichbar?
- Benutzer-Rechte prüfen

## 4) Agent verbindet nicht

### Problem: Agent offline
**Ursache:** Falscher Token oder API URL

**Lösung:**
- `API_URL` prüfen
- Token neu generieren
- Firewall/Ports prüfen

### Problem: Service läuft nicht
**Ursache:** systemd Service fehlerhaft

**Lösung:**
- `journalctl -u easywi-agent.service` prüfen
- Service-Unit prüfen

## 5) Runner startet nicht

**Ursache:** Fehlende Binary oder falsche Rechte

**Lösung:**
- `chmod +x /usr/local/bin/easywi-runner`
- Pfad prüfen

## 6) Login-Probleme

### Problem: Passwort vergessen
**Lösung:**
- Passwort-Reset über E-Mail anstoßen
- E-Mail-Konfiguration prüfen

### Problem: Admin-Account fehlt
**Lösung:**
- `/install` prüfen (nur beim Setup)
- Admin über DB setzen (Notfall)

## 7) Performance-Probleme

**Ursachen:** Cache deaktiviert, DB langsam

**Lösungen:**
- OPcache aktivieren
- PHP-FPM tuning
- DB-Indexe prüfen

## 8) Updates brechen ab

**Ursache:** Migrationen blockiert

**Lösung:**
- Migrationen erneut ausführen
- Migrationen-Status prüfen

## 9) Support-Daten sammeln

Für Support hilfreich:
- Panel-Version
- PHP-Version
- DB-Version
- Log-Auszüge (nur relevante Fehler)
- `journalctl -u easywi-agent.service -n 200`
