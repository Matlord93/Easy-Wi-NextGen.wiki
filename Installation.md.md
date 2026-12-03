# Installation

Dieses Dokument beschreibt die vollständige Installation des **Easy-Wi NextGen** Panels sowie der Agent/Runner-Komponenten.

## 1) Systemvoraussetzungen

### Panel (Core/Web)
- Linux-Server (Debian/Ubuntu, RHEL/Alma/Rocky, Arch)
- PHP **>= 8.4**
- Webserver: **Nginx** oder **Apache**
- Datenbank: **MariaDB/MySQL** oder **PostgreSQL**
- **Composer** und **Git**

### Agent/Runner
- Linux-Server mit **systemd**
- Root-Zugriff
- `curl` oder `wget`
- `sha256sum`

Für Gameserver mit gemeinsam genutzten Builds findest du die Anforderungen und die Einrichtung unter [Shared Storage](Shared-Storage.md). Für bereits eingerichtete Nodes gibt es die Anleitung zum [Nachrüsten von Shared Storage](Shared-Storage-Nachruesten.md). Für Hetzner beschreibt die [Anbieteranleitung](Shared-Storage-Hetzner.md) die Schritte für Cloud- und Dedicated-Server.

## 2) Server vorbereiten

1. **System aktualisieren**
   - Debian/Ubuntu: `apt update && apt -y upgrade`
   - RHEL/Alma/Rocky: `dnf -y upgrade`

2. **Basis-Pakete installieren**
   - Debian/Ubuntu: `apt -y install curl git unzip`
   - RHEL/Alma/Rocky: `dnf -y install curl git unzip`

3. **DNS & Firewall prüfen**
   - Panel-Domain korrekt auflösen
   - Firewall für HTTP/HTTPS freigeben

## 3) Panel installieren

### A) Automatischer Installer (Linux)

```bash
curl -fsSL https://raw.githubusercontent.com/Matlord93/Easy-Wi-NextGen/main/installer/easywi-installer-panel-linux.sh -o easywi-installer-panel-linux.sh
chmod +x easywi-installer-panel-linux.sh
sudo ./easywi-installer-panel-linux.sh \
  --mode standalone \
  --install-dir /var/www/easywi \
  --db-driver mysql \
  --db-host 127.0.0.1 \
  --db-name easywi \
  --db-user easywi \
  --db-password <PASSWORT> \
  --web-hostname panel.example.com
```

Nach dem Installer `/install` im Browser aufrufen und Admin-Account anlegen.

> Hinweis zu MariaDB/MySQL: Nutze für das Panel einen eigenen DB-User (z. B. `easywi`) statt `root`.
> Auf Debian/Ubuntu ist `root@localhost` oft per `unix_socket` abgesichert und führt sonst zu
> `SQLSTATE[HY000] [1698] Access denied` in der Panel-Laufzeit.

