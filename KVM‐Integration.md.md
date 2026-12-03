# KVM-Integration

Stand: 12.11.2026. KVM wird im bestehenden Panel unter **Systemmodule → KVM** verwaltet. Die Verbindung läuft über den signierten EasyWI-Agent und lokale libvirt-Aufrufe. Der Proxmox-API-Client ist davon unabhängig.

## Funktionsumfang

- Nodes, bestehende VMs und den zuletzt vom Agent gemeldeten Zustand anzeigen; Aufträge mit Wartestatus, laufender Ausführung, Ergebnis und Fehler anzeigen.
- Versionierte, unveränderliche qcow2-Templates mit HTTPS-Download und SHA256-Prüfung importieren.
- Eine eigenständige VM-Disk aus einem Template erstellen und vergrößern. Die VM kann nach der Installation automatisch starten.
- Cloud-Init mit eigener VM-UUID, Hostname, Benutzer und bis zu acht öffentlichen SSH-Schlüsseln erzeugen. SSH-Passwortanmeldung bleibt standardmäßig deaktiviert. Der VM-Benutzer erhält sudo-Rechte innerhalb der VM.
- Start, Shutdown, erzwungenes Stoppen, Reboot, Suspend, Resume und Autostart verwalten.
- CPU und RAM dauerhaft konfigurieren, ohne mehrere unabhängige `setvcpus`-/`setmem`-Änderungen aneinanderzureihen.
- Interne Snapshots erstellen, zurückspielen und löschen. Beim Zurückspielen gelten weiterhin die aktuell hinterlegten CPU-/RAM-Limits.
- Eigenständige qcow2-Backups erstellen, mit Prüfsumme verwalten, in dieselbe VM zurückspielen und gezielt löschen. Der Datenträger vor dem Restore bleibt als Rückfallkopie erhalten.
- Private NAT- und isolierte libvirt-Netzwerke mit eigener Bridge anlegen. Bestehende libvirt-Netzwerke und ausdrücklich freigegebene Host-Bridges für neue VMs auswählen.

Die Hostverwaltung ist auf Administratoren beschränkt. Zugewiesene Kunden erhalten ihre VM-Ansicht und VNC-Konsole gemäß [VM-Konsolen](VM-Konsolen.md). Bestehende libvirt-VMs ohne EasyWI-Manifest werden angezeigt und nicht automatisch übernommen. Ressourcenänderungen, Snapshot-Aktionen und Backup-Aktionen benötigen eine vollständig ausgeschaltete VM. Live-Backups, externe Snapshots, frei eingegebenes Domain-XML, Host-Passthrough und Gast-Passwörter sind nicht Bestandteil dieses Ablaufs.

## Host vorbereiten

Panel und Agent müssen auf denselben Änderungsstand aktualisiert sein. Der Agent meldet `metadata.kvm_managed.version = 1` und die erkannten Voraussetzungen. Bei einem Agent ohne diese Fähigkeit oder einem mehr als fünf Minuten alten Heartbeat nimmt das Panel keine neuen verwalteten Aufträge an.

Für Debian/Ubuntu benötigt der KVM-Host die Pakete `qemu-kvm`, `libvirt-daemon-system`, `libvirt-clients`, `qemu-utils` und `cloud-image-utils`. `virsh`, `qemu-img` und `cloud-localds` müssen im PATH des Agent-Dienstes liegen. Die Hostinstallation benötigt Linux auf x86_64 und ein zugängliches `/dev/kvm`. Bei verschachtelter Virtualisierung muss der äußere Hypervisor Hardwarevirtualisierung durchreichen.

Der Dienstbenutzer des Agent benötigt Zugriff auf libvirt, KVM und seinen Storage. Ein eigener Dienstbenutzer mit passenden libvirt-/KVM-Rechten ist möglich; der neue Code benötigt keine Shell und baut keine sudo-Befehle zusammen. Die libvirt-DAC-/AppArmor-/SELinux-Regeln müssen QEMU den Zugriff auf die VM-Disk und die Cloud-Init-ISO gestatten. Auch sämtliche Elternverzeichnisse müssen für den jeweiligen QEMU-Benutzer durchquerbar sein. Insbesondere einen bereits privat angelegten Elternpfad `/var/lib/easywi` mit `namei -l` prüfen; dessen Rechte werden vom Agent nicht pauschal gelockert.

