# API-Dokumentation

[English](API-Dokumentation.en.md) · [API-Versionierung](API-Versionierung.md)

## Verbindung und Anmeldung

Rufe die v1-Endpunkte über die HTTPS-Adresse deines Panels auf, etwa `https://panel.example.com/api/v1/customer/instances`.

Für die Anmeldung sendest du `POST /api/v1/auth/login` mit `Content-Type: application/json` sowie `email` und `password`. Ein Konto mit aktivierter Zwei-Faktor-Authentifizierung benötigt zusätzlich `otp` oder einen einmalig verwendbaren `recovery_code`. Bei Erfolg erhältst du `token` und `user` mit `id`, `email` und `type`. Verwende den Token für nachfolgende Aufrufe als `Authorization: Bearer <token>`. Die konfigurierte Inaktivitätsfrist und Sitzungsdauer gelten auch für diese Anmeldung.

Ein Kundenkonto erhält Zugriff auf seine zugewiesenen Ressourcen. Admin-Routen verlangen die passende Rolle. Browser-Sitzungen verwenden `easywi_customer_session` beziehungsweise `easywi_session`. Formulare mit CSRF-Prüfung benötigen den für das Formular vorgesehenen Token.

Für Integrationen mit freigegebenen Berechtigungen gibt es eigene API-Tokens mit Laufzeit und Widerruf in der Verwaltung des Panels. [API-Zugänge und freigegebene Endpunkte](../docs/api/tokens.md)

## Häufige Endpunkte

| Methode und Pfad | Funktion |
| --- | --- |
| `POST /api/v1/auth/login` | Panel-Sitzung eröffnen |
| `GET /api/v1/customer/instances` | Eigene Gameserver abrufen |
| `POST /api/v1/integrations/gameservers/{id}/power` | Gameserver mit `action` gleich `start`, `stop` oder `restart` steuern |
| `GET /api/v1/customer/jobs/{jobId}` | Status eines eigenen Auftrags abrufen |
| `GET /api/v1/customer/jobs/{jobId}/logs` | Auftragsprotokoll lesen, optional mit numerischem `afterId` |
| `GET /api/v1/customer/voice` | Eigene Voice- und TeamSpeak-Dienste abrufen |
| `GET /api/v1/customer/webspaces` | Eigene Webspaces abrufen |
| `GET /api/v1/customer/databases` | Eigene Datenbanken abrufen |
| `GET /api/v1/customer/mailboxes` | Eigene Postfächer abrufen |
| `GET /api/v1/customer/mail-aliases` | Eigene Weiterleitungen abrufen |
| `GET /api/v1/customer/tickets` | Eigene Tickets abrufen |

Die vollständigen registrierten Methoden und Pfade zeigt `php bin/console --env=prod debug:router --show-controllers` aus dem `core`-Verzeichnis. Die Modulübersicht und weitere Verträge stehen in der [API-Referenz des Repositorys](../docs/api/README.md).

### Beispiel mit Kunden-Sitzungstoken

```bash
curl --fail-with-body --silent --show-error \
  --header "Authorization: Bearer ${EASYWI_TOKEN:?Setze EASYWI_TOKEN}" \
  --header 'Accept: application/json' \
  'https://panel.example.com/api/v1/customer/instances'
```

Eine erfolgreiche Antwort enthält `instances`. Für Start, Stopp und Neustart sowie die anschließende Statusabfrage siehe [Gameserver Remote API](Gameserver-Remote-API.md).

## Antworten und Wiederholungen

- `200` liefert die Daten des Endpunkts. Bei einer Power-Aktion zeigt `data.transition: false`, dass der Server bereits im Zielzustand ist.
- `202` bestätigt die Annahme eines Auftrags. Lies `job_id` oder `data.job_id` aus der Antwort und frage den Status bis `succeeded`, `failed` oder `cancelled` ab.
- `401` weist auf fehlende oder abgelaufene Authentifizierung hin. Bei `403` prüfst du Rolle, Berechtigung und gegebenenfalls den CSRF-Token. `404` kann auch auftreten, wenn ein Endpunkt ein fremdes Objekt verbirgt.
- `409` verlangt je nach Aktion einen Abgleich mit dem aktuellen Ressourcen- oder Auftragszustand. Respektiere bei `429` den Header `Retry-After` oder einen dokumentierten `retry_after`-Wert, sofern vorhanden.
- `Idempotency-Key` bietet nur bei Endpunkten mit dokumentierter Unterstützung eine Wiederholungsgarantie. Prüfe bei einem Timeout nach einer schreibenden Aktion zuerst, ob der Auftrag angelegt wurde.

Für Supportfälle speicherst du HTTP-Status und `X-Request-ID`. `X-Correlation-ID` verbindet zusammengehörige Schritte. Der gemeinsame Fehlerumschlag und zusätzliche Antwortformen stehen in [Fehlerausgabe der API](Fehlerausgabe-API.md).

## Agent und Mailbetrieb

Die [Core-Agent-OpenAPI](../docs/api/core-agent.v1.openapi.yaml) enthält Bootstrap, Registrierung, Heartbeat, Metriken und Agent-Aufträge. Laufzeitaufrufe verwenden den kurzlebigen Agent-JWT zusammen mit der Agent-Signatur. Die installierte Agent-Software erstellt die Signatur und verwendet einen neuen Zeitstempel und Nonce für jeden Versuch. Agent-Anmeldedaten gehören auf den Host.

`AgentJob.x-easywi-job-payloads` definiert die Payloads der Linux-Jobs für KVM und Docker. Darunter fallen VM-Aktionen, Snapshots, Ressourcenlimits, libvirt-Netzwerke, Docker-Lifecycle, begrenzte Logs, Compose und Volume-Backups. Listen-Jobs verwenden ein leeres Payload-Objekt.

Die [Mail-Control-Plane-Spezifikation](../docs/api/openapi-mail-control-plane-v1.yaml) enthält gekennzeichnete geplante Operationen. Die oben beschriebenen Postfach- und Aliasrouten stehen im Panel zur Verfügung.

Für abgeschlossene Agent-Aufträge kann die Administration signierte Ereignisse an ein HTTPS-Ziel senden. [Ausgehende Job-Webhooks](../docs/api/webhooks.md)