### B) Automatischer Installer (Windows)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Invoke-WebRequest -Uri https://raw.githubusercontent.com/Matlord93/Easy-Wi-NextGen/main/installer/easywi-installer-menu-windows.ps1 -OutFile easywi-installer-menu-windows.ps1
.\easywi-installer-menu-windows.ps1 -Mode PanelAgent -InstallDir C:\easywi -DbPassword "<PASSWORT>" -CoreUrl "https://panel.example.com" -BootstrapToken "<TOKEN>"
```

Für reine Webinterface-Installationen `-Mode Panel` verwenden; für reine Agent-Installationen `-Mode Agent`. Ohne `-Mode` startet das interaktive Windows-Menü.

### C) Standalone / Manuell (ohne Installer)

Diese Anleitung ist für alle, die den Installer nicht nutzen möchten oder können.

1. **Quellcode bereitstellen**
   ```bash
   git clone <REPOSITORY_URL> easywi
   cd easywi/core
   ```

2. **Abhängigkeiten installieren**
   ```bash
   composer install --no-dev --optimize-autoloader
   ```

3. **Benötigte Pakete installieren**
   - Debian/Ubuntu (Beispiel):
     ```bash
     apt update && apt -y install \
       nginx \
       mariadb-server \
       php8.4 php8.4-fpm php8.4-cli php8.4-common \
       php8.4-mysql php8.4-pgsql php8.4-xml php8.4-intl php8.4-mbstring \
       php8.4-curl php8.4-zip php8.4-gd \
       git unzip curl
     ```
   - RHEL/Alma/Rocky (Beispiel):
     ```bash
     dnf -y install \
       nginx \
       mariadb-server \
       php php-fpm php-cli php-common \
       php-mysqlnd php-pgsql php-xml php-intl php-mbstring \
       php-curl php-zip php-gd \
       git unzip curl
     ```
   - Optional: Ersetze MariaDB durch PostgreSQL, falls gewünscht.

4. **Umgebung konfigurieren**
   - `.env` oder `.env.local` anlegen
   - Wichtige Einträge:
     - `APP_ENV=prod`
     - `APP_SECRET=<einzigartiger_wert>`
     - `TRUSTED_PROXIES=127.0.0.1`
     - `TRUSTED_HOSTS=^(panel\.example\.com)$`
   - DB- und SFTP-Credentials werden **nicht** in `.env` gespeichert (siehe [Fehlerbehebung](Fehlerbehebung.md)).

5. **Datenbank vorbereiten**
   ```bash
   php bin/console doctrine:database:create --if-not-exists
   php bin/console doctrine:migrations:migrate
   ```

6. **Webserver konfigurieren**
   - Document Root auf `core/public` setzen
   - PHP-FPM aktivieren
   - Optional: HTTPS/TLS via Reverse-Proxy oder Let’s Encrypt

7. **Erstinstallation im Browser**
   - Panel öffnen und `/install` aufrufen
   - Admin-Account anlegen
   - Danach `/install` deaktiviert

### D) Plesk

1. Domain anlegen (z. B. `panel.example.com`)
2. PHP-Version >= 8.4 einstellen
3. Repository verbinden oder Dateien hochladen
4. Document Root auf `core/public` setzen
5. Abhängigkeiten installieren: `composer install --no-dev --optimize-autoloader`
6. `.env` konfigurieren und Migrationen ausführen

### E) aaPanel

1. Website anlegen
2. PHP-Version >= 8.4 einstellen
3. Datenbank anlegen
4. Dateien bereitstellen
5. Document Root auf `core/public` setzen
6. `composer install --no-dev --optimize-autoloader`
7. Migrationen ausführen

## 4) Agent & Runner installieren

### Automatisch (empfohlen)

```bash
curl -fsSL https://raw.githubusercontent.com/Matlord93/Easy-Wi-NextGen/main/installer/easywi-installer-linux.sh -o easywi-installer-linux.sh
chmod +x easywi-installer-linux.sh
sudo ./easywi-installer-linux.sh \
  --core-url https://panel.example.com \
  --bootstrap-token <TOKEN> \
  --roles game,web,dns,mail,db
```

Prüfen:
```bash
systemctl status easywi-agent.service
journalctl -u easywi-agent.service -n 50 --no-pager
```

> Hinweis: Der normale `easywi-agent` stellt die internen Game-/Sinusbot-Endpunkte bereits mit bereit.
> Separate `gamesvc`/`sinusbotsvc` Dienste sind bei der Linux-Installation nicht erforderlich.

> Hinweis: Der **Bootstrap-Token** wird erst nach der Panel-Ersteinrichtung erzeugt.
> Falls das Panel noch nicht eingerichtet ist, zuerst die Panel-Installation abschließen
> oder die manuelle Agent-Installation verwenden.

### Manuell

1. **Binary herunterladen**
   ```bash
   curl -fsSL https://github.com/Matlord93/Easy-Wi-NextGen/releases/latest/download/easywi-agent-linux-amd64 -o /usr/local/bin/easywi-agent
   chmod +x /usr/local/bin/easywi-agent
   ```

2. **Konfiguration**
   ```bash
   sudo tee /etc/easywi/agent.conf <<'CONF'
   API_URL=https://panel.example.com
   AGENT_TOKEN=<TOKEN>
   CONF
   sudo chmod 600 /etc/easywi/agent.conf
   ```

3. **Systemd-Service**
   ```bash
   sudo tee /etc/systemd/system/easywi-agent.service <<'SERVICE'
   [Unit]
   Description=EasyWI Agent
   After=network-online.target
   Wants=network-online.target

   [Service]
   Type=simple
   ExecStart=/usr/local/bin/easywi-agent --config /etc/easywi/agent.conf
   Restart=on-failure

   [Install]
   WantedBy=multi-user.target
   SERVICE

   sudo systemctl daemon-reload
   sudo systemctl enable --now easywi-agent.service
   ```

4. **Runner (optional)**
   ```bash
   curl -fsSL https://github.com/Matlord93/Easy-Wi-NextGen/releases/latest/download/easywi-runner-linux-amd64 -o /usr/local/bin/easywi-runner
   chmod +x /usr/local/bin/easywi-runner
   ```

## 5) Nach der Installation

- Panel im Browser öffnen
- Admin-Account erstellen
- Agenten verbinden
- Rollen (Game, Web, DNS, Mail, DB) zuweisen

Weiter mit: [Erste Schritte & Grundkonfiguration](Erste-Schritte.md)
