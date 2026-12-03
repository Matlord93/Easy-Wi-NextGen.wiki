# Easy-Wi NextGen Wiki (English)

## Purpose
Entry point for operations, development, and API topics of the panel based strictly on implementation found in the repository.

## Table of Contents
- [Changelog](Changelog.en.md)
- [Error Handling](Error-Handling.en.md)
- [API Versioning](API-Versionierung.en.md)
- [API Documentation](API-Dokumentation.en.md)
- [Documentation (Admin/Ops Manual)](Dokumentation.en.md)
- [Shared Storage for gameservers](Shared-Storage.en.md)
  - [Retrofit Shared Storage on an existing node](Shared-Storage-Nachruesten.en.md)
  - [Set up Shared Storage on Hetzner](Shared-Storage-Hetzner.en.md)

## Language
- German: [Home (DE)](Home.md)

---

## Overview
Easy-Wi NextGen consists of a Symfony 8 core (`core/`) and a Go agent (`agent/`). The core uses attribute routing from `core/src/Module/**` and includes modules for gameservers, voice, webspace, mail, DNS, billing, and setup.  
Source: `core/composer.json`, `core/config/routes.yaml`, `core/src/Module/Core/Application/ModuleRegistry.php`, `agent/go.mod`.

## Quickstart: run locally
1. **Install core dependencies**
   ```bash
   cd core
   composer install
   ```
2. **Check install/secrets bootstrap state**
   ```bash
   php bin/console app:setup:env-bootstrap --check-only --no-interaction
   ```
3. **(Optional) ensure DB defaults**
   ```bash
   php bin/console app:settings:ensure-defaults
   ```
4. **Check health endpoint**
   ```bash
   curl -i http://127.0.0.1:8000/system/health
   ```
Source: `scripts/smoke_setup.sh`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`, `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Quickstart: deployment
- **Post-deploy flow (prod):** `composer install --no-dev`, cache clear/warmup, Doctrine migrations.  
  Source: `core/deploy/post-deploy.sh`.
- **Update runner:** job-based update/migrate/rollback with locking, backups and logs.  
  Source: `core/deploy/easywi-core-runner`, `core/config/services.yaml`.

## Where are logs?
- Symfony/Monolog:
  - `var/log/<env>.log`
  - `var/log/files.<env>.log`
  - `var/log/update.<env>.log`
  - `var/log/setup.<env>.log`  
  Source: `core/config/packages/monolog.yaml`.
- Update jobs: `core/srv/update/logs` by default.  
  Source: `core/config/services.yaml`, `core/deploy/easywi-core-runner`.

## API documentation and publishing
- Canonical API contracts live in `docs/api/`; key sources are `core-agent.v1.openapi.yaml`, `openapi-mail-control-plane-v1.yaml`, and `error-envelope.schema.yaml`.
- Publication-ready API wiki pages are [API-Dokumentation](API-Dokumentation.md) and [API Documentation](API-Dokumentation.en.md).
- API changes must always update the OpenAPI/proto/Markdown contract, the German wiki page, the English wiki page, and the changelog.

## Open points / TODO (not derivable from code)
- No dedicated top-level README with a full local full-stack start command (web server/worker) found.
- No repository-defined K8s/Helm/Terraform/Ansible deployment pipeline found.

## Last update
2026-05-11

## How to update?
1. Merge relevant code changes.  
2. Update affected wiki pages (verify source paths).  
3. Re-run smoke checks (`scripts/smoke_setup.sh`, `scripts/smoke.sh`).