Optionale Umgebungsvariablen im systemd-Drop-in des Agent:

```ini
[Service]
Environment=EASYWI_KVM_ROOT=/var/lib/easywi/kvm
Environment=EASYWI_KVM_URI=qemu:///system
# Nur tatsächlich vorhandene, vom Hostbetreiber freigegebene Bridges:
# Environment=EASYWI_KVM_BRIDGES=br-guests,br-private
# Nur bei einem bewusst vertrauenswürdigen privaten HTTPS-Image-Mirror:
# Environment=EASYWI_KVM_IMAGE_HOSTS=images.intern.example
```

`EASYWI_KVM_URI` akzeptiert ausschließlich `qemu:///system` oder `qemu:///session`. Unter **Agenten → Rollen verwalten** weist der Betreiber dem gewünschten Agenten die Rolle **KVM** zu. Beim Speichern erhält dieser Agent den Auftrag zur Host-Einrichtung. Die Paketinstallation auf Debian oder Ubuntu benötigt Root-Rechte und einen aktualisierten Agenten. Unter **KVM → Host → KVM-Host einrichten** lässt sich die Einrichtung mit zugewiesener Rolle wiederholen. Beim Abwählen der Rolle blockiert das Panel wartende Installationsaufträge. Bereits installierte Dienste und vorhandene VMs bleiben erhalten.

Die Einrichtung verwendet `qemu:///system` und lässt die Verwaltung physischer Bridges beim Betreiber. Netzwerknamen aus vorhandenen libvirt-Netzwerken werden vor dem Anbinden auf ihren aktiven Zustand geprüft. Physische Bridge-Namen müssen sowohl in der Betreiberfreigabe als auch unter `/sys/class/net/<name>/bridge` vorhanden sein.

Neue verwaltete Netzwerke heißen `easywi-*`. Die IPv4-Subnetze müssen korrekt ausgerichtete private `/24` bis `/28` sein. Überlappungen mit Hostadressen, Hostrouten und vorhandenen libvirt-Netzen werden zurückgewiesen. Ein Netzwerk mit zugewiesenen VMs kann nicht gestoppt werden; dafür werden aktive und persistente VM-Konfigurationen einschließlich direkter Bridge-Anbindungen geprüft. Die UUID verhindert, dass ein namensgleich ersetztes Netzwerk versehentlich verwaltet wird.

## VM-Nummern

Im KVM-Host können Betreiber einen Vergabebereich speichern und eine freie Nummer beim Erstellen einer VM vorgeben. Bei leerem Nummernfeld verwendet der Agent die nächste freie Nummer des Bereichs. Ohne Bereich bleiben bestehende Abläufe und UUIDs gültig. Easy-WI speichert die Nummer im Gastmanifest und reserviert sie während der Erstellung unter der Hostsperre. Nummernbereiche und Gastmanifeste gehören zum Host-Backup.

## Feste IP-Adressen

Unter **KVM → Host → Netzwerk → IP-Adresspools** lässt sich je aktivem libvirt-Netz oder freigegebener Bridge ein IPv4- und ein IPv6-Pool einrichten. Beide benötigen einen Bereich, ein Präfix, ein Gateway und einen erreichbaren DNS-Server. Gateway und DNS-Server liegen außerhalb des Vergabebereichs. IPv6 unterstützt Link-Local-Gateways. Der Bereich muss exklusiv für diesen Host reserviert sein. Das gilt auch bei einem gemeinsam mit Proxmox oder anderen KVM-Hosts genutzten Netz.

