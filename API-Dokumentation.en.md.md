# API documentation

[Deutsch](API-Dokumentation.md) · [API versioning](API-Versionierung.en.md)

## Connect and authenticate

Use your Panel's HTTPS address for v1 requests, for example `https://panel.example.com/api/v1/customer/instances`.

Sign in by sending `POST /api/v1/auth/login` with `Content-Type: application/json` and the fields `email` and `password`. If two-factor authentication is enabled, include `otp` or a single-use `recovery_code`. A successful response contains `token` and `user` with `id`, `email`, and `type`. Send the returned session token as `Authorization: Bearer <token>` on subsequent requests. The configured idle and absolute session expiry applies to API sign-ins.

A customer account can access its assigned resources. Admin routes require the corresponding role. Browser sessions use `easywi_customer_session` or `easywi_session`. A form that checks CSRF requires its own form token.

Long-running integrations can use scoped API tokens with an expiry and revocation managed in the Panel. [API credentials and allowed routes](../docs/api/tokens.md)

## Common endpoints

| Method and path | Purpose |
| --- | --- |
| `POST /api/v1/auth/login` | Open a Panel session |
| `GET /api/v1/customer/instances` | List owned gameservers |
| `POST /api/v1/integrations/gameservers/{id}/power` | Start, stop, or restart a gameserver using the `action` field |
| `GET /api/v1/customer/jobs/{jobId}` | Get a customer's job status |
| `GET /api/v1/customer/jobs/{jobId}/logs` | Read job logs, optionally using the numeric `afterId` cursor |
| `GET /api/v1/customer/voice` | List owned voice and TeamSpeak services |
| `GET /api/v1/customer/webspaces` | List owned webspaces |
| `GET /api/v1/customer/databases` | List owned databases |
| `GET /api/v1/customer/mailboxes` | List owned mailboxes |
| `GET /api/v1/customer/mail-aliases` | List owned forwarding aliases |
| `GET /api/v1/customer/tickets` | List owned support tickets |

Run `php bin/console --env=prod debug:router --show-controllers` from `core` to see all registered HTTP methods and paths. Find the module overview and detailed contracts in the [repository API reference](../docs/api/README.md).

### Example with a customer session token

```bash
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer ${EASYWI_TOKEN:?Set EASYWI_TOKEN first}" \
  --header 'Accept: application/json' \
  'https://panel.example.com/api/v1/customer/instances'
```

A successful response contains `instances`. For a power action and subsequent status checks, see the [Gameserver Remote API walkthrough](Gameserver-Remote-API.md).

## Responses and retries

- `200` returns the endpoint's data. For power actions, `data.transition: false` means the server is already in the requested state.
- `202` accepts a job. Read `job_id` or `data.job_id` and follow its status until `succeeded`, `failed`, or `cancelled`.
- `401` indicates missing or expired authentication. For `403`, check the role, permission, and any required CSRF token. An endpoint may also return `404` to hide resources belonging to other accounts.
- For `409`, check the current resource or job state before deciding whether to retry. For `429`, respect `Retry-After` or a documented `retry_after` value when present.
- `Idempotency-Key` provides replay protection only on endpoints that explicitly document that behavior. If a write times out, check whether a job was created before resending it.

Keep the HTTP status and `X-Request-ID` for support. `X-Correlation-ID` connects related steps. See the [API response reference](../docs/api/README.md#responses-and-trace-identifiers) for the shared exception envelope and endpoint-specific response forms.

## Agent and mail operations

The [Core–Agent OpenAPI document](../docs/api/core-agent.v1.openapi.yaml) covers bootstrap, registration, heartbeat, metrics, and agent jobs. Runtime requests use a short-lived agent JWT and a signed request. The installed agent generates the signature with a fresh timestamp and nonce for each attempt. Keep service credentials on the agent host.

`AgentJob.x-easywi-job-payloads` defines the Linux job payloads for KVM and Docker. It covers VM actions, snapshots, resource limits, libvirt networks, Docker lifecycle operations, bounded logs, Compose, and volume backups. List jobs use an empty payload.

The [mail control-plane document](../docs/api/openapi-mail-control-plane-v1.yaml) marks planned operations. The mailbox and alias routes listed above are the deployed Panel APIs.

Administrators can configure signed deliveries of selected completed agent-job events to an HTTPS endpoint. [Outgoing job webhooks](../docs/api/webhooks.md)
