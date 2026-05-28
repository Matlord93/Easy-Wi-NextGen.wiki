# Changelog – Beta Version 1.0.0

## Purpose
This page documents the current state of the panel for **Beta Version 1.0.0**.

Because the previous dev version was not officially released, **Beta Version 1.0.0** is considered the first public and official beta version. This changelog is therefore not meant as a comparison with an older public version, but as a complete list of the currently included feature set.

## Table of Contents
- [Release Notice](#release-notice)
- [Current Feature Scope](#current-feature-scope)
- [System Areas](#system-areas)
- [Breaking Changes / Migration](#breaking-changes--migration)
- [Technical State](#technical-state)
- [Last Updated](#last-updated)
- [Maintenance Note](#maintenance-note)

## Language
- German: [Changelog (DE)](Changelog-Beta-V1.0.md)

---

## Release Notice

- **Version:** Beta Version 1.0.0
- **Release type:** First official public beta version
- **Previous dev version:** not officially released
- **Meaning:** This version is the starting point for all future public changelogs.

---

# Current Feature Scope

## 1) Core Platform

- Symfony 8 core with PHP `>=8.4`.
- Doctrine ORM and Doctrine Migrations integrated.
- Symfony Messenger integrated for asynchronous processing.
- Monolog integrated for structured logging.
- Security, Validator, Form and Twig components integrated.
- Modular panel structure as the foundation for hosting, game server, voice, mail, DNS, database and billing functionality.
- Central error handling and validation for important system workflows.
- Foundation created for future stable releases.

---

## 2) Logging & Error Diagnostics

- Dedicated Monolog channels are available for different system areas.
- Configured log channels include:
  - `files`
  - `update`
  - `setup`
  - main log
- Error objects are normalized in the frontend.
- Request IDs are set in the game server frontend via `X-Request-ID`.
- Error responses contain structured information such as:
  - `error_code`
  - `message`
  - `request_id`
- Improved diagnostics for installation, update, job and API issues.

---

## 3) Messenger, Jobs & Queue

- Asynchronous message processing through Symfony Messenger.
- `async` and `failed` transports are configured.
- Retry strategy with `max_retries: 3` and exponential backoff.
- Job-based execution for reproducible server actions.
- Foundation for installation, update, backup, restore, DNS, mail, database and instance actions.
- Failed jobs can be traced through the failed transport.
- Job and queue status are relevant for operations and are planned within the panel/dashboard concept.

---

## 4) Runtime Configuration & Persistence

- Database access during runtime is loaded from an encrypted configuration file.
- Default path for database configuration: `var/easywi/db.json`.
- Production runtime does not rely exclusively on a static `DATABASE_URL`.
- Setup bootstrap creates important environment values in `.env.local` when required.
- Automatically generated values include:
  - `APP_SECRET`
  - `APP_ENCRYPTION_KEYS`
  - `APP_ENCRYPTION_ACTIVE_KEY_ID`
- Encryption and configuration foundation prepared for production-like installations.

---

## 5) Setup and Installer System

- Installer web flow implemented under `/install`.
- Installation checks for system requirements are available.
- Database connection and database privileges are checked in the installer.
- System initialization through the installer is prepared.
- Admin and site data can be created during the setup process.
- Setup bootstrap creates required secrets and encryption values.
- Foundation for a simple first installation of the beta version.

---

## 6) Update System

- Update system prepared as its own system area.
- Dedicated `update` log channel available.
- Deployment and update scripts execute Doctrine migrations during the lifecycle.
- Update and recovery workflows are planned for operations.
- System messages after updates are planned in the dashboard/operations concept.
- Foundation created for controlled panel updates.
- Update/rollback scenarios are planned as a standard process for new product templates.
- GitHub-release-based download and update logic is prepared for selected components.
- TeamSpeak 6 update functionality is already integrated.

---

## 7) Recovery System

- Recovery flow implemented under `/system/recovery/*`.
- Recovery status can be queried.
- Recovery logs can be used.
- Migrations can be triggered through the recovery flow.
- Rate limiter and IP allowlist are planned for recovery functions.
- Foundation for restoration and maintenance after failed updates or migration issues.

---

## 8) Module and Product Areas

The module registry contains the following areas:

- Web Hosting
- Mail
- DNS
- Game
- Teamspeak
- Teamspeak 6 Experimental
- TS Virtual Servers Experimental
- Billing

This prepares the central product areas for hosting, game server, voice and billing functions in the beta version.

---

## 9) API Versioning

- API versioning by URL is implemented.
- Current standard path: `/api/v1/...`.
- Legacy routes under `/api/...` exist in parallel with v1 routes.
- Several controllers use legacy and v1 routes on the same actions.
- Deprecation metadata for legacy routes is prepared.
- v1 routes do not receive legacy deprecation headers.

---

## 10) Agent v1 API

The following Agent v1 endpoints are implemented:

- `/api/v1/agent/register`
- `/api/v1/agent/bootstrap`
- `/api/v1/agent/heartbeat`
- `/api/v1/agent/jobs`

This provides the foundation for agent registration, bootstrap, heartbeats and job retrieval.

---

## 11) Agent System

- Go-based agent available.
- Agent configuration requires at least:
  - `agent_id`
  - `secret`
  - `api_url`
- Defaults for polling, heartbeat, concurrency and file handling are implemented.
- Agents serve as the foundation for automated server actions.
- Agents can be used for central tasks such as instances, files, backups, DNS and databases.
- CI and release pipelines build Linux and Windows binaries.
- Checksums and release assets are generated for agent releases.

---

## 12) Nodes & Agent Management

- Node and agent management is planned as an operations area.
- Nodes can receive roles for different tasks, including:
  - Game
  - Web
  - DNS
  - Mail
  - Database
- Agent API URL and agent token are part of node communication.
- Health checks and status checks for agents are planned.
- Foundation for decentralized provisioning across multiple nodes.
- Example actions for checking node functionality are planned.

---

## 13) Dashboard & Operations Overview

- Dashboard planned as the central entry point for admins.
- Display of system status, agent status and job/queue status is planned.
- System messages after updates can be considered there.
- Dashboard serves as the foundation for daily admin checks.
- Operational routines focus on:
  - checking the dashboard
  - checking agent status
  - checking job status
  - checking error logs
  - checking backups

---

## 14) Users, Roles & Permissions

- User management is planned as a core component of the panel.
- Role and permission concept prepared.
- Planned access levels:
  - Admin
  - Support
  - Customer
- Customers should only manage their own instances and services.
- Support can be used for visibility and limited actions.
- Admins manage global configurations.
- API tokens with a clearly defined scope are planned.
- Least-privilege principle planned as the security foundation.

---

## 15) Customer Area & Frontend

- Customer area prepared for customers' own services and instances.
- Game server frontend is split into several JavaScript apps:
  - `overview`
  - `settings`
  - `tasks`
  - `backups`
  - `console`
  - `addons`
  - `reinstall`
  - `instances-list`
- Shared API client normalizes error objects.
- Request IDs are set for better traceability.
- Foundation for customer-side management of game servers, backups, addons and reinstallations.

---

## 16) Admin Area

- Admin area prepared for central system management.
- Management of nodes, agents, customers, instances and system areas is planned.
- Detail views for important resources are available or prepared.
- Display of status values, jobs and errors improved.
- Action buttons and action labels revised.
- German labels such as `Starten`, `Stoppen` and `Neustart` are maintained.

---

## 17) Game Server System

- Game server module is part of the beta version.
- Game server instances can be managed through the panel.
- Template-based configuration for game servers is planned.
- SteamCMD-based installations are supported.
- Game server frontend contains areas for overview, settings, tasks, backups, console, addons, reinstall and instance list.
- Game server actions are prepared, including:
  - Install
  - Start
  - Stop
  - Restart
  - Reinstall
  - Backup
  - Restore
  - Addon management
- Improved handling of installation and instance paths.
- Relevant path values:
  - `INSTANCE_DIR`
  - `INSTALL_DIR`
  - `GAME_DIR`
- Shared and non-shared installations are taken into account.
- Post-installation checks detect incorrect installation paths more reliably.
- Logging for installation, startup and path issues improved.
- Foundation created for standardized game server provisioning.

---

## 18) Addons & Plugins

- Addon and plugin management prepared for instances.
- Normal download URLs are supported.
- GitHub latest-release asset URLs are supported.
- Supported format:
  - `github://owner/repo/releases/latest?asset=...`
- GitHub release assets can automatically be resolved to the real download URL.
- Plugin download URLs can therefore be maintained without hardcoded release filenames.
- Admin plugin import accepts normal URLs and GitHub latest-release URLs.
- Failed GitHub asset resolutions return clean errors.
- Foundation created for more up-to-date and maintainable plugin installations.

---

## 19) TeamSpeak 3

- TeamSpeak 3 module is part of the beta version.
- TS3 is planned as a production-usable voice area.
- TS3 instance management is prepared through API structures.
- Legacy and v1 routes for the TS3 API are available.
- TS3 is integrated into the general instance and system structure.
- Actions such as start, stop, restart and manage are planned as typical instance actions.
- Checking ports, DNS and startup parameters is planned as an operational process.

---

## 20) TeamSpeak 6

- TeamSpeak 6 module is part of the beta version as an experimental area.
- TeamSpeak 6 node detail page has been revised.
- Display of the installed version is available.
- Display of the last update time is planned.
- Update function for TeamSpeak 6 nodes integrated.
- Update action indicates that the node may be stopped briefly during the update.
- Recent jobs are displayed more clearly.
- Logs and payloads can be viewed for job diagnostics.
- Admin credentials are displayed in a more structured way.
- Copy buttons for username and password added.
- TeamSpeak 6 version detection improved.
- Version normalization removes archive extensions from version strings.
- Various archive formats and release filenames are supported.
- GitHub release assets are used as the real download source.
- Asset information such as name, size, release tag and URL can be processed.
- Archive validation detects faulty or corrupted downloads more reliably.

---

## 21) TS Virtual Servers

- `TS Virtual Servers` is available as an experimental module in the module registry.
- Foundation prepared for future management of virtual TeamSpeak servers.
- Module should be considered experimental.

---

## 22) Webspace / Web Hosting

- Web hosting module is part of the beta version.
- Webspace management is prepared as a product area.
- VHost templates are planned as a standardizable operational component.
- PHP versions can be defined per offer.
- SSL/TLS is planned as a default hosting requirement.
- File and configuration operations can be represented through agent/job structures.
- Foundation created for customer-side webspace management.
- Preparation for automated webspace provisioning is available.

---

## 23) Mail System

- Mail module is part of the beta version.
- Mail domain management is prepared.
- Mailbox management is prepared.
- Mail system is planned as part of the hosting workflows.
- Integration with DNS processes is planned.
- Foundation created for customer-side mail management.
- Automated mail actions can be prepared through agent and job systems.

---

## 24) DNS System

- DNS module is part of the beta version.
- DNS management is prepared as a hosting system area.
- DNS workflows can be connected with webspace, mail and voice services.
- DNS checks are especially relevant for TeamSpeak and hosting services.
- Foundation created for automated DNS actions.

---

## 25) Database System

- Database workflows are part of the beta version.
- MariaDB workflows are planned.
- PostgreSQL workflows are planned.
- Database-related actions can be represented through agents and jobs.
- Role and ownership concept for databases is planned.
- Checks for orphaned databases are planned.
- Checks for over-provisioned permissions are planned.
- Backup capability and restore tests are planned as an operational process.
- Editing database tables and rows is prepared.
- Primary key fields are handled correctly during updates and are not treated as unnecessary errors.
- Correction of the `port_pools.node_id` database schema is included.
- Database migrations for foreign keys, indexes and column types added.

---

## 26) Firewall & Port Management

- Port management is available through the ports area/API structures.
- Port pools can be managed through API structures.
- `port_pools.node_id` was corrected in the database schema.
- Foreign-key and index structures for port pools were cleaned up.
- Firewall/port release processes are relevant for services such as game servers, TeamSpeak, web, mail and databases.
- Port checking is planned as an operational process for TeamSpeak and other services.
- Foundation created for secure service exposure and port-based assignments.

---

## 27) Backup & Restore

- Backup and restore areas are available in the game server frontend.
- Backups are planned as part of instance and operational processes.
- Restore tests are planned as an operational process.
- Snapshot or backup is recommended before major changes.
- Database backup capability and restore tests are planned as a check item.
- Foundation available for recovery and rollback processes.

---

## 28) Billing, Invoices & Payments

- Billing module is part of the module registry.
- Billing area is prepared as a product area.
- Payment providers can be activated after a test run.
- Webhook monitoring for payment providers is planned as an operational process.
- Support process chain for payments is planned:
  - payment receipt
  - booking status
  - provisioning
- Foundation created for future production billing and payment processes.

---

## 29) Security

- Role and permission concept prepared as a security foundation.
- API tokens with defined scope are planned.
- Encrypted runtime configuration for database access is available.
- App secrets and encryption keys are generated by the setup bootstrap.
- Recovery system uses rate limiter and IP allowlist.
- SSL/TLS is planned as the default for webspace/hosting.
- Validation of download URLs and external assets improved.
- Archive validation reduces risks from faulty or incorrectly served downloads.
- Legacy API usage is marked through deprecation metadata.

---

## 30) Translations

- German and English translations maintained.
- Translation keys synchronized between German and English.
- Incorrect or duplicated translation keys cleaned up.
- New translation keys added for admin, TeamSpeak and action areas.
- German action labels corrected, including:
  - start
  - stop
  - restart

---

## 31) Tests & Quality Assurance

- PHPUnit test base available and extended.
- Compatibility with PHPUnit 12 improved.
- Symfony HttpClient test mocks updated.
- Tests for API deprecation headers available.
- Tests for database jobs stabilized.
- Tests for database row editing adjusted.
- Tests for reinstall payloads fixed.
- Tests for TeamSpeak version detection and archive validation added.
- Tests for game server/SteamCMD path logic added.
- Syntax checks for changed PHP files performed.
- CI/release workflows for agent binaries available.

---

# System Areas

## Main Areas Included in Beta Version 1.0.0

- Core platform
- Setup/installer system
- Update system
- Recovery system
- Dashboard and operations overview
- Users, roles and permissions
- Admin area
- Customer area
- API v1
- Legacy API with deprecation notices
- Agent v1 API
- Go agent
- Nodes and agent management
- Job and queue system
- Game server system
- Addons and plugins
- TeamSpeak 3
- TeamSpeak 6 Experimental
- TS Virtual Servers Experimental
- Webspace / Web Hosting
- Mail system
- DNS system
- Database system
- Firewall / port management
- Backup and restore
- Billing / invoices / payments
- Logging and error diagnostics
- Translations
- Tests and quality assurance

---

# Breaking Changes / Migration

## Legacy API

- Legacy API usage sets deprecation metadata:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- Affected paths are `/api/*` except `/api/v1/*`, as well as additional legacy paths such as `/agent/*` and `/mail-aliases*`.
- Tests confirm deprecation headers on legacy routes.
- Tests confirm that v1 routes do not receive legacy deprecation headers.

## Migrations

- Deployment and update scripts execute Doctrine migrations during the lifecycle.
- Database schema corrections, including `port_pools.node_id`, are part of the current beta line.
- Recovery flow can trigger migrations during maintenance or failure scenarios.

---

# Technical State

- Repository version according to the `VERSION` file: `1.0.0-alpha`.
- Public target label of this changelog: **Beta Version 1.0.0**.
- Fine-grained mapping of every feature to a concrete tag or release cannot be fully derived from the code alone.
- Since the dev version was not officially released, Beta Version 1.0.0 is the first public reference version.

---

# Last Updated

2026-05-28

---

# Maintenance Note

For future changes, this changelog should be maintained as follows:

1. Merge the feature, API or infrastructure change.
2. Update the affected section in this changelog.
3. For API changes, also check `wiki/API-Versionierung.md`.
4. For error or response changes, also check `wiki/Error-Handling.md`.
5. For operational changes, also update the admin/ops documentation.
6. Document future versions as changes against **Beta Version 1.0.0**.
