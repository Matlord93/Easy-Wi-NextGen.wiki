# Shared Storage für Gameserver

Shared Storage legt pro Node, Installationspool und Spielversion einen geprüften Build in `.easywi-game-builds` ab. Neue Instanzen erhalten vollständige Dateibäume mit eigenen Dateinamen und Rechten. Reflinks teilen die unveränderten Datenblöcke mit dem Depot. Änderungen an Spielständen, Konfigurationen, Plug-ins und Logs benötigen eigenen Platz.

- [Shared Storage auf einem bestehenden Node nachrüsten](Shared-Storage-Nachruesten.md)
- [Einen Hetzner-Server neu für Shared Storage einrichten](Shared-Storage-Hetzner.md)
- [English version](Shared-Storage.en.md)

## Voraussetzungen

| Voraussetzung | Was du prüfst |
| --- | --- |
| Aktuelles Panel und aktueller Linux-Agent | Der Node ist online und hat unter **Agenten → Node → Rollen verwalten** die Rolle **Game**. Verwende für native Spielprofile einen unterstützten x86-64-Node. Für Downloads braucht der Node ausgehenden Netzwerkzugriff auf Steam oder die vorgesehene Herstellerquelle. |
| Geeigneter Installationspool | Btrfs oder XFS mit `reflink=1`. Der ausgewählte Pfad muss Reflinks und einen atomaren Verzeichnistausch unterstützen. |
| Ein gemeinsamer Mount | `.easywi-game-builds` und das Instanzverzeichnis liegen im selben Mount. Das gilt auch bei Bind-Mounts oder separat eingehängten Unterordnern auf derselben Platte. |
| Geschützter Poolpfad | Der Agent-Dienst hat Schreibzugriff auf den Pool. Bei der Standardinstallation gehört der Pool `root` und ist für fremde Benutzer schreibgeschützt. Das Depot-Systemkonto `easywi-depot-cache` kann die übergeordneten Verzeichnisse durchlaufen. Die Gameserver laufen in ihren eigenen Benutzerverzeichnissen. |
| Geeignete Standardvorlage | Die unveränderte Installationsvorlage und der Node müssen dasselbe unterstützte Profil anbieten. Die öffentliche Steam-Installation verwendet einen anonymen SteamCMD-Login. Einzelne Profile wie DayZ und Arma 3 setzen einen auf dem Node registrierten Hersteller-Build voraus. |
| Ausreichend freier Platz | Plane Platz für mindestens einen vollständigen Build, die Vorbereitung neuer Builds und die privaten Daten jeder Instanz ein. Während Updates können mehrere Builds und temporäre Dateien gleichzeitig Platz belegen. |

Für **neue** Shared-Installationen müssen die verifizierten, entpackten Basisdateien des Spiels **größer als 5 GB** sein. Das entspricht einer Grenze von 5.000.000.000 Byte. Spielstände, Mods und das gebuchte Speicherlimit zählen bei dieser Einstufung separat.

- Zu den verfügbaren Profilen zählen CS2, CS:GO Legacy, Garry’s Mod, Team Fortress 2, Left 4 Dead, Left 4 Dead 2, Rust, Project Zomboid, ARK: Survival Evolved, 7 Days to Die, Squad, Enshrouded, DayZ und Arma 3. Das Panel prüft das konkrete Profil und den Node.
- Spiele mit bis zu 5 GB Basisgröße wie Counter-Strike: Source, Valheim, Palworld und Conan Exiles Enhanced für Linux werden bei neuen Bestellungen einzeln installiert. Minecraft verwendet eine Einzelinstallation. Hytale und Windrose verwenden für neue Instanzen ebenfalls die Einzelinstallation, solange ihre passende Basisgröße ungeklärt ist.
- Bereits gebuchte Shared-Instanzen können mit ihrem bisherigen Profil weiter starten, aktualisieren und neu installieren.

