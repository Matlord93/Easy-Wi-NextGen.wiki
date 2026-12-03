# API Versioning

## Purpose
This page documents the API versioning model currently used in the repository, the deprecation rules, and the process for introducing new API versions.

## Table of Contents
- [Current versioning model](#current-versioning-model)
- [Canonical API contracts](#canonical-api-contracts)
- [Deprecation/sunset rules](#deprecationsunset-rules)
- [Breaking-change policy](#breaking-change-policy)
- [How to add a new version](#how-to-add-a-new-version)
- [OpenAPI/proto strategy](#openapiproto-strategy)
- [Example: adding a new endpoint version](#example-adding-a-new-endpoint-version)

## Language
- German: [API-Versionierung (DE)](API-Versionierung.md)
- API reference: [API Documentation](API-Dokumentation.en.md)

---

## Current versioning model
- Practical model: **URI major versioning** via `/api/v1/...`.
- Coexistence mode: several controllers still expose a legacy route and a v1 route on the same action.
- Agent and mail control-plane contracts are additionally described in `docs/api/`.

Example:
```php
#[Route(path: '/api/ts3/instances', name: 'ts3_instances_list', methods: ['GET'])]
#[Route(path: '/api/v1/customer/ts3/instances', name: 'ts3_instances_list_v1', methods: ['GET'])]
```
Source: `core/src/Module/Voice/UI/Controller/Api/Ts3InstanceApiController.php`.

Additional examples:
- Port pools (`/api/admin/port-pools` + `/api/v1/admin/port-pools`)  
  Source: `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`.
- Backups (`/api/backups` + `/api/v1/customer/backups`)  
  Source: `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Canonical API contracts
- `docs/api/core-agent.v1.openapi.yaml` is the canonical Core ↔ Agent specification.
- `docs/api/openapi-mail-control-plane-v1.yaml` is the canonical mail control-plane specification.
- `docs/api/error-envelope.schema.yaml` defines the shared error envelope.
- `docs/api/console-v1.proto` and `docs/api/webspace-lifecycle-contract.md` supplement streaming and webspace contracts.
- `docs/api/agent-v1.openapi.yaml` is only a deprecated transitional alias.

## Deprecation/sunset rules
- Legacy routes (everything under `/api/*` except `/api/v1/*`, plus `/agent/*` and `/mail-aliases*`) receive:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- A warning log entry is emitted as well.
- New deprecations must include a replacement endpoint, migration guidance, and a changelog entry.

Source: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`, validated by `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.

## Breaking-change policy
- Additive changes inside `v1` are allowed when existing clients remain compatible.
- Breaking changes require a new major prefix, for example `/api/v2/...`.
- Before publication, update the OpenAPI/proto/Markdown contract, the German wiki page, the English wiki page, and the changelog.
- Mutating endpoints must document an idempotency strategy for retry-capable clients.

## How to add a new version
1. Identify the target controller or contract (`core/src/Module/.../UI/Controller/...`, `docs/api/*.yaml`, `docs/api/*.proto`).
2. Add a new versioned route (for example `/api/v2/...`) with a new route name (`*_v2`).
3. Extend the OpenAPI/proto contract in `docs/api/` or create a new major contract file.
4. Add/update tests (controller, contract, subscriber, or agent tests).
5. Update deprecation logic in the subscriber if the previous version reaches sunset.
6. Update documentation: `wiki/API-Versionierung.md`, `wiki/API-Versionierung.en.md`, `wiki/API-Dokumentation.md`, `wiki/API-Dokumentation.en.md`, changelog.

## OpenAPI/proto strategy
- OpenAPI is present and authoritative for Core-Agent and mail control-plane contracts.
- Validation is performed with `docs/api/scripts/validate_openapi.py`.
- Breaking-change checks are prepared via `docs/api/scripts/check_breaking_changes.py`.
- Generated SDKs or external developer portals must be generated from the canonical files in `docs/api/`.

## Example: adding a new endpoint version
```php
// existing route
#[Route(path: '/api/v1/customer/backups', name: 'backups_list_v1', methods: ['GET'])]

// new route
#[Route(path: '/api/v2/customer/backups', name: 'backups_list_v2', methods: ['GET'])]
```
Source (v1 baseline): `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Last update
2026-05-11

## How to update?
1. Change the route or contract.  
2. Update tests, OpenAPI/proto, subscriber, and wiki.  
3. Communicate sunset date and migration path for the previous version transparently.