- In einem von libvirt adressierten Netz müssen Präfix und Gateway zur Netzdefinition passen. Der Agent prüft DHCP-Bereiche und DHCP-Reservierungen beim Speichern und beim Erstellen einer VM. In einer externen Bridge koordiniert der Betreiber die Bereiche mit dem dortigen DHCP-Server und manuell vergebenen Adressen.
- Beim Anlegen eines neuen NAT-Netzes lässt sich der Beginn des DHCP-Bereichs verschieben. Für `192.168.150.0/24` kann DHCP beispielsweise bei `192.168.150.100` beginnen. Ein fester Pool kann dann `192.168.150.10` bis `192.168.150.99` mit Gateway und DNS `192.168.150.1` verwenden. Ein isoliertes Netz benötigt für externe DNS-Nutzung einen erreichbaren DNS-Server im Netz.
- Beim Erstellen der VM **Feste Adressen aus dem gewählten Netz** auswählen. Der Agent übernimmt Adressen, Standardrouten und DNS in den Cloud-Init-Seed für die MAC-Adresse der VM. Bei einem vollen Pool wird die Erstellung vor dem Kopieren des Images abgelehnt. DHCP bleibt die Voreinstellung für neue VMs.
- Pooländerungen und das Entfernen einer Pool-Konfiguration betreffen künftige VMs. Bestehende Reservierungen stehen im VM-Manifest. Der Agent gibt die Adressen bei abgeschlossener VM-Stilllegung wieder frei. Ein Gast mit fehlender libvirt-Definition hält seine Adressen bis zur Klärung weiter reserviert. Netzwerkwechsel für Gäste mit reservierten Adressen sind gesperrt.

`address-pools.json` und `instances/<vm-uuid>/manifest.json` gehören zur Sicherung des Host-Storages.

Im KVM-Shop-Produkteditor kann der Betreiber **Feste Adressen aus dem IP-Pool** auswählen. Dazu muss der Ziel-Agent im gewählten Netz einen eingerichteten Pool im aktuellen Bestand melden. Das Verkaufskapazitätsbudget des Shops gilt weiterhin. Die endgültige Adressvergabe erfolgt beim Anlegen der VM auf dem Host. Scheitert die Pool-Prüfung des Agenten vor dem Anlegen der VM, endet der Vertrag ohne Nutzungsgebühr und die Verkaufskapazität wird wieder freigegeben.

Unter **Zugang** kann der Kunde bei ausgeschalteter VM zwischen zwei
reservierten Adressen je Adressfamilie wechseln. Der Agent reserviert die
zweite Adresse beim ersten Wechsel aus demselben Pool und hält beide bis zur
Löschung der VM. Der Wechsel aktualisiert das Cloud-Init-Laufwerk für den
nächsten Start und erhält die vorhandenen SSH-Hostschlüssel. Die Funktion
setzt einen Agenten mit `address_switch_version` voraus.

## Templates und Cloud-Init

Im Panel zuerst **Bestand abrufen**, anschließend ein Cloud-Image importieren. Template-Kennung und Version bilden einen unveränderlichen Katalogschlüssel, beispielsweise `ubuntu--24.04-v1`. Für eine neue Image-Datei eine neue Version anlegen. Der SHA256-Wert muss aus einer vertrauenswürdigen Herstellerquelle stammen. Es werden nur eigenständige, unverschlüsselte und saubere qcow2-Dateien ohne externe Backing-/Data-Dateien oder eingebettete Snapshots importiert. HTTPS-Zertifikate werden geprüft, Redirects erneut validiert und private Downloadziele ohne Betreiberfreigabe abgewiesen. Die Downloadverbindung erfolgt direkt vom Agent.

Downloads sind auf 8 GiB tatsächliche Dateigröße und sieben Minuten begrenzt; die virtuelle Diskgröße darf 2 TiB nicht überschreiten. Images werden nach SHA256 abgelegt und vor jeder Provisionierung erneut gehasht. VMs erhalten eine eigene qcow2-Kopie; sie sind nicht von einem beschreibbaren gemeinsamen Basisimage abhängig. Das Template muss bereits Cloud-Init und das gewünschte Betriebssystem enthalten.

Öffentliche SSH-Schlüssel werden auf dem Agent tatsächlich geparst. Optionen in `authorized_keys`, private Schlüssel und beliebige Cloud-Init-Skripte werden nicht angenommen. Der erzeugte Seed enthält nur strukturierte Metadaten, die gewählte Netzkonfiguration und die öffentlichen Zugangsschlüssel. VM-UUID und MAC-Adresse bleiben bei Ressourcenänderungen und Restore stabil. Cloud-Init erzeugt beim ersten Start neue SSH-Hostschlüssel; der tatsächliche erste Gaststart bleibt Teil der Live-Abnahme.

