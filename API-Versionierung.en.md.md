# API Versioning

## Purpose
Documents the API versioning model implemented in code, including deprecation behavior and the procedure for introducing new versions.

## Table of Contents
- [Current versioning model](#current-versioning-model)
- [Deprecation/sunset rules](#deprecationsunset-rules)
- [Breaking-change policy](#breaking-change-policy)
- [How to add a new version](#how-to-add-a-new-version)
- [OpenAPI/Swagger strategy](#openapiswagger-strategy)
- [Example: adding a new endpoint version](#example-adding-a-new-endpoint-version)

## Language
- German: [API-Versionierung (DE)](API-Versionierung.md)

---

## Current versioning model
- Practical model: **URL versioning** via `/api/v1/...`.
- Coexistence mode: many controllers expose **legacy route + v1 route** on the same action.

Example:
```php
#[Route(path: '/api/ts3/instances', name: 'ts3_instances_list', methods: ['GET'])]
#[Route(path: '/api/v1/customer/ts3/instances', name: 'ts3_instances_list_v1', methods: ['GET'])]
```
Source: `core/src/Module/Teamspeak/UI/Controller/Api/Ts3InstanceApiController.php`.

Additional examples:
- Port pools (`/api/admin/port-pools` + `/api/v1/admin/port-pools`)  
  Source: `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`.
- Backups (`/api/backups` + `/api/v1/customer/backups`)  
  Source: `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Deprecation/sunset rules
- Legacy routes (everything under `/api/*` except `/api/v1/*`, plus `/agent/*` and `/mail-aliases*`) receive:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- A warning log entry is emitted as well.

Source: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`, validated by `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.

## Breaking-change policy
- There is **no explicit central policy file** in the repository.
- Inferred from implementation: migration from legacy paths to `/api/v1/*` is explicitly handled through deprecation/sunset signaling.

## How to add a new version
1. Identify the target controller (for example `core/src/Module/.../UI/Controller/Api/*Controller.php`).
2. Add a new versioned route (for example `/api/v2/...`) with a new route name (`*_v2`).
3. If response schema changes: add/update tests (`core/tests/Controller/*`).
4. Update deprecation logic in the subscriber if the previous version reaches sunset.
5. Update documentation (`wiki/API-Versionierung.en.md`, `wiki/Changelog.en.md`).

## OpenAPI/Swagger strategy
- **No OpenAPI/Swagger definition or generation pipeline** was found in this repository.
- Status: **Not documented in code**.

## Example: adding a new endpoint version
```php
// existing route
#[Route(path: '/api/v1/customer/backups', name: 'backups_list_v1', methods: ['GET'])]

// new route
#[Route(path: '/api/v2/customer/backups', name: 'backups_list_v2', methods: ['GET'])]
```
Source (v1 baseline): `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Open points / TODO (not derivable from code)
- Add a written breaking-change policy file (for example `docs/api-versioning-policy.md`).
- Add an OpenAPI source file (for example `openapi.yaml`) and generation/update process.

## Last update
2026-02-23

## How to update?
1. Implement route change.  
2. Update tests + subscriber + wiki.  
3. Communicate sunset timeline for previous versions.
