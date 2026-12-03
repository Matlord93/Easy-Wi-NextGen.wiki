# VNC im Kundenbereich: Proxmox und KVM

Die zugewiesenen Proxmox- und KVM-VMs haben im Kundenbereich eine interaktive **VNC-Konsole** mit noVNC 1.7.0. Bild, Maus, Tastatur, Ctrl+Alt+Del, Trennen und Vollbild laufen über denselben Panel-Origin. Das Panel startet keine VM automatisch. Die VM muss laufen; bestehende KVM-VMs müssen einmal ausgeschaltet für VNC vorbereitet werden.

## Verbindung und Berechtigung

```mermaid
sequenceDiagram
    participant K as Kunde / noVNC
    participant P as Panel
    participant G as Konsolen-Gateway
    participant H as Proxmox / KVM-Agent
    K->>P: Ticket anfordern (Login + CSRF)
    P->>P: Kundenzuweisung und VM-Identität prüfen
    P-->>K: Einmalticket, 45 Sekunden gültig
    K->>G: WebSocket am Panel-Origin
    G->>P: Ticket einlösen + Kunden-Cookie + Gateway-Secret
    P-->>G: Serverseitiges Ziel und Zugangsdaten
    G->>H: Private VNC-Verbindung öffnen
    G->>H: RFB-Anmeldung durchführen
    G-->>K: Authentifizierter RFB-Tunnel
    loop alle 15 Sekunden
        G->>P: Sitzung und Zuweisung erneut prüfen
    end
```

Tickets werden nur als SHA256 in der Datenbank gespeichert. Sie sind an Kunde, Anbieter, Zuweisung und die konkrete Login-Sitzung gebunden und können atomar einmal eingelöst werden. Die Browseradresse enthält kein Ticket; der WebSocket verwendet es als Subprotokoll. Proxmox-API-Token, VNC-Passwort, Agent-Secret und interne Zieladresse gehen ausschließlich an das Gateway. Es erledigt die RFB-3.8-Anmeldung vor dem Durchreichen der Verbindung; noVNC erhält keine Infrastruktur-Zugangsdaten.

Das Gateway prüft den Origin exakt und erreicht nur serverseitig aufgelöste Ziele. Redirects für die Autorisierung werden nicht verfolgt. HTTPS/WSS prüft Zertifikate; für HTTP/WS sind nur Loopback-IP-Adressen erlaubt. Ein Kunde kann keine Zieladresse, Cluster-Nodes, Ports, Disk-/Socketpfade oder fremde VM-IDs vorgeben. Der Agent akzeptiert nur authentifizierte interne Verbindungen ohne Browser-Origin und verbindet ausschließlich den Unix-VNC-Socket der geprüften verwalteten Domain.

Eine Sitzung endet spätestens nach zehn Minuten bzw. bei ihrem früheren Ablaufdatum. Logout, Passwort-/Sitzungswiderruf, Änderung der Kundenzuweisung, deaktivierter Cluster oder ungültige VM-Identität schließen eine laufende Konsole beim nächsten Berechtigungsabruf. Der Abruf erfolgt alle 15 Sekunden; bei gestörter Panelverbindung kommt dessen höchstens zehn Sekunden langer HTTP-Timeout hinzu. Zum erneuten Verbinden ist ein neues Ticket notwendig. Pro Kunde werden höchstens fünf Tickets pro Minute ausgestellt; das Gateway begrenzt die Anzahl paralleler Verbindungen auf 128.

Bei Proxmox wird der aktuelle Node beim Öffnen erneut aus dem Cluster bestimmt. Der Eigentums-Tag muss sowohl im Ressourcenbestand als auch in der aktuellen VM-Konfiguration stimmen. Dadurch genügt eine wiederverwendete VM-ID oder ein veralteter Ressourcenbestand nicht. Bei einer Migration kann eine bestehende Verbindung abbrechen; erneutes Verbinden ermittelt den neuen Node. QEMU-VMs und die Proxmox-LXC-VNC-Schnittstelle verwenden denselben Ablauf. Der API-Benutzer/Token benötigt insbesondere **VM.Console** neben den bisherigen Lese-/Verwaltungsrechten.

## KVM-Zuweisung und Vorbereitung

Im Adminbereich **Systemmodule → KVM** bei der verwalteten VM einen Kunden auswählen und speichern. Die Zuweisung aktiviert dessen Kundenzugang und blendet **KVM** im Kundenmenü ein. Kunden sehen nur ihre zugewiesenen VMs mit Anzeigename, Laufzustand und Ressourcen; Hostdiagnosen, Bridges, andere Gäste und Hostpfade werden nicht ausgegeben. Die KVM-Kundenseite ergänzt hier die Konsole; die bisherige Hostverwaltung bleibt im Adminbereich.

