# Gameserver Remote API (Mehrere Server steuern: Start / Stop / Restart)

Diese Anleitung zeigt dir **Schritt für Schritt**, wie du eine externe Webseite an dein Panel anbindest, damit du **mehrere Gameserver** zentral verwalten kannst.

---

## 1) Welche Endpoints brauchst du?

### Authentifizierung
- **POST** `/api/v1/auth/login`

### Server-Liste abrufen (für mehrere Server)
- **GET** `/api/v1/customer/instances`

### Power-Aktion je Server
- **POST** `/api/v1/integrations/gameservers/{id}/power`
- Alternative (gleiches Verhalten): `POST /api/v1/customer/instances/{id}/power`

### Job-Status prüfen
- **GET** `/api/v1/customer/jobs/{jobId}`
- **GET** `/api/v1/customer/jobs/{jobId}/logs`

---

## 2) Sicherheit (wichtig)

Die API arbeitet mit einem **Bearer Session-Token** eines Kundenkontos.

Für Integrationen, die nur bekannte Server abfragen oder steuern, stehen
separat verwaltete API-Tokens zur Verfügung. Verwende damit die freigegebenen
Query- und Power-Pfade. [Berechtigungsumfang der API-Zugänge](../docs/api/tokens.md)

Empfehlungen:
- Nur über **HTTPS** aufrufen.
- Einen **dedizierten API-Benutzer** nutzen (nicht deinen normalen Admin-Account).
- Für diesen Benutzer **2FA aktivieren**.
- Token **nur serverseitig** speichern (nicht im Browser ausgeben).
- Bei Verdacht auf Leak: Session beenden und neu einloggen.

---

## 3) OTP/2FA korrekt verstehen

### Woher kommt `otp`?
Der `otp` ist der 6-stellige Code aus deiner Authenticator-App (z. B. Google Authenticator, Aegis, Authy, 1Password).

Einrichtung:
1. Im Panel anmelden.
2. **Account → Sicherheit** öffnen (`/account/security`).
3. 2FA aktivieren und QR-Code/Secret in der App hinterlegen.
4. App erzeugt danach alle ~30 Sekunden einen neuen Code.

### API-Login-Regel
- Wenn 2FA **nicht aktiv** ist: Login ohne `otp` möglich.
- Wenn 2FA **aktiv** ist: `otp` **oder** `recovery_code` mitsenden.

---

## 4) Schritt-für-Schritt: Externe Seite anbinden (mehrere Server)

## Schritt A: Login durchführen und Token holen

```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "kunde@example.com",
  "password": "DEIN_PASSWORT",
  "otp": "123456"
}
```

Beispiel-Antwort:

```json
{
  "token": "<SESSION_TOKEN>",
  "user": {
    "id": 15,
    "email": "kunde@example.com",
    "type": "customer"
  }
}
```

Diesen `token` in deinem Backend speichern.

---

## Schritt B: Alle Server des Kunden abrufen (Liste)

```http
GET /api/v1/customer/instances
Authorization: Bearer <SESSION_TOKEN>
```

Beispiel-Antwort (gekürzt):

```json
{
  "instances": [
    {
      "id": 42,
      "template": { "id": 2, "name": "minecraft", "game_key": "minecraft" },
      "node": { "id": "node-de-1", "name": "Node-DE-1" },
      "hostname": "Minecraft Survival",
      "game_address": "games.example.com:25565",
      "status": "running",
      "cpu_limit": 200,
      "ram_limit": 4096,
      "disk_limit": 20480,
      "port_block_id": 17,
      "install_path": "instances/42"
    },
    {
      "id": 43,
      "template": { "id": 4, "name": "cs2", "game_key": "cs2" },
      "node": { "id": "node-de-1", "name": "Node-DE-1" },
      "hostname": "CS2 Public",
      "game_address": "games.example.com:27015",
      "status": "stopped",
      "cpu_limit": 200,
      "ram_limit": 4096,
      "disk_limit": 20480,
      "port_block_id": 18,
      "install_path": "instances/43"
    }
  ]
}
```

Damit kannst du auf deiner externen Webseite eine Tabelle bauen (ID, Name, Status, Aktion).

---

## Schritt C: Aktion für einen bestimmten Server senden

```http
POST /api/v1/integrations/gameservers/42/power
Authorization: Bearer <SESSION_TOKEN>
Content-Type: application/json

{
  "action": "restart"
}
```

Erlaubte Werte für `action`:
- `start`
- `stop`
- `restart`

Beispiel-Antwort:

```json
{
  "ok": true,
  "data": {
    "current_state": "running",
    "desired_state": "running",
    "transition": true,
    "job_id": "7e78f0dd-6f53-4a38-a4e2-3b7e091b7a13"
  },
  "request_id": "f2f4133b-1e07-4dab-a74a-13cbe9b4ab64"
}
```

