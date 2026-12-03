# Easy-Wi NextGen Wiki (Deutsch)

## Zweck
Einstiegspunkt für Betrieb, Entwicklung und API-Themen des Panels auf Basis der im Repository tatsächlich vorhandenen Implementierung.

## Inhaltsverzeichnis
- [Changelog](Changelog.md)
- [Error-Handling](Error-Handling.md)
- [API-Versionierung](API-Versionierung.md)
- [API-Dokumentation](API-Dokumentation.md)
- [Dokumentation (Admin/Ops-Handbuch)](Dokumentation.md)
- [Shared Storage für Gameserver](Shared-Storage.md)
  - [Shared Storage auf einem bestehenden Node nachrüsten](Shared-Storage-Nachruesten.md)
  - [Shared Storage bei Hetzner einrichten](Shared-Storage-Hetzner.md)

## Sprache
- Englisch: [Home (EN)](Home.en.md)

---

## Kurzüberblick
Easy-Wi NextGen besteht aus einem Symfony-8-Core (`core/`) und einem Go-Agenten (`agent/`). Der Core nutzt Attribut-Routing über `core/src/Module/**` und integriert u. a. Gameserver-, Voice-, Webspace-, Mail-, DNS-, Billing- und Setup-Module.  
Quelle: `core/composer.json`, `core/config/routes.yaml`, `core/src/Module/Core/Application/ModuleRegistry.php`, `agent/go.mod`.

## Quickstart: lokal starten
1. **Core-Abhängigkeiten installieren**
   ```bash
   cd core
   composer install
   ```
   Quelle: `core/composer.json` (Scripts/Dependencies).
2. **Installations-/Secrets-Status prüfen**
   ```bash
   php bin/console app:setup:env-bootstrap --check-only --no-interaction
   ```
   Quelle: `scripts/smoke_setup.sh`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.
3. **(Optional) Defaults in DB sicherstellen**
   ```bash
   php bin/console app:settings:ensure-defaults
   ```
   Quelle: `scripts/smoke_setup.sh`, `core/src/Module/Core/Command/SettingsEnsureDefaultsCommand.php`.
4. **Health prüfen**
   ```bash
   curl -i http://127.0.0.1:8000/system/health
   ```
   Quelle: `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Quickstart: Deployment
- **Post-Deploy-Prozess (prod):** `composer install --no-dev`, Cache clear/warmup, Doctrine-Migrationen.  
  Quelle: `core/deploy/post-deploy.sh`.
- **Update-Runner:** Job-basiertes Update/Migrate/Rollback inkl. Locking, Backup (`srv/update/backups`), Logs (`srv/update/logs`).  
  Quelle: `core/deploy/easywi-core-runner`, `core/config/services.yaml`.

## Wo finde ich Logs?
- Symfony/Monolog:
  - `var/log/<env>.log`
  - `var/log/files.<env>.log`
  - `var/log/update.<env>.log`
  - `var/log/setup.<env>.log`  
  Quelle: `core/config/packages/monolog.yaml`.
- Update-Jobs: `core/srv/update/logs` (Default über DI-Parameter).  
  Quelle: `core/config/services.yaml`, `core/deploy/easywi-core-runner`.

## API-Dokumentation und Veröffentlichung
- Kanonische API-Verträge liegen unter `docs/api/`; wichtigste Quellen sind `core-agent.v1.openapi.yaml`, `openapi-mail-control-plane-v1.yaml` und `error-envelope.schema.yaml`.
- Die veröffentlichungsfertigen Wiki-Seiten für die API sind [API-Dokumentation](API-Dokumentation.md) und [API Documentation](API-Dokumentation.en.md).
- Änderungen an APIs müssen immer in OpenAPI/Proto/Markdown-Vertrag, deutscher Wiki-Seite, englischer Wiki-Seite und Changelog nachgezogen werden.

## Offene Punkte / TODO (aus Code nicht ableitbar)
- Keine dedizierte Top-Level-README für lokales Full-Stack-Startkommando (Webserver/Worker) vorhanden.
- Keine im Repo definierte K8s/Helm/Terraform/Ansible-Deployment-Pipeline gefunden.

## Letzte Aktualisierung
2026-05-11

## Wie aktualisieren?
1. Relevante Codeänderung mergen.  
2. Betroffene Wiki-Seiten aktualisieren (Quellenpfade prüfen).  
3. Smoke-Checks (`scripts/smoke_setup.sh`, `scripts/smoke.sh`) erneut ausführen.