Neue VMs erhalten automatisch eine VNC-Grafikschnittstelle mit `<listen type="socket"/>`. libvirt legt den Socket in seinem eigenen privaten Domainverzeichnis an. Es wird kein VNC-TCP-Port geöffnet und QEMU benötigt keinen Schreibzugriff auf die VM-Manifeste. Bestehende verwaltete VMs einmal vollständig ausschalten, **VNC-Konsole vorbereiten** ausführen und danach wieder starten. Das wird ausdrücklich nicht während des laufenden Gastbetriebs durchgeführt.

Der aktuelle Agent muss `kvm_managed.console_version = 1` melden. Der Agent prüft Domain-UUID, Namen, Datenträger, Netzwerkanbindung und den tatsächlichen Sockettyp. Weltweit beschreibbare Sockets sowie Ziele außerhalb der libvirt-Runtimeverzeichnisse werden zurückgewiesen. Standardpfade von systemweiter libvirt-Installation und libvirt-Benutzersitzung werden berücksichtigt; abweichende Hostkonfigurationen müssen vor der Live-Abnahme geprüft werden.

## Auf dem Panelhost bereitstellen

Die Änderung benötigt **Panel und aktualisiertes Agentbinary** sowie Migration `Version20261112040000`. Die Migration ergänzt nur `kvm_guest_assignments` und `vm_console_sessions`. Die Zeichensatzeinstellungen für den Agent-Fremdschlüssel werden aus der vorhandenen Tabelle übernommen. Alte Rechnungs-, VM- und Kundendaten bleiben erhalten.

Das Gateway ist ein eigener Betriebsmodus des vorhandenen `easywi-agent`-Binarys. Es benötigt weder eine Agent-Registrierung noch Zugriff auf dessen Konfigurationsdatei. Auf einem reinen Panelhost kann dieses Binary nur für das Gateway installiert werden; der eigentliche KVM-Agent darf auf einem anderen Node laufen.

1. Den Quellstand bzw. das daraus erzeugte Release mit PHP-Abhängigkeiten bereitstellen. Das aktualisierte Agentbinary muss `--vm-console-gateway` unterstützen.
2. Die normalen Doctrine-Migrationen im Produktionsbetrieb ausführen und den Symfony-Cache nach dem üblichen Releaseablauf aufbauen.
3. Im Adminbereich unter **Proxmox** oder **KVM** den Link
   **VM-Konsole einrichten und prüfen** öffnen. Dort werden fehlende Einrichtung,
   abweichende Secrets, ein nicht erreichbares/veraltetes Gateway und fehlende
   KVM-Agent-Fähigkeiten getrennt angezeigt. Die Seite zeigt den passenden
   Setup-Befehl mit dem tatsächlichen Browser-Origin einschließlich Port an.
   Auf dem Panelhost ausführen, auch direkt aus einem normalen Core-Release:

   ```bash
   sudo bash /var/www/easywi/core/tools/console/setup-vm-console.sh /var/www/easywi/core https://panel.example.net
   ```

   Ohne zweites Argument wird `DEFAULT_URI` aus den lokalen Umgebungsdateien
   verwendet. Bei Bedarf als drittes Argument einen passenden internen
   Panel-Origin angeben, etwa `http://127.0.0.1`, sofern dieser tatsächlich
   dasselbe Panel bedient. Als viertes Argument kann der Agentbinary-Pfad,
   als fünftes der Nginx-vhost und als sechstes das PHP-Binary angegeben werden.
   Der öffentliche Origin muss genau dem Browser-Origin entsprechen. Beim
   Quellcheckout funktioniert weiterhin der Wrapper `scripts/setup-vm-console.sh`.

4. Das Setup ergänzt den passenden Panel-vhost automatisch um die verwaltete
   WebSocket-Route, prüft `nginx -t`, startet das Gateway und lädt Nginx neu.
   Bei einem separaten HTTP-Redirect-Block und einem HTTPS-Panelblock wird nur
   der HTTPS-Panelblock ergänzt. Mehrdeutige vhosts und bereits direkt definierte
   VM-Konsolen-Locations müssen zuerst vom Betreiber geprüft werden. Die
   verwaltete Einbindung lautet:

   ```nginx
   include /etc/nginx/snippets/easywi-vm-console.conf;
   ```

   Das automatische Setup benötigt systemd und Nginx. Ein vorgeschalteter
   TLS-Proxy muss WebSocket-Upgrades, `Origin`, Cookies und
   `Sec-WebSocket-Protocol` unverändert weitergeben. Für Apache/Plesk/andere
   Proxyprofile Dienst und Route `/vm-console/ws` auf `127.0.0.1:7457` manuell
   entsprechend einrichten; das Nginx-Snippet nicht blind übernehmen.

