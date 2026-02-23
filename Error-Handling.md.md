# Error-Handling

## Zweck
Beschreibt die reale Fehlerbehandlung im Core, Frontend und Agent (Format, Logging, Retry, Runbooks).

## Inhaltsverzeichnis
- [Fehler-Architektur](#fehler-architektur)
- [Standard-Error-Format](#standard-error-format)
- [HTTP-Status- und Fehlercode-Mapping](#http-status--und-fehlercode-mapping)
- [Retry/Backoff/Timeout](#retrybackofftimeout)
- [Logging/Tracing](#loggingtracing)
- [Häufige Fehlerbilder + Runbooks](#häufige-fehlerbilder--runbooks)
- [Reale Beispiele aus Tests](#reale-beispiele-aus-tests)

## Sprache
- Englisch: [Error Handling (EN)](Error-Handling.en.md)

---

## Fehler-Architektur
- **Request-ID-Propagation:** `X-Request-ID` wird bei Request/Response gesetzt bzw. durchgereicht.  
  Quelle: `core/src/Module/Core/EventSubscriber/RequestIdSubscriber.php`.
- **Standardisierte API-Envelopes:** `ResponseEnvelopeFactory` erzeugt Erfolgs-/Fehler-Payloads inkl. `request_id`, `error_code`, optional `retry_after`.  
  Quelle: `core/src/Module/Core/UI/Api/ResponseEnvelopeFactory.php`.
- **Legacy-API-Warnung:** Deprecation-/Sunset-Header für alte Routen, plus Warning-Logeintrag.  
  Quelle: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`.

## Standard-Error-Format
Typischer Fehler-Envelope (Server):
```json
{
  "status": "failed",
  "message": "...",
  "error_code": "...",
  "request_id": "...",
  "retry_after": 10
}
```
Quelle: `core/src/Module/Core/UI/Api/ResponseEnvelopeFactory.php`.

Frontend-Fehlernormalisierung (Gameserver-UI):
```js
{
  ok: false,
  error_code: payload?.error_code || 'HTTP_ERROR',
  message: payload?.message || payload?.error || fallbackMessage,
  request_id: payload?.request_id || requestId || '',
  context: payload?.context || {}
}
```
Quelle: `core/public/js/gameserver/shared/apiClient.js`.

## HTTP-Status- und Fehlercode-Mapping
- `400` für Validierungs-/Eingabefehler (z. B. Mailbox-Input).  
- `404` für fehlende Ressourcen.  
- `409` bei Konflikten (z. B. doppelte Mailbox-Adresse).  
- `422` bei fachlichen/konfigurativen Fehlern (z. B. Agent-Fehlkonfiguration in FileService).  
- `502/504` für Agent-Erreichbarkeit/Timeout.  
Quelle: `core/src/Module/PanelCustomer/UI/Controller/Api/MailboxApiController.php`, `core/src/Module/Core/Application/WebspaceFileServiceClient.php`.

## Retry/Backoff/Timeout
- **Messenger async retries:** `max_retries=3`, `delay=1000`, `multiplier=2`, `max_delay=60000`.  
  Quelle: `core/config/packages/messenger.yaml`.
- **Agent-Job-Backoff:** Agent-Job-Polling nutzt Backoff-Entscheidung (`backoffSeconds = 30`) bei wiederholten Versuchen.  
  Quelle: `core/src/Module/PanelCustomer/UI/Controller/Api/AgentApiController.php`.
- **HTTP-Timeout gegen Agent-File-API:** konfigurierbar über `APP_AGENT_FILE_TIMEOUT_SECONDS` (Default 10).  
  Quelle: `core/config/services.yaml`.

## Logging/Tracing
- Monolog-Channels: `files`, `update`, `setup` + main log.  
  Quelle: `core/config/packages/monolog.yaml`.
- Frontend zeigt `request_id` im Fehlertext (`message [code] · request_id=...`).  
  Quelle: `core/public/js/gameserver/shared/errors.js`.
- Health-/Probe-Fehler werden als Warning geloggt (z. B. Agent/File API probe failed).  
  Quelle: `core/src/Module/Core/UI/Controller/SystemHealthController.php`.

## Häufige Fehlerbilder + Runbooks
1. **`env_bootstrap_failed` / fehlende Secrets**
   - Check: `php bin/console app:setup:env-bootstrap --check-only --no-interaction`
   - Fix: `php bin/console app:setup:env-bootstrap --no-interaction`  
   Quelle: `scripts/smoke_setup.sh`, `core/src/Module/Setup/Application/InstallEnvBootstrap.php`.
2. **Agent nicht erreichbar / Timeout (`agent_unreachable`, `agent_timeout`)**
   - Check: `curl -i http://<agent-host>:8087/healthz`
   - Panel-Check: `curl -i http://<panel>/system/health`
   - Prüfe `APP_AGENT_SERVICE_PORT`, `APP_AGENT_FILE_TIMEOUT_SECONDS`.  
   Quelle: `scripts/smoke.sh`, `core/config/services.yaml`, `core/src/Module/Core/Application/WebspaceFileServiceClient.php`.
3. **Migrationen offen / Recovery nötig**
   - Check: `php bin/console doctrine:migrations:status --no-interaction`
   - Recovery-UI/API: `/system/recovery/database*`  
   Quelle: `scripts/smoke_setup.sh`, `core/src/Module/Core/UI/Controller/SystemRecoveryController.php`.

## Reale Beispiele aus Tests
- Deprecated-Header werden auf Legacy-API gesetzt, auf `/api/v1/*` nicht.  
  Quelle: `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.
- Unauthorized Files-API antwortet mit `status=failed`, `error_code=files_unauthorized`, `request_id` aus Header.  
  Quelle: `core/tests/Controller/CustomerInstanceFileApiControllerTest.php`.

## Offene Punkte / TODO (aus Code nicht ableitbar)
- Kein globales, zentral erzwungenes RFC7807-`problem+json`-Schema gefunden.
- Keine einheitliche, zentrale Error-Code-Registry-Datei gefunden.

## Letzte Aktualisierung
2026-02-23

## Wie aktualisieren?
1. Neue Error-Codes in Controller/Services einführen.  
2. Mapping + Runbook hier ergänzen.  
3. Testfälle für Fehler-Envelopes nachziehen.
