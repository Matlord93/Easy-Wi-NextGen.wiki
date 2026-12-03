# API-Versionierung

## Zweck
Diese Seite dokumentiert das aktuell im Repository verwendete API-Versionierungsmodell, die Deprecation-Regeln und den Ablauf für neue API-Versionen.

## Inhaltsverzeichnis
- [Aktuelles Versionierungsmodell](#aktuelles-versionierungsmodell)
- [Kanonische API-Verträge](#kanonische-api-verträge)
- [Deprecation-/Sunset-Regeln](#deprecation-sunset-regeln)
- [Breaking-Change-Regelwerk](#breaking-change-regelwerk)
- [Neue Version anlegen](#neue-version-anlegen)
- [OpenAPI-/Proto-Strategie](#openapi-proto-strategie)
- [Beispiel: neue Endpoint-Version](#beispiel-neue-endpoint-version)

## Sprache
- Englisch: [API Versioning (EN)](API-Versionierung.en.md)
- API-Referenz: [API-Dokumentation](API-Dokumentation.md)

---

## Aktuelles Versionierungsmodell
- Praktisches Modell: **URI-Major-Versionierung** über `/api/v1/...`.
- Koexistenzmodus: mehrere Controller stellen weiterhin Legacy-Route + v1-Route auf derselben Action bereit.
- Agent- und Mail-Control-Plane-Verträge sind zusätzlich in `docs/api/` beschrieben.

Beispiel:
```php
#[Route(path: '/api/ts3/instances', name: 'ts3_instances_list', methods: ['GET'])]
#[Route(path: '/api/v1/customer/ts3/instances', name: 'ts3_instances_list_v1', methods: ['GET'])]
```
Quelle: `core/src/Module/Voice/UI/Controller/Api/Ts3InstanceApiController.php`.

Weitere Beispiele:
- Port Pools (`/api/admin/port-pools` + `/api/v1/admin/port-pools`)  
  Quelle: `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`.
- Backups (`/api/backups` + `/api/v1/customer/backups`)  
  Quelle: `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Kanonische API-Verträge
- `docs/api/core-agent.v1.openapi.yaml` ist die kanonische Core-↔-Agent-Spezifikation.
- `docs/api/openapi-mail-control-plane-v1.yaml` ist die kanonische Mail-Control-Plane-Spezifikation.
- `docs/api/error-envelope.schema.yaml` definiert den gemeinsamen Fehlerumschlag.
- `docs/api/console-v1.proto` und `docs/api/webspace-lifecycle-contract.md` ergänzen Streaming- und Webspace-Verträge.
- `docs/api/agent-v1.openapi.yaml` ist nur ein deprecated Übergangs-Alias.

## Deprecation-/Sunset-Regeln
- Legacy-Routen (alles unter `/api/*` außer `/api/v1/*` sowie `/agent/*`, `/mail-aliases*`) bekommen:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- Zusätzlich wird ein Warning geloggt.
- Neue Deprecations müssen Ersatz-Endpunkt, Migrationshinweise und Changelog-Eintrag enthalten.

Quelle: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`, validiert in `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.

## Breaking-Change-Regelwerk
- Additive Änderungen innerhalb von `v1` sind erlaubt, wenn bestehende Clients kompatibel bleiben.
- Breaking Changes benötigen einen neuen Major-Prefix, z. B. `/api/v2/...`.
- Vor Veröffentlichung müssen OpenAPI/Proto/Markdown-Vertrag, deutsche Wiki-Seite, englische Wiki-Seite und Changelog aktualisiert werden.
- Mutierende Endpunkte müssen für retrybare Clients eine Idempotenzstrategie dokumentieren.

## Neue Version anlegen
1. Ziel-Controller oder Vertrag identifizieren (`core/src/Module/.../UI/Controller/...`, `docs/api/*.yaml`, `docs/api/*.proto`).
2. Neue Versionsroute ergänzen (z. B. `/api/v2/...`) und neuen Routennamen (`*_v2`) vergeben.
3. OpenAPI-/Proto-Vertrag in `docs/api/` erweitern oder neue Major-Datei anlegen.
4. Tests ergänzen/aktualisieren (Controller-, Contract-, Subscriber- oder Agent-Tests).
5. Deprecation-Regeln im Subscriber anpassen, wenn bisherige Version sunset-reif ist.
6. Dokumentation aktualisieren: `wiki/API-Versionierung.md`, `wiki/API-Versionierung.en.md`, `wiki/API-Dokumentation.md`, `wiki/API-Dokumentation.en.md`, Changelog.

## OpenAPI-/Proto-Strategie
- OpenAPI ist vorhanden und verbindlich für Core-Agent und Mail-Control-Plane.
- Validierung erfolgt über `docs/api/scripts/validate_openapi.py`.
- Breaking-Change-Prüfungen werden über `docs/api/scripts/check_breaking_changes.py` vorbereitet.
- Generierte SDKs oder externe Developer-Portale müssen aus den kanonischen Dateien in `docs/api/` erzeugt werden.

## Beispiel: neue Endpoint-Version
```php
// vorhandene Route
#[Route(path: '/api/v1/customer/backups', name: 'backups_list_v1', methods: ['GET'])]

// neue Route
#[Route(path: '/api/v2/customer/backups', name: 'backups_list_v2', methods: ['GET'])]
```
Quelle (v1-Basis): `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Letzte Aktualisierung
2026-05-11

## Wie aktualisieren?
1. Route oder Vertrag ändern.  
2. Tests, OpenAPI/Proto, Subscriber und Wiki aktualisieren.  
3. Sunset-Datum und Migration für Altversion transparent kommunizieren.
