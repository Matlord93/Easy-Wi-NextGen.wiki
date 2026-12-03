# Changelog (Implementierter Stand)

## Zweck
Diese Seite dokumentiert den tatsächlich implementierten Stand des Panels anhand der Repository-Quellen und enthält einen klaren Änderungsblock, was in der aktuellen Dokumentationsrunde erstellt/angepasst wurde.

## Inhaltsverzeichnis
- [Aktueller Funktionsumfang](#aktueller-funktionsumfang)
- [Konkrete Änderungen in dieser Doku-Runde](#konkrete-änderungen-in-dieser-doku-runde)
- [Breaking Changes / Migration](#breaking-changes--migration)
- [Seit wann](#seit-wann)

## Sprache
- Englisch: [Changelog (EN)](Changelog.en.md)

---

## Aktueller Funktionsumfang
### 1) Core-Plattform
- Symfony-8-Core mit PHP `>=8.4`, Doctrine ORM/Migrations, Messenger, Monolog und Security/Validator/Form/Twig Komponenten.  
  Quelle: `core/composer.json`.
- Monolog-Logkanäle sind explizit konfiguriert: `files`, `update`, `setup` sowie main log.  
  Quelle: `core/config/packages/monolog.yaml`.
- Asynchrone Nachrichtenverarbeitung nutzt Transporte `async` und `failed` mit Retry-Strategie (`max_retries: 3`, exponentieller Backoff).  
  Quelle: `core/config/packages/messenger.yaml`.

### 2) Laufzeitkonfiguration & Persistenz
- Datenbankzugang im Runtime-Betrieb wird aus verschlüsselter Konfigurationsdatei geladen (Standardpfad `var/easywi/db.json`), nicht aus statischem `DATABASE_URL` für Prod-Laufzeit.  
  Quelle: `core/src/Infrastructure/Config/DbConfigProvider.php`, `core/config/packages/doctrine.yaml`.
- Setup-Bootstrap erzeugt bei Bedarf `APP_SECRET`, `APP_ENCRYPTION_KEYS`, `APP_ENCRYPTION_ACTIVE_KEY_ID` in `.env.local`.  
  Quelle: `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.

### 3) Modul- und Produktbereiche im Panel
- Modul-Registry enthält: Web Hosting, Mail, DNS, Game, Teamspeak, Teamspeak 6 (Experimental), TS Virtual Servers (Experimental), Billing.  
  Quelle: `core/src/Module/Core/Application/ModuleRegistry.php`.
- Installer-Webflow unter `/install` ist implementiert (Requirements, DB-Verbindung/Privilegien, Initialisierung, Admin-/Site-Daten).  
  Quelle: `core/src/Module/Setup/UI/Controller/InstallController.php`.
- Recovery-Flow unter `/system/recovery/*` ist implementiert (Status, Log, Migration triggern, Rate Limiter/IP-Allowlist).  
  Quelle: `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.

### 4) API-Stand
- API-Versionierung per URL (`/api/v1/...`) ist breit implementiert.
- Parallel existieren Legacy-Routen (`/api/...`) und v1-Routen auf denselben Actions in mehreren Controllern.  
  Quelle: `core/src/Module/Voice/UI/Controller/Api/Ts3InstanceApiController.php`, `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`, `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.
- Agent-v1-Endpunkte sind implementiert (`/api/v1/agent/register`, `/api/v1/agent/bootstrap`, `/api/v1/agent/heartbeat`, `/api/v1/agent/jobs`).  
  Quelle: `core/src/Module/Nodes/UI/Controller/Agent/AgentRegistrationController.php`, `core/src/Module/Nodes/UI/Controller/Agent/AgentBootstrapController.php`, `core/src/Module/PanelCustomer/UI/Controller/Api/AgentApiController.php`.

### 5) Frontend-/Kundenbereich
- Gameserver-Frontend ist in mehreren JS-Apps aufgeteilt (`overview`, `settings`, `tasks`, `backups`, `console`, `addons`, `reinstall`, `instances-list`).  
  Quelle: `core/public/js/gameserver/*.js`.
- Gemeinsamer API-Client setzt `X-Request-ID` und normalisiert Fehlerobjekte inkl. `error_code`, `message`, `request_id`.  
  Quelle: `core/public/js/gameserver/shared/apiClient.js`.

### 6) Agent (Go)
- Agent-Konfiguration erfordert mindestens `agent_id`, `secret`, `api_url`; Defaults für Polling/Heartbeat/Concurrency/File-Handling sind implementiert.  
  Quelle: `agent/internal/config/config.go`.
- CI/Release-Pipelines bauen Linux-/Windows-Binaries und erzeugen Checksummen/Release-Assets.  
  Quelle: `.github/workflows/ci-agent.yml`, `.github/workflows/release-agent.yml`.

## Konkrete Änderungen in dieser Doku-Runde
Die folgenden Wiki-Änderungen wurden durchgeführt:
1. `wiki/Home.md` neu strukturiert mit Purpose, TOC, lokalem/deploy Quickstart und Log-Pfaden.  
2. `wiki/Changelog.md` neu erstellt und auf den tatsächlichen Code-Stand ausgerichtet (Feature-Inventar + Breaking/Migration + Änderungsblock).  
3. `wiki/Error-Handling.md` auf reale Error-Flows (Request-ID, Envelope, Retry/Backoff, Runbooks) umgestellt.  
4. `wiki/API-Versionierung.md` auf konkret implementiertes URL-Versionierungsmodell inkl. Deprecation/Sunset angepasst.  
5. `wiki/Dokumentation.md` als Admin-/Ops-Handbuch ausgebaut (Architektur, Konfiguration, Deployment, Betrieb, Troubleshooting).  
Quelle: `wiki/Home.md`, `wiki/Changelog.md`, `wiki/Error-Handling.md`, `wiki/API-Versionierung.md`, `wiki/Dokumentation.md`.

### 2026-05-11 Dokumentations-/API-Veröffentlichung
- API-Wiki um eine vollständige deutsche und englische API-Dokumentation ergänzt (`API-Dokumentation.md`, `API-Dokumentation.en.md`).
- API-Versionierungsseiten auf die vorhandenen OpenAPI-/Proto-Verträge in `docs/api/` aktualisiert.
- `docs/api/README.md` zweisprachig erweitert und mit Veröffentlichungsworkflow ergänzt.
- Home-Seiten auf die neuen API-Veröffentlichungsseiten und kanonischen API-Verträge verlinkt.

## Breaking Changes / Migration
- Legacy API usage setzt Deprecation-Metadaten:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
  für `/api/*` außer `/api/v1/*`, plus `/agent/*` und `/mail-aliases*`.  
  Quelle: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`.
- Tests bestätigen Header auf Legacy-Routen und keine Header auf v1-Routen.  
  Quelle: `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.
- Deployment-/Update-Skripte führen Doctrine-Migrationen im Lifecycle aus.  
  Quelle: `core/deploy/post-deploy.sh`, `core/deploy/easywi-core-runner`.

## Seit wann
- Repository-Version aktuell: `1.0.0-alpha`.  
  Quelle: `VERSION`.
- Feingranulares Mapping „Feature zu Tag/Release“ ist aus dem Code allein nicht vollständig ableitbar.

## Offene Punkte / TODO (aus Code nicht ableitbar)
- Keine maschinenlesbare Feature-zu-Release-Matrix im Repository vorhanden.
- Keine zentralisierte Release-Notes-Datei im Root-/Core-Bereich gefunden.

## Letzte Aktualisierung
2026-05-11

## Wie aktualisieren?
1. Feature-/API-Codeänderung mergen.  
2. Changelog mit konkreten, quellenbasierten Deltas aktualisieren.  
3. Bei API-Änderungen `wiki/API-Versionierung.md` und `wiki/Error-Handling.md` mitpflegen.
