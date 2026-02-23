# API-Versionierung

## Zweck
Dokumentiert das im Code umgesetzte API-Versionierungsmodell inklusive Deprecation-Verhalten und Vorgehen für neue Versionen.

## Inhaltsverzeichnis
- [Aktuelles Versionierungskonzept](#aktuelles-versionierungskonzept)
- [Deprecation-/Sunset-Regeln](#deprecationsunset-regeln)
- [Breaking-Changes-Regelwerk](#breaking-changes-regelwerk)
- [Neue Version anlegen](#neue-version-anlegen)
- [OpenAPI/Swagger-Strategie](#openapiswagger-strategie)
- [Beispiel: Neue Endpoint-Version](#beispiel-neue-endpoint-version)

## Sprache
- Englisch: [API Versioning (EN)](API-Versionierung.en.md)

---

## Aktuelles Versionierungskonzept
- Praktisches Modell: **URL-Versionierung** über `/api/v1/...`.
- Parallelbetrieb: Viele Controller führen **Legacy-Route + v1-Route** auf derselben Action.

Beispiel:
```php
#[Route(path: '/api/ts3/instances', name: 'ts3_instances_list', methods: ['GET'])]
#[Route(path: '/api/v1/customer/ts3/instances', name: 'ts3_instances_list_v1', methods: ['GET'])]
```
Quelle: `core/src/Module/Teamspeak/UI/Controller/Api/Ts3InstanceApiController.php`.

Weitere Beispiele:
- Port Pools (`/api/admin/port-pools` + `/api/v1/admin/port-pools`)  
  Quelle: `core/src/Module/Ports/UI/Controller/Api/PortPoolApiController.php`.
- Backups (`/api/backups` + `/api/v1/customer/backups`)  
  Quelle: `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Deprecation-/Sunset-Regeln
- Legacy-Routen (alles unter `/api/*` außer `/api/v1/*` sowie `/agent/*`, `/mail-aliases*`) bekommen:
  - `Deprecation: true`
  - `Sunset: Wed, 31 Dec 2025 23:59:59 GMT`
- Zusätzlich wird ein Warning geloggt.

Quelle: `core/src/Module/Core/EventSubscriber/ApiDeprecationSubscriber.php`, validiert in `core/tests/EventSubscriber/ApiDeprecationSubscriberTest.php`.

## Breaking-Changes-Regelwerk
- Es gibt **keine explizite zentrale Policy-Datei** im Repository.
- Aus der Implementierung ableitbar: Umstieg von Legacy auf `/api/v1/*` wird explizit als Deprecation/Sunset behandelt.

## Neue Version anlegen
1. Ziel-Controller identifizieren (z. B. `core/src/Module/.../UI/Controller/Api/*Controller.php`).
2. Bestehende Route um neue Versionsroute ergänzen (z. B. `/api/v2/...`) und neuen Routennamen (`*_v2`) vergeben.
3. Falls Response-Schema geändert wird: Tests ergänzen/aktualisieren (`core/tests/Controller/*`).
4. Deprecation-Regeln im Subscriber anpassen, wenn bisherige Version sunset-reif ist.
5. Dokumentation aktualisieren (`wiki/API-Versionierung.md`, `wiki/Changelog.md`).

## OpenAPI/Swagger-Strategie
- Im Repository wurde **keine OpenAPI-/Swagger-Definition oder Generator-Pipeline** gefunden.
- Status: **Nicht dokumentiert im Code**.

## Beispiel: Neue Endpoint-Version
```php
// vorhandene Route
#[Route(path: '/api/v1/customer/backups', name: 'backups_list_v1', methods: ['GET'])]

// neue Route
#[Route(path: '/api/v2/customer/backups', name: 'backups_list_v2', methods: ['GET'])]
```
Quelle (v1-Basis): `core/src/Module/PanelCustomer/UI/Controller/Api/BackupApiController.php`.

## Offene Punkte / TODO (aus Code nicht ableitbar)
- Schriftliche Breaking-Change-Policy als Datei ergänzen (z. B. `docs/api-versioning-policy.md`).
- OpenAPI-Quelle (z. B. `openapi.yaml`) und Generierungsprozess ergänzen.

## Letzte Aktualisierung
2026-02-23

## Wie aktualisieren?
1. Route-Änderung implementieren.  
2. Test + Subscriber + Wiki aktualisieren.  
3. Sunset-Datum für Altversion transparent kommunizieren.