Grenzen pro VM: 1–256 vCPU, 128–1.048.576 MiB RAM und 1–2.048 GiB Disk. Die Disk muss mindestens so groß wie das gewählte Template sein. Die Limits werden in der persistenten libvirt-Konfiguration gesetzt und zusätzlich im Hostmanifest hinterlegt. RAM/CPU werden nur bei ausgeschalteter VM geändert. Die Oberfläche zeigt sowohl die hinterlegten Werte als auch die zuletzt gemeldeten libvirt-Ressourcen. Die Disk wird beim Erstellen festgelegt; nachträgliche Gast-Dateisystemvergrößerung ist kein Panelvorgang.

## Storage, Backups und Wiederholungen

Der lokale Storage enthält:

```text
templates/<kennung>--<version>.json
images/<sha256>.qcow2
instances/<vm-uuid>/{manifest.json,domain.xml,disk.qcow2,seed.iso,...}
backups/<vm-uuid>/<backup-uuid>/{manifest.json,disk.qcow2}
operations/<vorgangs-uuid>.json
networks/<easywi-name>.{json,xml}
```

Das Panel übermittelt IDs und strukturierte Werte, keine frei wählbaren Dateipfade. Der Agent weist Symlinks im verwalteten Storage und abweichende Domain-UUIDs, Diskquellen, Netzwerkanbindungen oder zusätzliche Hostgeräte zurück. Alle Prozesse verwenden feste Argumentlisten. `LC_ALL=C` hält libvirt-Zustände unabhängig von der Hostsprache auswertbar.

Ein Hostlock serialisiert die verwalteten Aufträge. Jede Mutation erhält eine Vorgangs-UUID; ein persistentes Journal mit Payload-Hash liefert bei Wiederholung dasselbe Ergebnis. Gleichzeitige doppelte Aufträge führen die Mutation nur einmal aus. Eine andere Aktion mit derselben UUID wird abgewiesen. Das Panel verwendet für wiederholte Formulareingaben auch bereits abgeschlossene Agentaufträge erneut. Gleichzeitige verschiedene Aufträge können mit „Host busy“ enden und müssen nach Abschluss des laufenden Vorgangs neu eingereicht werden.

Vor dem Restore werden Backup-Zuordnung, SHA256, qcow2-Struktur und der ausgeschaltete VM-Zustand geprüft. Vorhandene Snapshots müssen zuerst bewusst gelöscht werden. Die neue Disk wird separat vorbereitet, danach atomar ausgetauscht. Schlägt die anschließende Definition fehl, wird die vorherige Disk zurückgesetzt. Nach erfolgreichem Restore bleibt `before-restore-<vorgangs-uuid>.qcow2` zur manuellen Rücknahme liegen. Diese Dateien verbrauchen Speicher und müssen nach bestätigter Abnahme gezielt vom Betreiber aufgeräumt werden. Backups liegen auf demselben Host; eine externe Sicherung des verwalteten Storages bleibt erforderlich.

Jeder verwaltete Auftrag hat eine Gesamtlaufzeit von höchstens zwölf Minuten; einzelne Programme höchstens zehn Minuten. Für sehr große Disks, langsame Storages oder Downloads oberhalb der Grenzen ist ein gesonderter Hintergrund-Backupablauf erforderlich. Das Panel zeigt Laufzustände, keinen geschätzten prozentualen Fortschritt.

Bei Prozessabbruch, Timeout mit unklarem Ergebnis oder nicht persistierbarem Abschluss bleibt ein Vorgang als unbestätigt gespeichert. Weitere Mutationen werden dann gesperrt; lesendes Inventar bleibt verfügbar. Der Betreiber muss den konkreten Vorgang, libvirt-Zustand und beteiligte Dateien auf dem Host prüfen. Erst nach Klärung den vorhandenen Journaleintrag unter Beibehaltung seines Hashes als abgeschlossen/fehlgeschlagen markieren. Den Eintrag nicht einfach löschen: Sonst könnte ein alter Auftrag erneut ausgeführt werden. Journale und VM-Manifeste gehören zur Sicherung des Storages.

## Übernahme und Live-Abnahme

