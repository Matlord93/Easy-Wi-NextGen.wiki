# Documentation (Admin/Ops Manual)

## Purpose
Complete operations and administration manual based on real repository sources.

## Table of Contents
- [Architecture overview](#architecture-overview)
- [Local development](#local-development)
- [Configuration](#configuration)
- [Deployment](#deployment)
- [Operations (monitoring/logs)](#operations-monitoringlogs)
- [User/permission management](#userpermission-management)
- [Database: migrations and operations](#database-migrations-and-operations)
- [Integrations](#integrations)
- [Troubleshooting playbook](#troubleshooting-playbook)
- [FAQ + glossary](#faq--glossary)

## Language
- German: [Dokumentation (DE)](Dokumentation.md)

---

## Architecture overview
- **Core (Symfony):** web interface, installer, API, admin/customer UI, job orchestration.  
  Source: `core/composer.json`, `core/config/routes.yaml`, `core/src/Module/**`.
- **Agent (Go):** polling-based agent, heartbeat, job execution, file/status services.  
  Source: `agent/internal/config/config.go`, `agent/cmd/status-agent/main.go`.
- **Update/recovery:** shell runner + Symfony service for job queues, logs, backups, migrations.  
  Source: `core/deploy/easywi-core-runner`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.

## Local development
1. `cd core && composer install`  
2. Prepare DB/secrets (installer or console commands)
3. Check secrets bootstrap:
   ```bash
   php bin/console app:setup:env-bootstrap --check-only --no-interaction
   ```
4. Check health endpoint:
   ```bash
   curl -i http://127.0.0.1:8000/system/health
   ```
Source: `core/composer.json`, `scripts/smoke_setup.sh`, `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Configuration
### Core `.env`/service parameters (excerpt)
| Key | Description | Default | Example | Scope |
|---|---|---:|---|---|
| `APP_AGENT_FILE_TIMEOUT_SECONDS` | Agent file API timeout | `10` | `20` | Core runtime |
| `APP_AGENT_RELEASE_CHANNEL` | Agent release channel | `stable` | `beta` | Update checks |
| `APP_CORE_RELEASE_CHANNEL` | Core release channel | `beta` | `stable` | Update checks |
| `APP_CORE_UPDATE_JOBS_DIR` | Update job JSON directory | `%kernel.project_dir%/srv/update/jobs` | `/var/www/easywi/core/srv/update/jobs` | Update |
| `APP_CORE_UPDATE_LOGS_DIR` | Update logs directory | `%kernel.project_dir%/srv/update/logs` | `/var/log/easywi/update` | Update |
| `APP_CORE_UPDATE_BACKUPS_DIR` | Update backup directory | `%kernel.project_dir%/srv/update/backups` | `/var/backups/easywi` | Update |
| `APP_CORE_UPDATE_RUNNER` | Runner command | `/usr/local/bin/easywi-core-runner` | `/opt/bin/easywi-core-runner` | Update |
| `APP_RECOVERY_ALLOWED_IPS` | Allowed recovery IP list | `127.0.0.1,::1` | `10.0.0.10,127.0.0.1` | Recovery |
| `APP_AGENT_SERVICE_PORT` | Default agent service port | `7456` | `7456` | Agent HTTP |

Source: `core/config/services.yaml`.

### Secrets/keys
- `APP_SECRET` is used by the framework.
- `APP_ENCRYPTION_KEYS` + `APP_ENCRYPTION_ACTIVE_KEY_ID` are generated during setup if missing.

Source: `core/config/packages/framework.yaml`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.

### Database configuration
- Runtime DB config is encrypted and stored in `var/easywi/db.json`.
- Required fields: `host`, `dbname`, `user`; optional fields include `port`, `password`, `serverVersion`, `charset`.

Source: `core/src/Infrastructure/Config/DbConfigProvider.php`, `core/config/packages/doctrine.yaml`.

### Agent configuration (`agent.conf`)
| Key | Required | Default | Notes |
|---|---|---|---|
| `agent_id` | yes | – | Agent identifier |
| `secret` | yes | – | Shared secret |
| `api_url` | yes | – | Panel API base URL |
| `poll_interval` | no | `30s` | Job polling |
| `heartbeat_interval` | no | `60s` | Heartbeat |
| `max_concurrency` | no | `max(2, CPU)` | Worker limit |
| `service_listen` | no | `0.0.0.0:7456` | Agent service endpoint |
| `file_base_dir`/`file_base_dirs` | no | `/home`, `/var/www` | File jail roots |

Source: `agent/internal/config/config.go`.

See [Shared Storage](Shared-Storage.en.md) for gameserver storage paths and the checks available in the panel. Use the [retrofit guide](Shared-Storage-Nachruesten.en.md) for existing nodes.

## Deployment
- **Post-deploy script:** composer install (no-dev), cache clear, migrations, cache warmup, permissions.  
  Source: `core/deploy/post-deploy.sh`.
- **Update runner (`easywi-core-runner`):**
  - Job types: `update`, `migrate`, `both`, `rollback`
  - Creates backups via `rsync`
  - Optionally executes `doctrine:migrations:migrate`
  - Writes status/exitCode into job JSON
  Source: `core/deploy/easywi-core-runner`.

## Operations (monitoring/logs)
- Panel health endpoint: `GET /system/health` (DB status, setup lock, encryption key, migration info, agent/file API probes, version info).  
  Source: `core/src/Module/Core/UI/Controller/SystemHealthController.php`.
- Smoke scripts:
  - `scripts/smoke_setup.sh` (env bootstrap, token check, migration status)
  - `scripts/smoke.sh` (panel/agent reachability, units, heartbeat freshness)

## User/permission management
- Recovery authorization checks: superadmin role or allowlisted IPs (`APP_RECOVERY_ALLOWED_IPS`).  
  Source: `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`, `core/config/services.yaml`.
- Admin user management controllers exist (for example AdminUser, AdminUserManagement).  
  Source: `core/src/Module/PanelAdmin/UI/Controller/Admin/AdminUserController.php`, `core/src/Module/PanelAdmin/UI/Controller/Admin/AdminUserManagementController.php`.

## Database: migrations and operations
- Migrations are located under `core/migrations`.
- Deployment/recovery flows use Doctrine migration commands.

Source: `core/migrations/*`, `core/deploy/post-deploy.sh`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## Integrations
- GitHub-based update/release checks and workflow dispatch via configured repositories/tokens.
- UniFi integration with dedicated API client/sync logic.

Source: `core/config/services.yaml`, `core/src/Module/Unifi/Application/UnifiApiClient.php`, `core/src/Module/Unifi/Application/UnifiPortSyncService.php`.

## Troubleshooting playbook
- **Panel down:** call `/system/health`, inspect `var/log/*.log`, verify DB config file.
- **Agent jobs stuck:** check agent health (`:8087/healthz`), DB heartbeat freshness, queue/backoff behavior.
- **Update failed:** inspect `srv/update/logs/<job>.log`, run rollback job if needed.
- **Recovery mode:** use `/system/recovery/database` and inspect migration status.

Source: `core/src/Module/Core/UI/Controller/SystemHealthController.php`, `scripts/smoke.sh`, `core/deploy/easywi-core-runner`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## FAQ + glossary
- **Panel/Core:** Symfony web application in `core/`.
- **Agent:** Go service for node-side execution.
- **Update job:** JSON-defined operation in `srv/update/jobs`.
- **Legacy API:** `/api/*` without `/api/v1/*`, marked by deprecation/sunset headers.

## Open points / TODO (not derivable from code)
- No documented backup/restore process for DB dumps outside the update runner.
- No alerting rules (for example Prometheus/Grafana) found in repository.
- No K8s/Helm/Terraform/Ansible artifacts found in repository.

## Last update
2026-02-23

## How to update?
1. Identify code changes in deploy/config/controller layers.  
2. Update configuration tables and runbooks.  
3. Re-run smoke scripts and record results.
