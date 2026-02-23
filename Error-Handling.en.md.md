# Error Handling

This page describes error handling in the panel, agent workflows, and API responses.

## Principles
- **Clear user-facing messages**
- **Technical detail in logs**, not in UI output
- **Reproducibility** through correlation (request/job IDs)

## API error format (recommended)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "field": "email"
    }
  }
}
```

## Error classes
- **4xx**: client/validation errors
- **5xx**: server/infrastructure errors
- **Timeout/network**: mark as retriable where appropriate

## Operations practice
- Always log errors with timestamp and context.
- Persist status + last error for background jobs.
- Enable retries only for idempotent actions.