Das Enshrouded-Profil nutzt das Windows-Depot auf Linux und benötigt Wine, Xvfb und xauth. Für DayZ und Arma 3 lädst du die offiziellen Linux-Serverdateien mit einem berechtigten Steam-Konto. Registriere eine saubere Kopie der Dateien mit dem passenden Steam-App-Manifest im Zielpool. Verwende die Build-ID aus dem Manifest. Private Serverdaten und Steam-Anmeldedaten gehören in getrennte Verzeichnisse. In diesem Beispiel steht `STEAM_BUILD_ID` für die ermittelte Build-ID.

```bash
sudo easywi-agent game-depot register --game dayz --build-id STEAM_BUILD_ID \
  --pool /srv/easywi/instances --source /srv/operator/dayz-release
```

Für Arma 3 verwendest du `--game arma3` und dessen eigenes Quellenverzeichnis. Warte nach der Registrierung auf den nächsten Heartbeat des Agenten.

## Installationsart wählen

| Installationsart | Verhalten |
| --- | --- |
| **Shared Storage** | Die geeignete Vorlage verwendet Reflinks. Schlägt die Prüfung fehl, bricht der Installationsauftrag ab und meldet den Grund. |
| **Automatisch** | Bei dafür freigegebenen Vorlagen kann der Agent den Depotcache nutzen. Je nach Pfad erstellt er Reflinks, legt eine Kopie an oder installiert regulär. Kleine oder ungeprüfte Vorlagen verwenden die Einzelinstallation. |
| **Separate Vollinstallation** | Die Instanz erhält ihre eigene Installation. |

Bei einer manuellen Anlage unter **Game-Server → Neuer Server** wählst du den Node, die Vorlage und das **Instanz-Basisverzeichnis**. Aktiviere **Shared Storage verwenden**, sobald der ausgewählte Pfad und die Vorlage den Modus anbieten.

Für Bestellungen wählst du unter **Shop → Produkte & Tarife → Gameserver → Bereitstellung** den **Ziel-Agent**, gegebenenfalls das **Installations-Basisverzeichnis** und die **Installationsart**. Bei einem Produkt mit Spielauswahl müssen alle freigegebenen Vorlagen für den gewählten Shared-Pool geeignet sein.

## Pool im Agenten und im Panel einrichten

Das Beispiel verwendet `/srv/easywi/instances`. Ohne festgelegtes Instanz-Basisverzeichnis verwendet der Agent `/home`. Je nach Installation kann bereits ein anderer Standardpfad hinterlegt sein.

1. Hänge das Dateisystem am endgültigen Pfad ein. Prüfe den tatsächlichen Mount und das Dateisystem.

   ```bash
   POOL=/srv/easywi/instances
   findmnt --target "$POOL" --output TARGET,SOURCE,FSTYPE,OPTIONS
   df -h "$POOL"
   ```

2. Ergänze den absoluten Pfad unter **Agenten → Node → Agent (TS/Sinusbot) → Instanz-Basisverzeichnisse**. Trage einen Pfad je Zeile ein.
3. Ergänze den Pfad bei `file_base_dirs` in der Agent-Konfiguration. Der Standardpfad ist `/etc/easywi/agent.conf`. Lass die bisher benötigten Verzeichnisse in der kommagetrennten Liste. Wenn du zusätzlich den Standardpfad des Agenten ändern möchtest, setze `EASYWI_INSTANCE_BASE_DIR` in einem systemd-Drop-in.

   ```ini
   file_base_dirs=/home,/var/www,/srv/easywi/instances
   ```

4. Starte den Agenten nach der Konfigurationsänderung neu. Warte im Panel auf einen aktuellen Heartbeat.

   ```bash
   sudo systemctl restart easywi-agent.service
   ```

5. Öffne **Admin → Webinterface Einstellungen → Gameserver → Btrfs und Reflinks prüfen**. Wähle **Node und Installationspfad** und klicke auf **Speicher prüfen**. Für den gewählten Pfad müssen **Reflink-Kopie** und **Atomarer Verzeichnistausch** erfolgreich sein. Der Agent soll außerdem den Zugriff des Depot-Systemkontos bestätigen. Beim Node findest du die **Verzeichnisse mit erfolgreichem Reflink-Test**.

Die Prüfung verwendet kleine temporäre Testdateien. Wenn ein Pfad auf dem Root-Dateisystem liegt, kann die Prüfung den Mountpoint `/` anzeigen. Ein weiterer Btrfs-Mount auf dem Node zählt erst für Instanzen, deren Pool auf diesem Mount liegt.

