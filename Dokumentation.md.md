# Dokumentation (Admin-/Ops-Handbuch Panel)

## Zweck
Vollständiges Betriebs- und Administrationshandbuch auf Basis realer Repository-Quellen.

## Inhaltsverzeichnis
- [Architekturüberblick](#architekturüberblick)
- [Lokale Entwicklung](#lokale-entwicklung)
- [Konfiguration](#konfiguration)
- [Deployment](#deployment)
- [Betrieb (Monitoring/Logs)](#betrieb-monitoringlogs)
- [Nutzer-/Rechteverwaltung](#nutzer-rechteverwaltung)
- [Datenbank: Migrationen, Betrieb](#datenbank-migrationen-betrieb)
- [Integrationen](#integrationen)
- [Troubleshooting-Playbook](#troubleshooting-playbook)
- [FAQ + Glossar](#faq--glossar)

## Sprache
- Englisch: [Documentation (EN)](Dokumentation.en.md)

---

## Architekturüberblick
- **Core (Symfony):** Webinterface, Installer, API, Admin-/Customer-UI, Job-Orchestrierung.  
  Quelle: `core/composer.json`, `core/config/routes.yaml`, `core/src/Module/**`.
- **Agent (Go):** polling-basierter Agent, Heartbeat, Jobausführung, Datei-/Status-Dienste.  
  Quelle: `agent/internal/config/config.go`, `agent/cmd/status-agent/main.go`.
- **Update/Recovery:** Shell-Runner + Symfony-Service für Job-Queues, Logs, Backups, Migrationen.  
  Quelle: `core/deploy/easywi-core-runner`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.

## Lokale Entwicklung
1. `cd core && composer install`  
2. DB/Secrets vorbereiten (Installer oder Konsolenkommandos)
3. Secrets prüfen:
   ```bash
   php bin/console app:setup:env-bootstrap --check-only --no-interaction
   ```
4. Health prüfen:
   ```bash
   curl -i http://127.0.0.1:8000/system/health
   ```
Quelle: `core/composer.json`, `scripts/smoke_setup.sh`, `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Konfiguration
### Core `.env`/Service-Parameter (Auszug)
| Key | Beschreibung | Default | Beispiel | Scope |
|---|---|---:|---|---|
| `APP_AGENT_FILE_TIMEOUT_SECONDS` | Timeout Agent File API | `10` | `20` | Core runtime |
| `APP_AGENT_RELEASE_CHANNEL` | Release-Channel Agent | `stable` | `beta` | Update-Checks |
| `APP_CORE_RELEASE_CHANNEL` | Release-Channel Core | `beta` | `stable` | Update-Checks |
| `APP_CORE_UPDATE_JOBS_DIR` | Update-Job-JSON Verzeichnis | `%kernel.project_dir%/srv/update/jobs` | `/var/www/easywi/core/srv/update/jobs` | Update |
| `APP_CORE_UPDATE_LOGS_DIR` | Update-Logs | `%kernel.project_dir%/srv/update/logs` | `/var/log/easywi/update` | Update |
| `APP_CORE_UPDATE_BACKUPS_DIR` | Backup-Ablage | `%kernel.project_dir%/srv/update/backups` | `/var/backups/easywi` | Update |
| `APP_CORE_UPDATE_RUNNER` | Runner-Kommando | `/usr/local/bin/easywi-core-runner` | `/opt/bin/easywi-core-runner` | Update |
| `APP_RECOVERY_ALLOWED_IPS` | Erlaubte Recovery-IP-Liste | `127.0.0.1,::1` | `10.0.0.10,127.0.0.1` | Recovery |
| `APP_AGENT_SERVICE_PORT` | Standard-Agent-Port | `7456` | `7456` | Agent HTTP |

Quelle: `core/config/services.yaml`.

### Secrets/Keys
- `APP_SECRET` wird vom Framework genutzt.
- `APP_ENCRYPTION_KEYS` + `APP_ENCRYPTION_ACTIVE_KEY_ID` werden beim Setup bei Bedarf generiert.

Quelle: `core/config/packages/framework.yaml`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.

### Datenbankkonfiguration
- Runtime-DB-Config wird verschlüsselt in `var/easywi/db.json` verwaltet.
- Pflichtfelder: `host`, `dbname`, `user`; optional u. a. `port`, `password`, `serverVersion`, `charset`.

Quelle: `core/src/Infrastructure/Config/DbConfigProvider.php`, `core/config/packages/doctrine.yaml`.

### Agent-Konfiguration (`agent.conf`)
| Key | Pflicht | Default | Hinweis |
|---|---|---|---|
| `agent_id` | ja | – | Agentkennung |
| `secret` | ja | – | Shared Secret |
| `api_url` | ja | – | Panel API Basis |
| `poll_interval` | nein | `30s` | Job polling |
| `heartbeat_interval` | nein | `60s` | Heartbeat |
| `max_concurrency` | nein | `max(2, CPU)` | Workerlimit |
| `service_listen` | nein | `0.0.0.0:7456` | Agent Service |
| `file_base_dir`/`file_base_dirs` | nein | `/home`, `/var/www` | Dateijails |

Quelle: `agent/internal/config/config.go`.

Die Pfade für gemeinsam genutzte Gameserver-Builds und ihre Prüfung im Panel findest du unter [Shared Storage](Shared-Storage.md). Für vorhandene Nodes nutze die [Anleitung zum Nachrüsten](Shared-Storage-Nachruesten.md).

## Deployment
- **Post-Deploy Script:** composer install (no-dev), cache clear, migrations, cache warmup, permissions.  
  Quelle: `core/deploy/post-deploy.sh`.
- **Update Runner (`easywi-core-runner`):**
  - Jobtypen: `update`, `migrate`, `both`, `rollback`
  - Erstellt Backups via `rsync`
  - Führt optional `doctrine:migrations:migrate` aus
  - Schreibt status/exitCode in Job-JSON
  Quelle: `core/deploy/easywi-core-runner`.

## Betrieb (Monitoring/Logs)
- Panel Health: `GET /system/health` (DB-Status, Setup-Lock, Encryption-Key, Migrationen, Agent/File-API-Probes, Versioninfo).  
  Quelle: `core/src/Module/Core/UI/Controller/SystemHealthController.php`.
- Smoke Scripts:
  - `scripts/smoke_setup.sh` (env bootstrap, token check, migration status)
  - `scripts/smoke.sh` (panel/agent reachability, units, heartbeat freshness)

## Nutzer-/Rechteverwaltung
- Rollenprüfung im Recovery-Pfad: Superadmin oder erlaubte IPs (`APP_RECOVERY_ALLOWED_IPS`).  
  Quelle: `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.
- Panel-User-/Admin-Controller vorhanden (z. B. AdminUser, AdminUserManagement).  
  Quelle: `core/src/Module/PanelAdmin/UI/Controller/Admin/AdminUserController.php`, `core/src/Module/PanelAdmin/UI/Controller/Admin/AdminUserManagementController.php`.

## Datenbank: Migrationen, Betrieb
- Migrationen unter `core/migrations`.
- Deployment/Recovery nutzen Doctrine-Migrations-Kommandos.

Quelle: `core/migrations/*`, `core/deploy/post-deploy.sh`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## Integrationen
- GitHub-basierte Update/Release-Prüfung und Workflow-Dispatch über konfigurierte Repositories/Tokens.
- UniFi-Integration mit eigener API-Client/Sync-Logik.

UniFi-Portänderungen werden innerhalb derselben Datenbanktransaktion in `unifi_sync_requests` vorgemerkt und erst nach dem Commit verarbeitet. Vor dem Einsatz müssen die Migrationen `Version20261117190000` (Outbox) und `Version20261117191000` (Löschen ausschließlich instanzeigener Portzuweisungen per Fremdschlüssel) eingespielt werden. Die Outbox enthält absichtlich keinen Fremdschlüssel auf Instanzen, damit auch nach deren Löschung die zugehörigen Routerregeln entfernt werden können.

Der vorhandene zentrale Scheduler verarbeitet die Aufgabe `unifi.ports.sync` minütlich. Für eine unmittelbare Verarbeitung steht `php bin/console app:unifi:drain-sync --limit=20` im Verzeichnis `core` bereit. Ein zusätzlicher Messenger-Worker ist dafür nicht erforderlich; auch bei `MESSENGER_TRANSPORT_DSN=sync://` erfolgen keine Routeraufrufe während eines Doctrine-Flushs. Fehlversuche bleiben mit exponentiellem Backoff (30 Sekunden bis eine Stunde) erhalten und werden protokolliert. Ist UniFi deaktiviert, bleiben Änderungen zur späteren Verarbeitung vorgemerkt und werden als zurückgestellt statt als angewendet gezählt.

Automatische instanzbezogene Verarbeitung betrifft ausschließlich `PANEL-{Instanz-ID}-...`-Regeln. Manuelle UniFi-Regeln, unabhängige Routerregeln und Regeln anderer Instanzen bleiben dabei erhalten. Manuelle und globale Vorschau-/Synchronisierungsfunktionen bleiben verfügbar.

Quelle: `core/config/services.yaml`, `core/src/Module/Unifi/Application/UnifiApiClient.php`, `core/src/Module/Unifi/Application/UnifiPortSyncService.php`.

## Troubleshooting-Playbook
- **Panel down:** `/system/health` aufrufen, `var/log/*.log` prüfen, DB-Config-Datei prüfen.
- **Agent jobs hängen:** Agent health (`:8087/healthz`) + Heartbeat in DB + Queue/Backoff prüfen.
- **Update fehlgeschlagen:** `srv/update/logs/<job>.log` prüfen, ggf. `rollback` Job.
- **Recovery-Mode:** `/system/recovery/database` und Migrationsstatus einsehen.

Quelle: `core/src/Module/Core/UI/Controller/SystemHealthController.php`, `scripts/smoke.sh`, `core/deploy/easywi-core-runner`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## FAQ + Glossar
- **Panel/Core:** Symfony-Webanwendung in `core/`.
- **Agent:** Go-Dienst für Node-nahe Ausführung.
- **Update-Job:** JSON-definierter Auftrag im `srv/update/jobs` Verzeichnis.
- **Legacy API:** `/api/*` ohne `/api/v1/*` mit Deprecation/Sunset-Header.

## Offene Punkte / TODO (aus Code nicht ableitbar)
- Kein dokumentierter Backup/Restore-Prozess für Datenbank-Dumps außerhalb des Update-Runners.
- Keine Alerting-Regeln (z. B. Prometheus/Grafana) im Repo gefunden.
- Keine K8s/Helm/Terraform/Ansible-Artefakte gefunden.

## Letzte Aktualisierung
2026-02-23

## Wie aktualisieren?
1. Änderungen in Deploy-/Config-/Controller-Code identifizieren.  
2. Konfigurationstabellen und Runbooks aktualisieren.  
3. Smoke-Skripte erneut ausführen und Ergebnisse notieren.
