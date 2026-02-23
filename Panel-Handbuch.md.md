# Panel-Handbuch

Dieses Handbuch beschreibt die wichtigsten Bereiche des Panels und die typischen Abläufe im Tagesgeschäft.

## 1) Dashboard & Überblick
- Zeigt den Systemstatus, wichtige Hinweise und offene Aktionen.
- Prüfe hier zuerst:
  - Agent-Status
  - Job-/Queue-Status
  - Systemmeldungen nach Updates

## 2) Benutzer, Rollen und Rechte
- Benutzer mit minimal nötigen Rechten anlegen (**Least Privilege**).
- Rollen sauber trennen:
  - **Admin**: globale Konfiguration
  - **Support**: Einsicht + begrenzte Aktionen
  - **Kunde**: nur eigene Instanzen
- API-Tokens nur mit klar definiertem Scope vergeben.

## 3) Nodes / Agenten verwalten
- Für jede Node:
  - korrekte API-URL
  - gültiger Agent-Token
  - passende Rollen (Game/Web/DNS/Mail/DB)
- Nach Änderungen immer testen:
  - Agent online?
  - Berechtigungen korrekt?
  - Beispielaktion ausführbar?

## 4) Gameserver-Verwaltung
Typischer Ablauf:
1. Template prüfen oder hinzufügen.
2. Node + Ressourcenlimit definieren.
3. Instanz erstellen.
4. Start/Stop/Restart testen.
5. Backup/Restore testen.

Empfehlung:
- Einheitliche Pfad- und Namenskonventionen nutzen.
- Vor großen Änderungen Snapshot oder Backup erstellen.

## 5) TeamSpeak (TS3/TS6)
- TS3 produktiv nutzbar, TS6 ggf. als experimentell markieren.
- Vor Freigabe pro Node prüfen:
  - Ports
  - DNS
  - Startparameter

## 6) Webspace / Hosting
- VHost-Templates versionieren und standardisieren.
- PHP-Versionen pro Angebot klar definieren.
- SSL/TLS standardmäßig aktivieren.

## 7) Datenbanken
- Datenbanken nur über Rollen und Ownership-Konzept vergeben.
- Regelmäßige Prüfungen:
  - Verwaiste DBs
  - Überprovisionierte Rechte
  - Backup-Fähigkeit (Restore-Test)

## 8) Rechnungen, Zahlungen, Abrechnung
- Zahlungsanbieter nur nach Testlauf aktiv schalten.
- Webhooks überwachen und fehlerhafte Zustände dokumentieren.
- Für Support klare Prozesskette definieren:
  1. Zahlungseingang
  2. Buchungsstatus
  3. Provisionierung

## 9) Empfohlener Admin-Tagesablauf
1. Dashboard prüfen
2. Agenten-/Job-Status prüfen
3. Fehlerlog-Sichtung
4. Backups prüfen
5. Offene Kundentickets gegenprüfen

## 10) Vorlagen für Standardprozesse
- **Neue Node onboarden**
  - Agent installieren
  - Token setzen
  - Rolle zuweisen
  - Healthcheck durchführen
- **Neue Produktvorlage ausrollen**
  - Template erstellen
  - Testinstanz aufsetzen
  - Update-/Rollback-Szenario prüfen

Weiter mit [Betrieb & Wartung](Betrieb-Wartung.md) und [Fehlerbehebung](Fehlerbehebung.md).