## Testinstanz und tatsächlichen Verbrauch prüfen

1. Lege eine neue Testinstanz mit einem passenden Spiel wie 7 Days to Die an und wähle ausdrücklich **Shared Storage**. Prüfe nach dem ersten Start die Ports, die Live-Konsole und einen Testspielstand.
2. Öffne **Admin → Jobs → Gameserver installieren → Ausgabe**. `game_depot_mode=reflink` bestätigt den Reflink. Im Modus **Automatisch** kann `game_depot_mode=copy` erscheinen. `game_depot_reused=true` bedeutet, dass bereits ein passender Depot-Build vorhanden war.
3. Vergleiche bei Bedarf den freien Speicher vor und nach einer zweiten Instanz desselben Builds im gleichen Pool. Auf Btrfs zeigt der folgende Befehl für die Instanz den Wert **Exclusive**. Ersetze den Beispielpfad durch den tatsächlichen Instanzpfad.

   ```bash
   INSTANCE=/srv/easywi/instances/gs123
   sudo btrfs filesystem du -s "$INSTANCE"
   df -h "$INSTANCE"
   ```

Eine Angabe von beispielsweise 17 GB in `du -sh` kann bei mehreren Instanzen dieselben Reflink-Blöcke mehrfach zählen. `df` zeigt die Belegung der gesamten Partition. Auf Btrfs und XFS zeigt das aktuelle Panel nach dem nächsten erfolgreichen Speicherscan die exklusiv belegten Dateibereiche einer Reflink-Instanz. Das gebuchte Kontingent steht separat. Für dessen Durchsetzung zählt die vollständige sichtbare Dateigröße.

## Updates und Betrieb

- Unter **Admin → Webinterface Einstellungen → Gameserver → Gemeinsame Gameserver-Builds prüfen** stellst du die tägliche **Prüfzeit (UTC)** ein und entscheidest, ob verfügbare Updates sofort eingespielt werden. Standardmäßig wechselt die Instanz beim nächsten geeigneten Neustart im Panel auf den vorbereiteten Build. Einige Spiele erfordern dafür ein geordnetes Speichern und Beenden.
- Sichere Spielstände, Konfigurationen und private Dateien auch bei Shared Storage außerhalb des Pools. Der gemeinsame Build ist die Installationsbasis und ersetzt kein Backup.
- Eine Änderung des Standardpfads am Node oder der Installationsart eines Shop-Produkts wirkt auf zukünftige Installationen. Für eine vorhandene Einzelinstallation nutze die Anleitung zur [Nachrüstung und Übernahme der Spielstände](Shared-Storage-Nachruesten.md).

## Wenn Shared Storage nicht angeboten wird

| Befund | Prüfung |
| --- | --- |
| Im Panel fehlt der passende Pfad | Prüfe beide Pfadangaben, den Agent-Dienst und seinen letzten Heartbeat. Führe die Speicherprüfung für den endgültigen Mount aus. |
| Der Pfad liegt auf ext4 oder der Test schlägt fehl | Prüfe den Mount mit `findmnt`. Verwende einen separat eingehängten Reflink-Pool oder die [Nachrüstung für ein bestehendes Datenvolume](Shared-Storage-Nachruesten.md). |
| Die Speicherprüfung klappt, die Vorlage erscheint aber ohne Shared-Option | Prüfe Spielgröße, Standardvorlage, erforderliches Spielprofil und gegebenenfalls den registrierten Hersteller-Build. Eine neue Steam-Versionssperre ist für den Shared-Tarif nicht vorgesehen. |
| Die Installation meldet getrennte Mounts | Prüfe `findmnt --target` für den Pool und den exakten Instanzpfad. Platziere Instanz und Cache auf demselben Mount. |
| Nach dem Start fehlen Meldungen in der Live-Konsole | Aktualisiere Panel und Agent und starte die Instanz regulär über das Panel neu. Die Linux-Standardvorlage von 7 Days to Die schreibt danach die Ausgabe in die Live-Konsole und in `output_log__*.txt`. |