`202` bestätigt einen neuen Auftrag oder liefert die ID einer gleichartigen,
bereits laufenden Aktion. Frage den Status unter `data.job_id` ab. Bei `200`
mit `data.transition: false` ist der gewünschte Zustand bereits erreicht.

---

## Schritt D: Job pollen bis fertig (pro Aktion)

```http
GET /api/v1/customer/jobs/7e78f0dd-6f53-4a38-a4e2-3b7e091b7a13
Authorization: Bearer <SESSION_TOKEN>
```

Optional Logs:

```http
GET /api/v1/customer/jobs/7e78f0dd-6f53-4a38-a4e2-3b7e091b7a13/logs
Authorization: Bearer <SESSION_TOKEN>
```

Poll den Status mit Pause zwischen den Anfragen bis `succeeded`, `failed`
oder `cancelled`. Für neue Logzeilen kannst du die zuletzt gelesene
numerische Log-ID als `afterId` übergeben.

---

## 5) Mehrere Server gleichzeitig verwalten

Typischer Ablauf im externen Tool:
1. Login und Token holen.
2. Server-Liste (`/customer/instances`) laden.
3. Benutzer wählt mehrere Server aus.
4. Für jede gewählte `id` einen Power-Request schicken.
5. Alle `job_id`s speichern und Status gesammelt pollen.

### Batch-Beispiel (Pseudo-Flow)

```text
selected_ids = [42, 43, 44]
action = "restart"

for each id in selected_ids:
  POST /api/v1/integrations/gameservers/{id}/power
  -> job_id merken

while offene_jobs vorhanden:
  GET /api/v1/customer/jobs/{job_id}
  fertig? dann markieren
```

Wichtig: Wenn ein Server bereits in einer laufenden Aktion ist, kann `409 CONFLICT` zurückkommen. Dann später erneut versuchen.

---

## 6) PHP cURL Beispiel: Liste laden + Aktion senden

```php
<?php
$baseUrl = 'https://panel.example.com';
$token = 'DEIN_TOKEN';

function apiRequest(string $method, string $url, string $token, ?array $body = null): array {
    $ch = curl_init($url);
    $headers = [
        'Authorization: Bearer ' . $token,
        'Content-Type: application/json',
    ];

    curl_setopt_array($ch, [
        CURLOPT_RETURNTRANSFER => true,
        CURLOPT_CUSTOMREQUEST => $method,
        CURLOPT_HTTPHEADER => $headers,
        CURLOPT_TIMEOUT => 15,
    ]);

    if ($body !== null) {
        curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode($body, JSON_UNESCAPED_SLASHES));
    }

    $response = curl_exec($ch);
    $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);

    return [$httpCode, json_decode($response ?: '[]', true)];
}

// 1) Alle Instanzen laden
[$code, $list] = apiRequest('GET', $baseUrl . '/api/v1/customer/instances', $token);
if ($code !== 200) {
    die('Instanzliste konnte nicht geladen werden. HTTP ' . $code . PHP_EOL);
}

$instances = $list['instances'] ?? [];

// 2) Beispiel: alle gestoppten Server starten
$jobs = [];
foreach ($instances as $instance) {
    if (($instance['status'] ?? '') !== 'stopped') {
        continue;
    }

    $id = (int) ($instance['id'] ?? 0);
    if ($id <= 0) {
        continue;
    }

    [$powerCode, $powerData] = apiRequest(
        'POST',
        $baseUrl . '/api/v1/integrations/gameservers/' . $id . '/power',
        $token,
        ['action' => 'start']
    );

    if ($powerCode === 202 && isset($powerData['data']['job_id'])) {
        $jobs[$id] = $powerData['data']['job_id'];
    }
}

print_r($jobs);
```

---

## 7) Typische Fehlercodes

- `401 UNAUTHORIZED` – Token fehlt/ungültig.
- `403 FORBIDDEN` – Server gehört nicht zu diesem Kunden oder Aktion global deaktiviert.
- `404 NOT_FOUND` – Server oder Job nicht gefunden.
- `409 CONFLICT` – Bereits laufende Aktion / blockierter Zustand.
- `422 UNPROCESSABLE_ENTITY` – Ungültige `action`.

---

## 8) UI-Tipp für externe Webseiten

Für „alle Server verwalten“ empfiehlt sich:
- Seite lädt zuerst `/api/v1/customer/instances`.
- Pro Zeile Buttons: Start, Stop, Restart.
- Multi-Select + Batch-Button (z. B. „Ausgewählte neu starten“).
- Hintergrund-Polling für Jobstatus und Live-Statusanzeige.
