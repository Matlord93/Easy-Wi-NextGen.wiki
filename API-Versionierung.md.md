# API-Versionierung

Diese Seite beschreibt die Grundregeln zur API-Versionierung für Easy-Wi NextGen.

## Ziele
- **Stabilität** für bestehende Integrationen
- **Planbare Weiterentwicklung** ohne harte Brüche
- **Nachvollziehbare Deprecations**

## Versionierungsmodell
- Externe API-Endpunkte werden über eine **explizite Version** geführt (z. B. `/api/v1/...`).
- Breaking Changes erfolgen nur in einer neuen Hauptversion (`v2`, `v3`, ...).
- Nicht-breaking Änderungen können innerhalb der gleichen Version veröffentlicht werden.

## Deprecation-Prozess
1. Endpoint oder Feld als „deprecated“ markieren.
2. In Changelog und API-Doku kommunizieren.
3. Migrationspfad bereitstellen.
4. Erst nach Vorlaufzeit entfernen.

## Empfehlungen
- Neue Clients sollen immer die aktuell freigegebene Version verwenden.
- Bei Feldänderungen: additive Änderungen bevorzugen (neue Felder statt Umbenennung/Löschung).
- Fehlercodes konsistent halten.