Das Setup erzeugt bei Bedarf ein zufälliges Gateway-Secret in `.env.local`,
übernimmt es für `/etc/easywi/vm-console.env` und erhält bestehende Secrets,
CA-Pfade und den internen Panel-Origin. Vorhandene Secrets werden nicht
ausgegeben. Eine kompilierte `.env.local.php` wird mit `composer dump-env prod`
neu erzeugt; Symfony-Cache und aktives PHP-FPM werden ebenfalls aktualisiert.
`EASYWI_VM_CONSOLE_WEB_USER` kann den Benutzer für den Cache-Neubau festlegen.
Symlink-/Secret-Manager-Konfigurationen werden nicht überschrieben; dort die
folgenden Werte über den eigenen Konfigurationsweg setzen. Bei einer normalen
HTTPS-Panelinstallation richtet der Linux-Installer dieses Gateway jetzt mit
ein. Ein reiner Panelhost benötigt dafür keine Agent-Registrierung.

```ini
# Im Panel und Gateway identisch; kryptografisch zufällig und mindestens 32 Zeichen:
VM_CONSOLE_GATEWAY_SECRET=<secret>
# Zusätzlich nur im Gateway:
VM_CONSOLE_PUBLIC_ORIGIN=https://panel.example.net
VM_CONSOLE_PANEL_URL=https://panel.example.net
VM_CONSOLE_LISTEN=127.0.0.1:7457
# Optional: lesbare PEM-Datei mit zusätzlicher vertrauenswürdiger CA:
# VM_CONSOLE_CA_FILE=/etc/ssl/certs/private-infrastructure-ca.pem
```

Bei aktivierter Proxmox-Zertifikatsprüfung müssen sowohl PHP als auch Gateway einer privaten CA vertrauen. Die im Panel gespeicherte TLS-Prüfoption der jeweiligen Proxmox-Verbindung gilt auch für die Konsole; eine dort ausdrücklich deaktivierte Prüfung wird übernommen. Für Panel-Broker und entfernte KVM-Agenten bleibt die Zertifikatsprüfung aktiv. Bei KVM auf demselben Host die Agent-Service-URL auf `http://127.0.0.1:7456` setzen. Für entfernte Agenthosts eine verifizierbare HTTPS-Service-URL mit internem Reverse-Proxy bzw. vorhandenem gesicherten Servicezugang verwenden. Der Gatewaymodus eröffnet nicht den zuvor abgeschotteten Agent-Port.

Der Dienst läuft mit `DynamicUser`, ohne zusätzliche Capabilities und mit schreibgeschütztem Systemzugriff. Nach einem Austausch des Agentbinarys auch `easywi-vm-console.service` neu starten. Die lokale Browserabhängigkeit wird bereits fertig gebündelt ausgeliefert; Kunden laden keine Skripte von einem CDN. Reproduzierbarer Assetbau und Lizenztexte liegen unter `tools/vm-console-assets` und `core/public/lib/novnc`.

## Abnahme

- Dienst und Nginx-Konfiguration prüfen, dann als Testkunde nur die zugewiesenen Proxmox-/KVM-VMs öffnen.
- Bei laufender Test-VM Bild, Maus, Tastatur, Ctrl+Alt+Del, Vollbild und Trennen prüfen. Danach neu verbinden.
- Mit zweitem Kunden fremde VM-/Ticket-URLs prüfen: kein Zugriff.
- Während einer offenen Konsole die Kundenzuweisung entfernen und kontrollieren, dass die Verbindung geschlossen und eine neue Anmeldung abgewiesen wird.
- Bei Proxmox zusätzlich Nodewechsel/Migration prüfen, wenn ein Cluster verfügbar ist. Bei KVM den tatsächlichen libvirt-/QEMU-Benutzer, Socket und die Host-Sicherheitsprofile prüfen.

Die automatisierten Browserprüfungen verwenden das echte Panel, noVNC und den echten WebSocket-Gatewaycode mit synthetischen RFB-Desktops. Sie ersetzen weder eine Live-Abnahme auf `ameserver` noch den Konsolentest an einer realen Proxmox-/KVM-VM. Der Prüfbericht steht in `docs/reports/vm-konsolen.md`.
