# API Versioning

This page defines the API versioning baseline for Easy-Wi NextGen.

## Goals
- **Stability** for existing integrations
- **Predictable evolution** without hard breaks
- **Transparent deprecations**

## Versioning model
- Public API endpoints use an **explicit version** (for example `/api/v1/...`).
- Breaking changes are introduced only in a new major API version (`v2`, `v3`, ...).
- Non-breaking changes may ship within the same version.

## Deprecation process
1. Mark endpoint/field as deprecated.
2. Communicate in changelog and API docs.
3. Provide a migration path.
4. Remove only after a defined grace period.

## Recommendations
- New clients should use the latest supported version.
- Prefer additive changes for fields (new fields over rename/removal).
- Keep error code behavior consistent.