Die Kundenzuweisung und Konsole benötigen `Version20261112040000`. Die verschlüsselte Passwortübergabe benötigt `Version20261123120000`. Auftragsstatus und beobachtete Bestände werden in den bestehenden `agent_jobs` gespeichert; neue Hostmanifeste werden erst beim Verwenden der Funktionen angelegt. Alte KVM-Jobtypen und `KvmJobService` bleiben für bestehende Integrationen erhalten. Die neue Oberfläche nutzt ausschließlich den verwalteten Vertrag. Alte Aufträge sollten vor dem Test der neuen Verwaltung abgearbeitet sein.

1. Panel und Agent aus diesem Stand bereitstellen und Agent-Heartbeat abwarten. Hostpakete, libvirt und Storage-Rechte prüfen.
2. Den Bestand im Adminbereich abrufen. Vorhandene produktive VMs müssen als reine Anzeige erscheinen.
3. Ein vertrauenswürdiges Cloud-Image importieren und eine separate, ausgeschaltete Test-VM mit eigenem SSH-Testschlüssel und einem geeigneten Testnetz anlegen.
4. VM starten, DHCP-Adresse ermitteln und Cloud-Init-/SSH-Anmeldung prüfen. Shutdown abschließen lassen und den Bestand erneut abrufen.
5. CPU/RAM ändern und die persistenten Werte sowie den nächsten Start prüfen. Snapshot erstellen, Testdaten schreiben, ausschalten und Snapshot zurückspielen.
6. Ausgeschaltet ein Backup erstellen. Testdaten ändern, ausschalten, vorhandene Test-Snapshots bewusst löschen und Backup wiederherstellen. Daten, aktuelle Ressourcen und Rückfalldisk prüfen.
7. Ein separates NAT-/isoliertes Testnetz erstellen; Überlappung und Stoppsperre bei Zuweisung prüfen. Bestehende Management-Bridges erhalten ihre Hostkonfiguration.

Automatisierte Prüfungen und deren Grenzen stehen in `docs/reports/kvm-erweiterung.md`. Es wurde aus dieser Cloud-Aufgabe kein Zugriff auf `ameserver` und kein beschleunigter Gaststart durchgeführt.

## Zugang und Neuinstallation im Kundenbereich

Im Reiter **Zugang** stehen die von Easy-WI zugewiesenen IP-Adressen. Über die
Gastagent-Prüfung lassen sich die tatsächlichen Adressen im Gast abrufen.
Dort lässt sich ein Root-Passwort erzeugen oder ein eigenes Passwort setzen.
Die laufende Linux-VM muss einen aktiven QEMU Guest Agent haben. Erst nach
Bestätigung im Gast kann der zugewiesene Kunde das Passwort im Panel einmal
abrufen. Die Freigabe endet 24 Stunden nach der Erstellung des Passworts.
Das Panel speichert es für die Übergabe verschlüsselt. Der stündliche
Aufräumlauf des Panels entfernt abgelaufene Übergaben aus der Datenbank.
Der Agent erhält einen Hash. Die SSH-Anmelderegeln des Gasts gelten weiterhin.
Bei einer Passwortänderung oder Neuinstallation im Kundenbereich speichert das
Panel den Agentenauftrag und die verschlüsselte Passwortübergabe gemeinsam.
Schlägt das Speichern fehl, erhält der Agent keinen Auftrag.

Auf einem aktualisierten Host-Agenten startet die automatische Einrichtung
neuer Shop-VMs aus der gebuchten Vorlage. Nach dem frischen Cloud-Init-Abschluss
setzt der Gastagent das generierte Root-Passwort. Administratoren können bei
einer manuellen Installation einen Kunden auswählen und dieselbe Übergabe
aktivieren. Verwende bereinigte Linux-Images mit Cloud-Init und einem
funktionsfähigen QEMU Guest Agent. Bei fest vergebenen IPs bestätigt der
Gastagent alle reservierten Adressen samt Präfix auf der primären Netzwerkkarte,
bevor das Passwort gesetzt wird. Start und Netzwerk müssen innerhalb von fünf
Minuten bestätigt sein, sonst meldet der Zugangsauftrag einen Fehler.

