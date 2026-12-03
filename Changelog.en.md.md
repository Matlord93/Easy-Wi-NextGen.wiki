# Changelog (Implemented State)

## Purpose
This page documents the actually implemented panel state from repository sources and includes a clear change block describing what was created/updated in the current documentation iteration.

## Table of Contents
- [Current Feature Set](#current-feature-set)
- [Concrete Changes in This Documentation Iteration](#concrete-changes-in-this-documentation-iteration)
- [Breaking Changes / Migration](#breaking-changes--migration)
- [Since when](#since-when)

## Language
- German: [Changelog (DE)](Changelog.md)

---

## Current Feature Set
### 1) Core platform
- Symfony 8 core with PHP `>=8.4`, Doctrine ORM/migrations, Messenger, Monolog, and Security/Validator/Form/Twig components.  
  Source: `core/composer.json`.
- Explicit Monolog channels: `files`, `update`, `setup`, plus the main log handler.  
  Source: `core/config/packages/monolog.yaml`.
- Asynchronous processing via `async` and `failed` transports with retry/backoff configuration (`max_retries: 3`).  
  Source: `core/config/packages/messenger.yaml`.

### 2) Runtime configuration & persistence
- Runtime DB credentials are loaded from an encrypted configuration file (default `var/easywi/db.json`) rather than static production `DATABASE_URL`.  
  Source: `core/src/Infrastructure/Config/DbConfigProvider.php`, `core/config/packages/doctrine.yaml`.
- Setup bootstrap auto-populates `APP_SECRET`, `APP_ENCRYPTION_KEYS`, and `APP_ENCRYPTION_ACTIVE_KEY_ID` when missing.  
  Source: `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.

### 3) Panel module/product areas
- Module registry includes: Web Hosting, Mail, DNS, Game, Teamspeak, Teamspeak 6 (experimental), TS Virtual Servers (experimental), Billing.  
  Source: `core/src/Module/Core/Application/ModuleRegistry.php`.
- Installer flow at `/install` is implemented (requirements, DB connectivity/privilege checks, initialization, admin/site data).  
  Source: `core/src/Module/Setup/UI/Controller/InstallController.php`.
- Recovery flow at `/system/recovery/*` is implemented (status/log endpoints, migration trigger, rate limiter/IP allowlist).  
  Source: `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.

### 4) API status
- URL versioning with `/api/v1/...` is broadly implemented.
- Legacy and v1 routes coexist on the same actions across several controllers.  
  Source: `core/src/Module/Voice/UI/Controller/Api/Ts3InstanceApiController.php`, `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`, `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.
- Agent v1 endpoints are implemented (`/api/v1/agent/register`, `/api/v1/agent/bootstrap`, `/api/v1/agent/heartbeat`, `/api/v1/agent/jobs`).  
  Source: `core/src/Module/Nodes/UI/Controller/Agent/AgentRegistrationController.php`, `core/src/Module/Nodes/UI/Controller/Agent/AgentBootstrapController.php`, `core/src/Module/PanelCustomer/UI/Controller/Api/AgentApiController.php`.

### 5) Frontend/customer side
- Gameserver frontend is split into dedicated apps (`overview`, `settings`, `tasks`, `backups`, `console`, `addons`, `reinstall`, `instances-list`).  
  Source: `core/public/js/gameserver/*.js`.
- Shared API client injects `X-Request-ID` and normalizes error objects with `error_code`, `message`, and `request_id`.  
  Source: `core/public/js/gameserver/shared/apiClient.js`.

### 6) Agent (Go)
- Agent config requires `agent_id`, `secret`, `api_url`; defaults for polling/heartbeat/concurrency/file handling are implemented in code.  
  Source: `agent/internal/config/config.go`.
- CI/release workflows build Linux/Windows binaries and publish checksums/release assets.  
  Source: `.github/workflows/ci-agent.yml`, `.github/workflows/release-agent.yml`.

## Concrete Changes in This Documentation Iteration
The following wiki changes were applied:
1. `wiki/Home.md` was restructured with purpose, TOC, local/deploy quickstart, and log locations.  
2. `wiki/Changelog.md` was created and aligned to the implemented code state (feature inventory + breaking/migration + concrete change block).  
3. `wiki/Error-Handling.md` was rewritten around actual error flows (request IDs, response envelopes, retry/backoff, runbooks).  
4. `wiki/API-Versionierung.md` was updated to the implemented URL versioning model with deprecation/sunset behavior.  
5. `wiki/Dokumentation.md` was expanded into an admin/ops manual (architecture, configuration, deployment, operations, troubleshooting).  
Source: `wiki/Home.md`, `wiki/Changelog.md`, `wiki/Error-Handling.md`, `wiki/API-Versionierung.md`, `wiki/Dokumentation.md`.

### 2026-05-11 Documentation/API publication
- Added complete German and English API wiki documentation (`API-Dokumentation.md`, `API-Dokumentation.en.md`).
- Updated API versioning pages to reflect the existing OpenAPI/proto contracts in `docs/api/`.
- Expanded `docs/api/README.md` bilingually and added a publishing workflow.
- Linked the home pages to the new API publication pages and canonical API contracts.

## Breaking Changes / Migration
- Gameserver systemd unit generation no longer emits `StandardInput=pipe` for `gs-{id}.service` units (older systemd versions may reject this specifier). Command input continues via wrapper socket (`--command-socket /run/easywi/instances/{id}/console.sock`).  
  **Migration note:** regenerate units (or remove `StandardInput=pipe` manually), then run `systemctl daemon-reload` and restart affected gameserver services.  
  Source: `agent/cmd/agent/instance.go`, `agent/cmd/agent/systemd_template_test.go`.
- Legacy API usage triggers deprecation metadata:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
  for `/api/*` except `/api/v1/*`, plus `/agent/*` and `/mail-aliases*`.  
  Source: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`.
- Test coverage confirms headers are present on legacy routes and absent on v1 routes.  
  Source: `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.
- Deployment/update scripts execute Doctrine migrations as part of the operational lifecycle.  
  Source: `core/deploy/post-deploy.sh`, `core/deploy/easywi-core-runner`.

## Since when
- Repository version currently states `1.0.0-alpha`.  
  Source: `VERSION`.
- Fine-grained “feature to tag/release” mapping is not fully derivable from code alone.

## Open points / TODO (not derivable from code)
- No machine-readable feature-to-release matrix exists in the repository.
- No centralized release-notes file was found in root/core scope.

## Last update
2026-05-11

## How to update?
1. Merge feature/API code change.  
2. Update this changelog with concrete, source-backed deltas.  
3. If APIs changed, also update `wiki/API-Versionierung.md` and `wiki/Error-Handling.md`.
