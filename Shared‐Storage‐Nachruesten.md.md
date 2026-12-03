# Shared Storage auf einem bestehenden Linux-Node nachrüsten

Bei einem laufenden Node ist ein zusätzlicher, leerer Btrfs-Datenpool der einfachste Weg. Du kannst neue Shared-Gameserver darauf bereitstellen und die bestehenden Server weiter auf ihrem bisherigen Volume betreiben. Für den Umzug einer bestehenden Instanz planst du separat ein Wartungsfenster. [Voraussetzungen und unterstützte Spiele](Shared-Storage.md) · [English](Shared‐Storage‐Nachruesten.en.md)

## 1. Speicherpfad und Zielgerät ermitteln

Prüfe den heutigen Installationspfad im Panel und auf dem Node. Ergänze vor jeder Änderung eine geprüfte externe Sicherung der Spielstände und Konfigurationen, der Agent-Konfiguration und von `/etc/fstab`. Teste die Wiederherstellung an einem separaten Ziel.

```bash
OLD_POOL=/srv/easywi/instances
findmnt --target "$OLD_POOL" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
lsblk --output NAME,PATH,TYPE,PKNAME,SIZE,FSTYPE,UUID,MOUNTPOINTS,MODEL,SERIAL
```

- Bei Linux-Software-RAID zeigen `cat /proc/mdstat` und `mdadm --detail /dev/mdX` den Verbund. Bei LVM oder LUKS prüfst du den Gerätepfad mit `lsblk -s` und arbeitest mit dem vorgesehenen logischen Volume beziehungsweise dem geöffneten Mapping. Nutze das Gerät, das das Dateisystem tragen soll. Ein einzelnes RAID-Mitglied bleibt Teil des Verbunds.
- Hardware-RAID kann Linux nur ein logisches Laufwerk zeigen. Gleiche Modell, Größe und Kennung mit der Controller-Verwaltung oder dem Anbieter ab. In einer KVM-VM identifizierst du die Gastplatte über das Anbieterpanel. Die physische Datenträgerzuordnung liegt beim Hypervisor.
- Liegen Gameserver und Betriebssystem auf demselben Root-Dateisystem, verwende ein separates neues Datenvolume. Bei einem bereits geeigneten Btrfs- oder Reflink-XFS-Pool kannst du mit Schritt 3 beginnen. [Datenträger und Rescue](../docs/operations/gameserver-storage-rescue.md)

## 2. Leeres Datenvolume als Btrfs einbinden

Führe die Befehle mit Administratorrechten aus. Passe die Beispielpfade an. `mkfs.btrfs` überschreibt das Dateisystem auf dem Zielgerät. Bestätige vorher anhand von Gerätekennung und Größe, dass du das vorgesehene leere und ungemountete Volume gewählt hast. Sobald `lsblk`, `findmnt` oder `wipefs` produktive Daten, einen Mount oder unerwartete Signaturen zeigen, kläre die Zuordnung vor der Formatierung.

```bash
DATA_DEV=/dev/disk/by-id/DEIN-DATENVOLUME-part1
POOL=/srv/easywi/games-shared

readlink -f "$DATA_DEV"
lsblk --output NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
findmnt --source "$(readlink -f "$DATA_DEV")"
wipefs --no-act "$DATA_DEV"
```

Wähle für den neuen Pool einen freien, leeren Pfad. Das Beispiel verwendet `/srv/easywi/games-shared`, damit der bestehende Pfad `/srv/easywi/instances` weiterhin verfügbar ist. Erstelle Btrfs erst nach erfolgreicher Geräteprüfung und ermittle seine UUID.

```bash
mkfs.btrfs -L easywi-games "$DATA_DEV"
install -d -m 0755 -- "$POOL"
blkid "$DATA_DEV"
```

Sichere die bestehende `fstab` und ergänze genau einen Eintrag. Setze die tatsächlich ermittelte UUID und deinen endgültigen Mountpoint ein.

```fstab
UUID=<BTRFS-UUID> /srv/easywi/games-shared btrfs defaults 0 0
```

```bash
findmnt --verify --verbose &&
    mount "$POOL" &&
    findmnt --mountpoint "$POOL" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
```

