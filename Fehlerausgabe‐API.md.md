# Fehlerausgabe der API

Bei HTTP-Ausnahmen unter `/api/` liefert das Panel einen JSON-Umschlag mit
Fehlercode, lokalisierter Meldung, Details und zwei IDs für die Diagnose.

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Der API-Endpunkt oder der angeforderte Eintrag wurde nicht gefunden.",
    "request_id": "f2f4133b-1e07-4dab-a74a-13cbe9b4ab64",
    "correlation_id": "17243319-24de-4682-93ee-4bc18feff4f8",
    "details": {}
  }
}
```

`X-Request-ID` kennzeichnet die einzelne Anfrage. Ohne gültige UUID erzeugt das
Panel eine. `X-Correlation-ID` verbindet mehrere Anfragen desselben Vorgangs.
Ohne gültige Korrelations-ID verwendet der gemeinsame Fehlerumschlag die
Request-ID. Beide IDs stehen auch in den Antwort-Headern. Gib sie bei einer
Supportanfrage zusammen mit HTTP-Status und Zeitpunkt an.

`405`-Antworten können die erlaubten Methoden in `Allow` nennen. Achte bei
`429` auf `Retry-After` und bei `401` auf `WWW-Authenticate`, sofern der Header
gesetzt ist. `403 FORM_EXPIRED` verlangt ein neues Formular mit gültigem
CSRF-Token. Fehlerhafte JSON-Anfragen erhalten im gemeinsamen Umschlag
`400 VALIDATION_FAILED`. Bei `5xx` sieht der Client eine allgemeine Fehlermeldung. Technische
Details bleiben im Panel-Log.

Explizite Fehlerantworten einzelner Endpunkte behalten ihr Format, etwa
`{"error":"…"}` oder `{"ok":false,"error_code":"…","message":"…"}`. Lies zuerst
den HTTP-Status und verwende den Maschinencode aus dem dokumentierten Feld,
sofern vorhanden. [API-Referenz](../docs/api/README.md#responses-and-trace-identifiers)