Für die Neuinstallation muss die zugewiesene VM ausgeschaltet sein und von
ihrer Systemdisk starten. Der QEMU-Gastagent muss in der VM aktiviert und im
Cloud-Image installiert sein. Der Kunde kann die bisherige Vorlage und freigegebene
Shop-Vorlagen desselben Nodes wählen, sofern sie auf die gebuchte Disk passen.
Der Agent prüft die Vorlage anhand der Prüfsumme und tauscht die Systemdisk
erst nach ausdrücklicher Bestätigung aus. Hostname, SSH-Schlüssel, VM-ID und
Netzwerk bleiben dabei erhalten. Snapshots und gespeicherte Laufzustände
sperren den Austausch. Erst wenn Cloud-Init und die reservierten IP-Adressen
auf der primären Netzwerkkarte bestätigt sind, löscht der Agent die bisherige
Disk. Bei gewählter Passwortübergabe muss der Gastagent zusätzlich die
Passwortänderung bestätigen. Bei einem Fehler bleibt die bisherige Disk für
die Prüfung auf dem Host erhalten. Das Panel benötigt dafür einen Host-Agenten
mit `reinstall_version: 2`.

Bei einem Ausfall der Verbindung speichert der aktualisierte Agent die Zuordnung
zwischen Panel-Auftrag und lokalem Journal. Sobald die Verbindung wieder steht,
sendet er das gespeicherte Ergebnis auch nach einem Agent-Neustart. Das Panel
kann damit einen Auftrag nach Ablauf der ursprünglichen Wartezeit abschließen.
Die Meldung enthält auch die Bestätigung der Passwortänderung, falls eine
Passwortübergabe beauftragt war.

Vor dem Löschen der bisherigen Disk protokolliert der Agent den bestätigten
Gaststart. Endet der Prozess nach dem Löschen und vor dem Abschluss des Journals,
prüft der Agent nach dem Neustart die VM-Definition, die Vorlagenreferenz und
die Identität der eingebundenen Ersatzdisk. Den Auftrag schließt er erst ab,
wenn diese Nachweise zusammenpassen und die bisherige Disk bereits entfernt ist.
Ist die bisherige Disk noch vorhanden, steht sie für den bestätigten Rücktausch
zur Verfügung.

Für einen fehlgeschlagenen Auftrag mit aufbewahrter Systemdisk bietet die
Admin-Detailseite der VM **Vorherige Systemdisk wiederherstellen** an. Der
Host-Agent muss `reinstall_rollback_version: 1` melden. Nach ausdrücklicher
Bestätigung fährt er die VM bei Bedarf regulär herunter. Sobald die VM
ausgeschaltet ist, setzt er die ursprüngliche Disk und die Vorlagenreferenz
zurück. Die VM kann danach im Panel gestartet werden. Die ersetzte Disk bleibt
als `before-reinstall-rollback-<vorgangs-uuid>.qcow2` im VM-Verzeichnis und
kann nach der Abnahme gezielt vom Betreiber aufgeräumt werden.

Der Agent erfasst die ursprüngliche und die vorbereitete Systemdisk vor dem
Austausch. Endet der Agentprozess vor der Ergebnismeldung, kann der Betreiber
nach dem Neustart des Agenten und Ablauf des ursprünglichen Auftrags den
**Bestand abrufen**. Stimmen Auftrag, VM und die erfassten Datenträger überein,
erscheint der Rücktausch auf der VM-Detailseite. Bei Abbrüchen vor der Erfassung
beider Datenträger oder bei abweichenden Dateien ist eine Prüfung auf dem
Host erforderlich. Reagiert der Gast auf das Herunterfahren nicht, bleibt
der Rücktausch bis zum bestätigten Stillstand gesperrt.

## Dateisystembelegung und Kundensicht

Aktuelle Node-Agents erfassen die belegten Bytes lokaler Gast-Dateisysteme über
QEMU Guest Agent. Der Dienst muss innerhalb der VM laufen und die VM muss einen
aktivierten Guest-Agent-Kanal haben. Die Abfrage erfolgt begrenzt und ohne
zusätzlichen Hintergrunddienst. Kunden sehen ausschließlich ihre Serverkarte;
Node-Auslastung ist dem Adminbereich vorbehalten. Details:
[Erfassung, Grenzen und Prüfung](../docs/reports/vm-dateisystem-belegung-kundenansicht.md).