Für ein neues leeres XFS-Volume kannst du alternativ `mkfs.xfs -m reflink=1` verwenden. Der entsprechende `fstab`-Typ ist `xfs`. Prüfe ein bereits vorhandenes XFS mit `xfs_info "$(findmnt -n -o TARGET --target "$POOL")"` auf `reflink=1`. Für älteres XFS ohne dieses Merkmal plane ein neues Datenvolume. [XFS-Dateisystem anlegen](https://man7.org/linux/man-pages/man8/mkfs.xfs.8.html)

## 3. Pool im Panel freigeben und testen

1. Ergänze den absoluten, vorhandenen Mountpoint unter **Agenten → Node → Agent (TS/Sinusbot) → Instanz-Basisverzeichnisse** und in der kommagetrennten Liste `file_base_dirs` der Agent-Konfiguration, üblicherweise `/etc/easywi/agent.conf`. Übernimm die bisher wirksamen Einträge. Ist die Liste noch leer, gilt der bisherige `file_base_dir` oder ohne diese Einstellung der Standard `/home,/var/www`. `EASYWI_INSTANCE_BASE_DIR` legt den Standardpfad für den Agenten fest und kann für zusätzliche Pools auf dem bisherigen Wert bleiben.
2. Prüfe, dass der Agent den Pool besitzt, dass Benutzer und andere Gruppen dort keine Schreibrechte haben und dass der Pfad für den Depot-Benutzer `easywi-depot-cache` betretbar ist. Für einen Standard-Agenten mit Root-Rechten ist ein Root-eigener Pool mit Modus `0755` geeignet, sofern auch die übergeordneten Verzeichnisse geschützt und durchquerbar sind.
3. Der Mount muss vor der Nutzung verfügbar sein. Für den Agent-Dienst kannst du in einem systemd-Drop-in unter `[Unit]` `RequiresMountsFor=/srv/easywi/games-shared` setzen. Der Agent wartet damit auf den Mount. Beachte, dass diese Abhängigkeit den gesamten Agent-Start betrifft. Verwende nach einer Änderung der Unit `systemctl daemon-reload` und starte den Agenten für die neue Konfiguration mit `systemctl restart easywi-agent.service` neu.
4. Warte auf den aktuellen Heartbeat. Führe unter **Admin → Webinterface Einstellungen → Gameserver → Btrfs und Reflinks prüfen** die Prüfung für den exakten Pool aus. Reflink, atomarer Verzeichnistausch und Zugriff des Depot-Benutzers müssen erfolgreich sein. Danach sollte der Node den Pool als geeignet melden. [Speicherprüfung und Fehlerursachen](../docs/operations/gameserver-storage-rescue.md)
5. Lege eine Testinstanz einer unterstützten Standardvorlage auf diesem Pool an und wähle **Shared Storage**. Prüfe Installation, Start, Spielbeitritt, Speichern und Neustart. Ein Unter-Mount braucht eine eigene geprüfte Pool-Konfiguration. Depot und Instanz müssen auf demselben Mount liegen. Vergleiche bei Abweichungen die **Mount-ID** der beiden existierenden Pfade mit `findmnt --target PFAD --output ID,TARGET,SOURCE,FSTYPE` in derselben Shell. Auch ein Bind-Mount desselben Geräts ist eine eigene Mount-Grenze. [Shared-Storage-Betrieb](Shared-Storage.md)

## 4. Bestehende Einzelinstallation umziehen

Der Speichermodus wird beim Anlegen oder Bestellen gesetzt. Die derzeit unterstützte Umstellung einer bestehenden Einzelinstallation auf Reflink erfolgt über eine **neu angelegte Shared-Instanz**. Der Agent meldet geprüfte geeignete Pfade für künftige Installationen im Heartbeat. Das Verschieben einer bestehenden Installation auf Btrfs behält ihren bisherigen Speichermodus.

1. Provisioniere die Zielinstanz mit demselben Spiel und einer kompatiblen Version. Prüfe, welche Installationsvariante, Mods und Spielversion die bisherigen Daten erwarten. Kläre vor dem Umschalten die Zuordnung zum Mietvertrag und nutze die reservierten Ports der Zielinstanz.
2. Speichere die alte Welt, stoppe beide Instanzen geordnet und warte laufende Backup- und Updateaufträge ab. Plane den Transfer außerhalb automatischer Neustarts und exportiere die Instanzdaten. Der Panel-Button **Wiederherstellen** ist an die ursprüngliche Instanz und deren Spielvorlage gebunden. Für den Transfer exportierst du Spielstände, private Konfiguration, Berechtigungslisten und benötigte Mods und importierst diese mit dem spieleigenen Verfahren oder per SFTP unter dem Konto der Zielinstanz.
3. Übertrage gezielt die privaten Inhalte. Verwende die neuen Startdateien, reservierten Ports und Pfade der Zielinstanz. Prüfe übernommene Einstellungen gegen die Version des neuen Servers. Die Depotdateien, Installationsbelege und `.easywi-game-builds` verwaltet der Agent am Ziel.
4. Prüfe die Welt, die Besitzrechte, das Login und den Spielbeitritt. Passe DNS und Kundenzugang bei einem neuen Endpunkt an. Wenn der Rückfall nötig wird, sichere zuerst inzwischen auf der neuen Instanz entstandene Daten, stoppe sie und schalte auf den beibehaltenen Altserver zurück. Halte den Altserver bis zur Abnahme gestoppt, sobald der Kunde auf dem Ziel spielt.
5. Für einen reinen Wechsel der Platte bei beibehaltenem Pfad kannst du einen Pool mit bisherigen Einzelinstallationen während eines Wartungsfensters vollständig kopieren. Für bereits verwaltete **Shared-Instanzen** verwende beim Wechsel auf ein anderes Dateisystem ebenfalls neue Instanzen und exportierte private Daten. Ihre Belege prüfen Geräte- und Inode-Identität und gehören zur ursprünglichen Installation. [Kopier- und Rückfallverfahren](../docs/operations/gameserver-storage-rescue.md)

## Ein separates ext4-Datenvolume offline konvertieren

Dieser Weg ersetzt Schritt 2 bei einem vorhandenen **separaten ext4-Datenvolume**. Entscheide dich zuerst zwischen dem zusätzlichen, leeren Pool und der Offline-Konvertierung. Liegen die Gameserver auf dem Root-Dateisystem, verwende den zusätzlichen Pool. Für die Konvertierung brauchst du ein geprüftes externes Backup, ausreichend freien Platz, `e2fsprogs` und eine Version von `btrfs-progs`, welche die vorhandenen ext4-Merkmale unterstützt.

Starte den Node im Rescue-Modus und identifiziere das Datenvolume erneut anhand der vorher notierten UUID und Größe. Bei RAID, LVM oder LUKS verwendest du das Gerät, das das ext4-Dateisystem trägt. Prüfe, dass es vollständig ausgehängt ist. Passe den Beispielpfad an.

```bash
DATA_DEV=/dev/disk/by-id/DEIN-EXT4-DATENVOLUME-part1
lsblk --output NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
findmnt --source "$(readlink -f "$DATA_DEV")"
```

Lass ext4 prüfen und korrigiere etwaige Fehler. Nur wenn die Prüfung sauber endet, läuft der Konverter an. Falls er fehlende Unterstützung oder zu wenig Platz meldet, verwende für den Umzug den zusätzlichen Pool.

```bash
e2fsck -f "$DATA_DEV" &&
    btrfs-convert "$DATA_DEV" &&
    blkid "$DATA_DEV"
```

Prüfe zuerst lesend, ob Spielstände und Konfigurationen im neuen Dateisystem vorhanden sind.

```bash
CHECK_MOUNT=/mnt/easywi-conversion-check
install -d -m 0755 -- "$CHECK_MOUNT" &&
    mount -t btrfs -o ro,nologreplay "$DATA_DEV" "$CHECK_MOUNT" &&
    findmnt --mountpoint "$CHECK_MOUNT" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
```

Setze nach der Prüfung mit `umount "$CHECK_MOUNT"` den Test-Mount zurück. Aktualisiere die `fstab` **des installierten Systems** mit der neuen UUID und dem Typ `btrfs`. Prüfe nach dem Normalstart den tatsächlichen Mount und wiederhole Schritt 3 für den bisherigen Poolpfad.

### Zurück zu ext4

Belasse während der Rückfallfrist das Subvolume `ext2_saved` und vermeide Balance und Defragmentierung. Sichere zwischenzeitlich entstandene Daten extern. Starte für die Rückkehr erneut Rescue, setze `DATA_DEV` wieder auf das identifizierte Datenvolume und bestätige mit `lsblk` und `findmnt`, dass es ausgehängt ist.

```bash
btrfs-convert -r "$DATA_DEV" &&
    e2fsck -f "$DATA_DEV" &&
    blkid "$DATA_DEV"
```

Der Rückfall stellt den ext4-Stand zum Zeitpunkt der Konvertierung her. Falls `e2fsck` Korrekturen vorgenommen hat, wiederhole die Prüfung, bis sie sauber endet. Stelle den ursprünglichen Mount-Eintrag in der `fstab` des installierten Systems wieder her und prüfe den Mount nach dem Normalstart. [Rescue-Schritte](../docs/operations/gameserver-storage-rescue.md#bestehendes-ext4-datenvolume-im-rescue-modus-konvertieren) · [Btrfs-Konvertierung und Rückfall](https://btrfs.readthedocs.io/en/latest/btrfs-convert.html)
