# Changelog – Beta V1.0-Pre

> Stand dieser Seite: Beta-Linie **V1.0-Pre**.  
> Ziel: Ein zentraler Überblick über bereits integrierte Kernfunktionen und Verbesserungen.

## Highlights
- Modernisierte Panel-Basis mit klarer Modulstruktur.
- Agent-/Orchestrator-Fokus für automatisierte Provisionierung.
- Ausbau von Gameserver-, Webspace-, DNS-, Mail- und Datenbank-Workflows.
- Verbesserte Betriebsfähigkeit (Update-/Recovery-/Runbook-Ansätze).

## Bereits enthaltene Funktionsbereiche

### 1) Core & Plattform
- Symfony-basierte Core-Anwendung mit modularen Konfigurationspaketen.
- Datenbankmigrationen und strukturierter Deploy-/Update-Workflow.
- Sicherheits- und Validierungsbausteine für zentrale Flows.

### 2) Agent & Orchestrierung
- Agent-Dienste für zentrale Verwaltungsaufgaben (u. a. Instanzen, Dateien, Backups, DNS, DB).
- Job-basierte Ausführung für reproduzierbare Serveraktionen.
- Health-/Status-Endpunkte und Diagnose-Unterstützung.

### 3) Gameserver & Voice
- Provisionierung und Verwaltung von Gameserver-Instanzen.
- Template-basierte Konfiguration für Spieleserver.
- TeamSpeak-Integrationen (TS3, TS6 im experimentellen Kontext).

### 4) Hosting-Module
- Webspace-Verwaltung inkl. Konfigurations-/Datei-Operationen.
- DNS- und Mail-Domain-/Mailbox-Verwaltung.
- Datenbank-Workflows für MariaDB/PostgreSQL.

### 5) Betrieb, Sicherheit, Qualität
- Update- und Recovery-Mechaniken inkl. Checklisten/Runbook-Ansätzen.
- Sicherheitsrelevante Leitlinien (Hardening, Rollen, Token, TLS).
- Testabdeckung in Kernbereichen (Unit-/Integrations-/Smoke-nahe Flows).

## Geplante Pflege ab jetzt
- Diese Seite wird bei jeder funktionalen Änderung in der Beta-Linie fortgeführt.
- Empfohlenes Schema pro Eintrag:
  - **Datum**
  - **Bereich** (Core/Agent/Panel/...)
  - **Änderung**
  - **Auswirkung**


```
