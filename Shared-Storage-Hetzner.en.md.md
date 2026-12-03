# Shared Storage on a new Hetzner node

[Deutsch](Shared-Storage-Hetzner.md) · [Set up Shared Storage](Shared-Storage.en.md) · [Retrofit an existing node](Shared-Storage-Nachruesten.en.md)

Use a separate Btrfs data pool for game servers at `/srv/easywi/instances`. The operating system can stay on ext4. On a Hetzner Dedicated Root Server, set up the partitions in the Robot Rescue System. On a Hetzner Cloud Server, attach a separately formatted Cloud Volume.

## Dedicated Root Server in Robot

### Boot Rescue and identify the target drives

1. Open the server in **Hetzner Robot** and activate the Linux Rescue System on the **Rescue** tab with your SSH key or the provided credentials. Activation applies to the next boot. Restart the server for installation and connect over SSH as `root`. The Rescue System has its own SSH host key. Verify the fingerprint if it differs. [Hetzner Rescue System](https://docs.hetzner.com/robot/dedicated-server/troubleshooting/hetzner-rescue-system/)
2. Match the device paths, capacities, models and serial numbers against your order. **installimage partitions and formats the selected drives.** Use this section on a new server or a server explicitly approved for reinstallation. Back up existing data elsewhere first and verify the backup. [Hetzner installimage](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/)

```bash
lsblk -d -o NAME,PATH,SIZE,MODEL,SERIAL
if test -d /sys/firmware/efi; then
    printf 'Rescue booted in UEFI mode\n'
else
    printf 'Rescue booted in BIOS mode\n'
fi
installimage
```

### Install Linux and the gameserver pool

Choose a suitable Linux image such as Ubuntu 24.04 LTS. Check every `DRIVE` line in the editor. To mirror two entire drives, set `SWRAID 1` and `SWRAIDLEVEL 1`. installimage uses Linux software RAID and includes every selected `DRIVE` entry. For a single-drive installation, set `SWRAID 0` and leave only that drive selected. [Hetzner installimage and software RAID](https://docs.hetzner.com/robot/dedicated-server/operating-systems/installimage/)

Keep the image's generated `/boot` line and the swap line if needed. In UEFI mode, retain the generated EFI System Partition, typically `PART /boot/efi esp 256M`. Replace the existing lines for `/` and, if present, `/home` with this example. Adjust the 64 GB operating system partition to suit your node. The line using `all` consumes the remaining space and belongs last. [Hetzner UEFI](https://docs.hetzner.com/robot/dedicated-server/operating-systems/uefi/) · [installimage partition rules](https://github.com/hetzneronline/installimage/blob/65350f663b6007c6a872afc1d6a2e788bd0b97a7/functions.sh#L435)

```text
PART / ext4 64G
PART /srv/easywi/instances btrfs all
```

Review the final drive and partition list, save the configuration and then confirm the installation. After it succeeds, boot into the installed Linux system. With software RAID, Btrfs runs on the logical md device. Its members and status appear in `/proc/mdstat`. A native Btrfs array across individual drives requires separate configuration because installimage does not offer that layout. [Btrfs support in installimage](https://github.com/hetzneronline/installimage/blob/65350f663b6007c6a872afc1d6a2e788bd0b97a7/functions.sh#L435)

```bash
findmnt --mountpoint /srv/easywi/instances -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h -- /srv/easywi/instances
cat /proc/mdstat
```

For the new pool, `findmnt` should report the exact mount point and the `btrfs` filesystem. Resolve a missing mount or degraded RAID before provisioning the agent at this path.

## Hetzner Cloud with a separate gameserver Volume

Create the Cloud Server with a standard Linux image and your SSH key. Then create and attach an empty **Volume** in the Hetzner Console. Choose **Manually**. Automatic setup offers ext4 and XFS. For Btrfs, format and mount the device inside the guest. A Volume can be attached to one Cloud Server at a time. [Create a Hetzner Cloud Volume](https://docs.hetzner.com/cloud/volumes/getting-started/creating-a-volume/) · [Cloud Volume FAQ](https://docs.hetzner.com/cloud/volumes/faq/)

On Ubuntu or Debian, install `btrfs-progs` and verify the Volume as an administrator. Copy the actual stable device path from **Show configuration** for your Volume. The example uses `/dev/disk/by-id/scsi-0HC_Volume_YOUR_ID` as a placeholder. Match the resolved device against the Volume ID and capacity shown in the Console. [Hetzner guide to mounting a Volume](https://community.hetzner.com/tutorials/howto-linux-mount)

```bash
sudo apt update
sudo apt install btrfs-progs

DATA_DEV=/dev/disk/by-id/scsi-0HC_Volume_YOUR_ID
readlink -f "$DATA_DEV"
lsblk -o NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
sudo wipefs --no-act "$DATA_DEV"
```

Proceed with formatting after confirming that the selected Volume is correctly identified, empty and unmounted. Any existing signature, partition or mount point requires further investigation. `mkfs.btrfs` creates a new filesystem on the specified device.

```bash
sudo mkfs.btrfs -L easywi-games "$DATA_DEV"
sudo install -d -m 0755 /srv/easywi/instances
sudo blkid -s UUID -o value "$DATA_DEV"
```

Add exactly one entry for this mount point to `/etc/fstab`. Use the UUID returned by `blkid`.

```fstab
UUID=<BTRFS-UUID> /srv/easywi/instances btrfs defaults 0 0
```

```bash
sudo findmnt --verify --verbose
sudo mount /srv/easywi/instances
findmnt --mountpoint /srv/easywi/instances -o TARGET,SOURCE,FSTYPE,OPTIONS
df -h -- /srv/easywi/instances
```

Hetzner Cloud Backups and Snapshots exclude attached Volumes. Back up the games, worlds and configuration on the Volume separately. For custom system-disk partitioning, use an ISO that matches the server architecture. For maintenance, the Hetzner Console provides a separate Cloud Rescue System. [Cloud Backups and Snapshots](https://docs.hetzner.com/cloud/servers/backups-snapshots/overview/) · [Cloud FAQ on custom ISOs](https://docs.hetzner.com/cloud/servers/faq/#how-can-i-get-a-custom-iso) · [Cloud Rescue System](https://docs.hetzner.com/cloud/servers/getting-started/rescue-system/)

## Set up Easy-Wi on the new mount

1. Install the agent and register the node in the panel. Then add `/srv/easywi/instances` to the node's permitted installation directories in both the panel and the agent configuration. Configure `RequiresMountsFor=/srv/easywi/instances` on the agent service and verify it together with the `fstab` entry after reboot. [Easy-Wi installation](Installation.en.md) · [Register and check the pool](Shared-Storage.en.md#register-and-check-the-pool)
2. Open **Admin → Webinterface settings → Gameserver → Check Btrfs and reflinks**. Select the new node and the exact pool path. Confirm that reflinks and the atomic directory exchange pass. You can then install a supported template with Shared Storage. [Set up Shared Storage](Shared-Storage.en.md)
3. Use the retrofit guide for an active node with game data, including its backup and migration steps. [Retrofit an existing node](Shared-Storage-Nachruesten.en.md)
