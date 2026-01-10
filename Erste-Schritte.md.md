# Erste Schritte & Grundkonfiguration

Diese Seite zeigt, wie du Easy-Wi NextGen nach der Installation korrekt einrichtest.

## 1) Admin-Account & erstes Login
- `/install` im Browser öffnen
- Admin-Konto anlegen
- Nach Abschluss in die Oberfläche einloggen

## 2) Grundeinstellungen

### A) Basis-Konfiguration
- **Panel-URL** (z. B. `https://panel.example.com`)
- **E-Mail-Absender** (System-Mails, Passwort-Reset)
- **Zeitzone** und **Sprache**

### B) Datenbank prüfen
- Verbindungstest erfolgreich?
- Migrationen sind abgeschlossen?

### C) Webserver/HTTPS
- TLS-Zertifikat installieren (Let’s Encrypt empfohlen)
- HTTP → HTTPS Umleitung aktivieren

## 3) Agenten anbinden

1. **Token im Panel erstellen** (Bootstrap/Agent Token)
2. **Agent installieren** (siehe [Installation](Installation.md))
3. **Agent registrieren** und **Rollen zuweisen**
   - Game / Web / DNS / Mail / DB

## 4) Rollen & Services konfigurieren

### Game-Server
- Standardpfade definieren
- Ressourcenlimits (CPU/RAM) pro Node setzen

### Web-Hosting
- Standard-Templates für vHosts
- PHP-Versionen und Pools definieren

### DNS
- Nameserver & Zonen
- DNS-Provider (falls extern)

### Mail
- SMTP-Relay oder eigener Mailserver
- SPF/DKIM/DMARC prüfen

### Datenbank
- Standard-User und Rechte
- Backup-Strategie definieren

## 5) Benutzer & Rechte
- Teams, Rollen, Rechte sauber strukturieren
- Testuser anlegen
- 2FA aktivieren (falls unterstützt)

## 6) Erste Tests
- Test-Website deployen
- Test-Game-Server starten
- DNS-Eintrag setzen und auflösen

Weiter mit: [Betrieb, Updates & Wartung](Betrieb-Wartung.md)
