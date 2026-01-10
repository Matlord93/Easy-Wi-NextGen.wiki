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
curl -fsSL https://raw.githubusercontent.com/easywi/easywi/main/installer/easywi-installer-panel-linux.sh -o easywi-installer-panel-linux.sh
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

### B) Automatischer Installer (Windows)

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Invoke-WebRequest -Uri https://raw.githubusercontent.com/easywi/easywi/main/installer/easywi-installer-panel-windows.ps1 -OutFile easywi-installer-panel-windows.ps1
.\easywi-installer-panel-windows.ps1 -InstallDir C:\easywi -DbPassword "<PASSWORT>"
```

### C) Standalone / Manuell

1. **Quellcode bereitstellen**
   ```bash
   git clone <REPOSITORY_URL> easywi
   cd easywi/core
   ```

2. **Abhängigkeiten installieren**
   ```bash
   composer install --no-dev --optimize-autoloader
   ```

3. **Umgebung konfigurieren**
   - `.env` oder `.env.local` anlegen
   - Wichtige Einträge:
     - `DATABASE_URL=mysql://user:pass@127.0.0.1:3306/easywi`
     - `APP_ENV=prod`

4. **Migrationen ausführen**
   ```bash
   php bin/console doctrine:migrations:migrate
   ```

5. **Webserver konfigurieren**
   - Document Root auf `core/public` setzen
   - PHP-FPM aktivieren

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
curl -fsSL https://raw.githubusercontent.com/easywi/easywi/main/installer/easywi-installer-linux.sh -o easywi-installer-linux.sh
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

### Manuell

1. **Binary herunterladen**
   ```bash
   curl -fsSL https://github.com/easywi/easywi/releases/latest/download/easywi-agent-linux-amd64 -o /usr/local/bin/easywi-agent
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
   curl -fsSL https://github.com/easywi/easywi/releases/latest/download/easywi-runner-linux-amd64 -o /usr/local/bin/easywi-runner
   chmod +x /usr/local/bin/easywi-runner
   ```

## 5) Nach der Installation

- Panel im Browser öffnen
- Admin-Account erstellen
- Agenten verbinden
- Rollen (Game, Web, DNS, Mail, DB) zuweisen

Weiter mit: [Erste Schritte & Grundkonfiguration](Erste-Schritte.md)
