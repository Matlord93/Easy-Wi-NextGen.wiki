# Error-Handling

Diese Seite beschreibt den Umgang mit Fehlern im Panel, in Agent-Prozessen und in API-Antworten.

## Prinzipien
- **Eindeutige Fehlermeldungen** für Nutzer
- **Technische Details in Logs**, nicht im UI
- **Reproduzierbarkeit** durch Korrelation (Request-ID/Job-ID)

## API-Fehlerformat (Empfehlung)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Ungültige Eingabedaten",
    "details": {
      "field": "email"
    }
  }
}
```

## Fehlerklassen
- **4xx**: Client-/Validierungsfehler
- **5xx**: Server-/Infrastrukturfehler
- **Timeout/Netzwerk**: als retriable kennzeichnen, wo sinnvoll

## Betriebspraxis
- Fehler immer mit Zeitstempel und Kontext loggen.
- Bei Hintergrundjobs Status + letzte Fehlermeldung persistieren.
- Wiederholungslogik nur für idempotente Aktionen aktivieren.
