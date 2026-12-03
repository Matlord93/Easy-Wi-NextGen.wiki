[Matlord93](https://github.com/Matlord93)
    [webinterface](https://github.com/Matlord93/webinterface)

Repository navigation

    [Code](https://github.com/Matlord93/webinterface)
    [Issues2 (2)](https://github.com/Matlord93/webinterface/issues)
    [Pull requests](https://github.com/Matlord93/webinterface/pulls)
    [Agents](https://github.com/Matlord93/webinterface/agents?author=Matlord93)
    [Projects](https://github.com/Matlord93/webinterface/projects)
    [Security and quality](https://github.com/Matlord93/webinterface/security)
    [Insights](https://github.com/Matlord93/webinterface/network/dependencies)
    [Settings](https://github.com/Matlord93/webinterface/settings)

    [webinterface](https://github.com/Matlord93/webinterface/tree/main)/[wiki](https://github.com/Matlord93/webinterface/tree/main/wiki)

/
in
[main](https://github.com/Matlord93/webinterface/tree/main)

    Edit
    Preview

Indent mode
Indent size
Line wrap mode
Editing Shared-Storage-Hetzner.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
# Shared Storage auf einem neuen Hetzner-Node

[English](Shared-Storage-Hetzner.en.md) · [Shared Storage einrichten](Shared-Storage.md) · [Bestehenden Node nachrüsten](Shared-Storage-Nachruesten.md)

Lege für Gameserver einen eigenen Btrfs-Datenpool unter `/srv/easywi/instances` an. Das Betriebssystem kann auf ext4 bleiben. Bei einem Hetzner Dedicated Root Server richtest du die Partitionen im Robot-Rescue-System ein. Bei einem Hetzner Cloud Server hängst du ein separat formatiertes Cloud Volume an.

## Dedicated Root Server im Robot

### Rescue starten und Zieldatenträger ermitteln

1. Öffne den Server im **Hetzner Robot** und aktiviere im Tab **Rescue** das Linux-Rescue-System mit deinem SSH-Schlüssel oder den bereitgestellten Zugangsdaten. Die Aktivierung gilt für den nächsten Start. Starte den Server für die Installation neu und verbinde dich per SSH als `root`. Die Rescue-Umgebung verwendet einen eigenen SSH-Hostschlüssel. Prüfe den Fingerprint bei einer Abweichung. [Hetzner Rescue-System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system/)
2. Gleiche die Geräte anhand von Pfad, Größe, Modell und Seriennummer mit deiner Bestellung ab. **installimage partitioniert und formatiert die ausgewählten Datenträger.** Führe diesen Abschnitt auf einem neuen oder ausdrücklich zur Neuinstallation freigegebenen System aus. Sichere vorhandene Daten vorher außerhalb der Zieldatenträger und prüfe die Sicherung. [Hetzner installimage](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/)

```bash
lsblk -d -o NAME,PATH,SIZE,MODEL,SERIAL
if test -d /sys/firmware/efi; then
    printf 'Rescue läuft im UEFI-Modus\n'
else
    printf 'Rescue läuft im BIOS-Modus\n'
fi
installimage
```

### Linux und den Gameserver-Pool installieren

Wähle ein geeignetes Linux-Image, zum Beispiel Ubuntu 24.04 LTS. Kontrolliere im Editor alle `DRIVE`-Zeilen. Bei zwei Datenträgern, die du vollständig spiegeln möchtest, setzt du `SWRAID 1` und `SWRAIDLEVEL 1`. installimage verwendet dafür Linux-Software-RAID und berücksichtigt alle unter `DRIVE` ausgewählten Geräte. Bei einer Installation auf einem einzelnen Datenträger verwendest du `SWRAID 0` und lässt nur dessen `DRIVE`-Eintrag aktiv. [Hetzner installimage und Software-RAID](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/)

Erhalte die vom Image erzeugte `/boot`-Zeile und nach Bedarf die Swap-Zeile. Im UEFI-Modus bleibt auch die erzeugte EFI-Systempartition erhalten, typischerweise `PART /boot/efi esp 256M`. Ersetze die bisherigen Datenzeilen für `/` und gegebenenfalls `/home` durch dieses Beispiel. Passe die 64 GB für das Betriebssystem an den Bedarf deines Nodes an. Die Zeile mit `all` verwendet den verbleibenden Platz und steht zuletzt. [Hetzner UEFI](https://docs.hetzner.com/robot/dedicated-server/operating-systems/uefi/) · [Partitionsregeln in installimage](https://github.com/hetzneronline/installimage/blob/65350f663b6007c6a872afc1d6a2e788bd0b97a7/functions.sh#L435)

```text
PART / ext4 64G
PART /srv/easywi/instances btrfs all
```

Prüfe die endgültige Liste der Laufwerke und Partitionen, speichere die Konfiguration und bestätige erst dann die Installation. Starte nach erfolgreichem Abschluss in das installierte Linux. Bei Software-RAID liegt das Btrfs-Dateisystem auf dem logischen md-Gerät. Dessen Mitglieder und Zustand zeigt `/proc/mdstat`. Ein nativer Btrfs-Verbund über mehrere einzelne Geräte benötigt eine eigene Einrichtung, da installimage diese Layoutvariante nicht anbietet. [Btrfs-Unterstützung in installimage](https://github.com/hetzneronline/installimage/blob/65350f663b6007c6a872afc1d6a2e788bd0b97a7/functions.sh#L435)

```bash
findmnt --mountpoint /srv/easywi/instances -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h -- /srv/easywi/instances
cat /proc/mdstat
```

Für den neuen Pool muss `findmnt` den exakten Mountpoint und `btrfs` als Dateisystem anzeigen. Kläre einen fehlenden Mount oder ein degradiertes RAID, bevor du den Agenten auf diesem Pfad provisionierst.

## Hetzner Cloud mit eigenem Gameserver-Volume

Erstelle den Cloud Server mit einem normalen Linux-Image und deinem SSH-Schlüssel. Erstelle und verbinde danach ein leeres **Volume** in der Hetzner Console. Wähle **Manuell**. Die automatische Einrichtung bietet ext4 und XFS. Für Btrfs formatierst und mountest du das Gerät im Gast. Jedes Volume lässt sich jeweils mit einem Cloud Server verbinden. [Hetzner Cloud Volume erstellen](https://docs.hetzner.com/cloud/volumes/getting-started/creating-a-volume/) · [Cloud-Volume-FAQ](https://docs.hetzner.com/cloud/volumes/faq/)

Bei einer Ubuntu- oder Debian-Installation installierst du `btrfs-progs` und prüfst das Volume als Administrator. Übernimm den tatsächlichen stabilen Gerätepfad aus **Konfiguration anzeigen** des Volumes. `/dev/disk/by-id/scsi-0HC_Volume_DEINE_ID` dient unten als Platzhalter. Gleiche das aufgelöste Gerät mit der Volume-ID und der Größe aus der Console ab. [Hetzner-Anleitung zum Einhängen eines Volumes](https://community.hetzner.com/tutorials/howto-linux-mount)

```bash
sudo apt update
sudo apt install btrfs-progs

DATA_DEV=/dev/disk/by-id/scsi-0HC_Volume_DEINE_ID
readlink -f "$DATA_DEV"
lsblk -o NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
sudo wipefs --no-act "$DATA_DEV"
```

Führe die Formatierung erst aus, wenn das gewählte Volume eindeutig identifiziert, leer und ungemountet ist. Eine vorhandene Signatur, Partition oder ein Mountpoint erfordert eine neue Prüfung. `mkfs.btrfs` erstellt ein neues Dateisystem auf dem angegebenen Gerät.

```bash
sudo mkfs.btrfs -L easywi-games "$DATA_DEV"
sudo install -d -m 0755 /srv/easywi/instances
sudo blkid -s UUID -o value "$DATA_DEV"
```

Ergänze in `/etc/fstab` genau einen Eintrag für diesen Mountpoint. Setze die tatsächlich ausgegebene UUID ein.
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
Attach files by dragging & dropping, selecting or pasting them.