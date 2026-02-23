# Error Handling

## Purpose
Documents real error handling in core, frontend, and agent (format, logging, retry, runbooks).

## Table of Contents
- [Error architecture](#error-architecture)
- [Standard error format](#standard-error-format)
- [HTTP status and error-code mapping](#http-status-and-error-code-mapping)
- [Retry/backoff/timeout](#retrybackofftimeout)
- [Logging/tracing](#loggingtracing)
- [Common incidents + runbooks](#common-incidents--runbooks)
- [Test-backed real examples](#test-backed-real-examples)

## Language
- German: [Error-Handling (DE)](Error-Handling.md)

---

## Error architecture
- **Request ID propagation:** `X-Request-ID` is set/passed through on request/response boundaries.  
  Source: `core/src/Module/Core/EventSubscriber/RequestIdSubscriber.php`.
- **Standardized API envelopes:** `ResponseEnvelopeFactory` creates success/error payloads including `request_id`, `error_code`, and optional `retry_after`.  
  Source: `core/src/Module/Core/UI/Api/ResponseEnvelopeFactory.php`.
- **Legacy API warning path:** deprecation/sunset headers for old routes plus warning log entry.  
  Source: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`.

## Standard error format
Typical server-side error envelope:
```json
{
  "status": "failed",
  "message": "...",
  "error_code": "...",
  "request_id": "...",
  "retry_after": 10
}
```
Source: `core/src/Module/Core/UI/Api/ResponseEnvelopeFactory.php`.

Frontend error normalization (gameserver UI):
```js
{
  ok: false,
  error_code: payload?.error_code || 'HTTP_ERROR',
  message: payload?.message || payload?.error || fallbackMessage,
  request_id: payload?.request_id || requestId || '',
  context: payload?.context || {}
}
```
Source: `core/public/js/gameserver/shared/apiClient.js`.

## HTTP status and error-code mapping
- `400` for validation/input errors (for example mailbox input errors).  
- `404` for missing resources.  
- `409` for conflicts (for example duplicate mailbox address).  
- `422` for domain/configuration errors (for example agent misconfiguration in file service).  
- `502/504` for agent reachability/timeout issues.  
Source: `core/src/Module/PanelCustomer/UI/Controller/Api/MailboxApiController.php`, `core/src/Module/Core/Application/WebspaceFileServiceClient.php`.

## Retry/backoff/timeout
- **Messenger async retries:** `max_retries=3`, `delay=1000`, `multiplier=2`, `max_delay=60000`.  
  Source: `core/config/packages/messenger.yaml`.
- **Agent-job backoff:** agent-job polling applies backoff logic (`backoffSeconds = 30`) on repeated attempts.  
  Source: `core/src/Module/PanelCustomer/UI/Controller/Api/AgentApiController.php`.
- **HTTP timeout for agent file API:** configurable via `APP_AGENT_FILE_TIMEOUT_SECONDS` (default 10).  
  Source: `core/config/services.yaml`.

## Logging/tracing
- Monolog channels: `files`, `update`, `setup`, plus main log.  
  Source: `core/config/packages/monolog.yaml`.
- Frontend displays `request_id` in user-visible error text (`message [code] · request_id=...`).  
  Source: `core/public/js/gameserver/shared/errors.js`.
- Health/probe failures are logged as warnings (for example agent/file API probe failures).  
  Source: `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Common incidents + runbooks
1. **`env_bootstrap_failed` / missing secrets**
   - Check: `php bin/console app:setup:env-bootstrap --check-only --no-interaction`
   - Fix: `php bin/console app:setup:env-bootstrap --no-interaction`  
   Source: `scripts/smoke_setup.sh`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.
2. **Agent unreachable / timeout (`agent_unreachable`, `agent_timeout`)**
   - Check: `curl -i http://<agent-host>:8087/healthz`
   - Panel check: `curl -i http://<panel>/system/health`
   - Verify `APP_AGENT_SERVICE_PORT`, `APP_AGENT_FILE_TIMEOUT_SECONDS`.  
   Source: `scripts/smoke.sh`, `core/config/services.yaml`, `core/src/Module/Core/Application/WebspaceFileServiceClient.php`.
3. **Pending migrations / recovery required**
   - Check: `php bin/console doctrine:migrations:status --no-interaction`
   - Recovery UI/API: `/system/recovery/database*`  
   Source: `scripts/smoke_setup.sh`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## Test-backed real examples
- Deprecation headers are set on legacy API routes and not set on `/api/v1/*`.  
  Source: `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.
- Unauthorized files API responds with `status=failed`, `error_code=files_unauthorized`, and `request_id` from the header.  
  Source: `core/tests/Controller/CustomerInstanceFileApiControllerTest.php`.

## Open points / TODO (not derivable from code)
- No globally enforced RFC7807 `problem+json` schema was found.
- No unified central error-code registry file was found.

## Last update
2026-02-23

## How to update?
1. Introduce new error codes in controller/service code.  
2. Extend mapping and runbook documentation here.  
3. Add/adjust tests for error envelopes.
