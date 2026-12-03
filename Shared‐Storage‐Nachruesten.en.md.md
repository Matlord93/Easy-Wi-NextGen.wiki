# Add Shared Storage to an existing Linux node

A separate empty Btrfs data volume is the simplest way to add Shared Storage to a running node. New shared gameservers can use that volume while existing instances continue to use their current storage. Schedule a separate maintenance window when moving an existing instance. [Requirements and supported games](Shared-Storage.en.md) · [Deutsch](Shared‐Storage‐Nachruesten.md)

## 1. Identify the current storage and target device

Check the current installation path in the panel and on the node. Before making changes, take a verified external backup of game saves, configuration, agent configuration and `/etc/fstab`. Test restoration at a separate location.

```bash
OLD_POOL=/srv/easywi/instances
findmnt --target "$OLD_POOL" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
lsblk --output NAME,PATH,TYPE,PKNAME,SIZE,FSTYPE,UUID,MOUNTPOINTS,MODEL,SERIAL
```

- For Linux software RAID, use `cat /proc/mdstat` and `mdadm --detail /dev/mdX` to identify the array. For LVM and LUKS, use `lsblk -s` to trace the device stack and select the intended logical volume or unlocked mapping. Work on the device intended to hold the filesystem. Individual RAID members remain part of the array.
- A hardware RAID controller may expose only a logical disk to Linux. Match its model, size and identifiers with the controller management interface or your provider. In a KVM guest, match the virtual disk in the provider control panel. Physical disk mappings are visible at the hypervisor.
- If the gameserver files share the operating system root filesystem, use a separate new data volume. If you already have an eligible Btrfs or Reflink-enabled XFS pool, go to step 3. [Device identification and rescue mode](../docs/operations/gameserver-storage-rescue.md)

## 2. Mount an empty Btrfs data volume

Run the commands as an administrator and adjust the example paths. `mkfs.btrfs` overwrites the filesystem on the selected device. Verify its identifier and size to confirm that it is the intended empty, unmounted data volume. If `lsblk`, `findmnt` or `wipefs` reveals production data, a mount or unexpected signatures, resolve the device selection before formatting.

```bash
DATA_DEV=/dev/disk/by-id/YOUR-DATA-VOLUME-part1
POOL=/srv/easywi/games-shared

readlink -f "$DATA_DEV"
lsblk --output NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
findmnt --source "$(readlink -f "$DATA_DEV")"
wipefs --no-act "$DATA_DEV"
```

Choose an unused, empty directory for the new pool. The example uses `/srv/easywi/games-shared` so the existing `/srv/easywi/instances` path remains available. After confirming the device, create Btrfs and look up its UUID.

```bash
mkfs.btrfs -L easywi-games "$DATA_DEV"
install -d -m 0755 -- "$POOL"
blkid "$DATA_DEV"
```

Back up the current `fstab` and add a single entry for the new mount. Replace the placeholder with the actual filesystem UUID and adjust the path as needed.

```fstab
UUID=<BTRFS-UUID> /srv/easywi/games-shared btrfs defaults 0 0
```

```bash
findmnt --verify --verbose &&
    mount "$POOL" &&
    findmnt --mountpoint "$POOL" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
```

For a new empty XFS volume, you can use `mkfs.xfs -m reflink=1` with filesystem type `xfs` in `fstab`. To inspect an existing XFS volume, use `xfs_info "$(findmnt -n -o TARGET --target "$POOL")"` and check for `reflink=1`. Plan a new data volume if the existing XFS filesystem lacks that feature. [Creating an XFS filesystem](https://man7.org/linux/man-pages/man8/mkfs.xfs.8.html)

## 3. Register and test the pool

1. Add the absolute, existing mountpoint in **Agents → Node → Agent (TS/Sinusbot) → Instance base directories** and in the comma-separated `file_base_dirs` list in the agent configuration, usually `/etc/easywi/agent.conf`. Keep the entries already in effect. If the list is unset, retain the previous `file_base_dir` or the defaults `/home,/var/www` if that setting is also unset. `EASYWI_INSTANCE_BASE_DIR` sets the agent's default and can retain its current value when you add a pool.
2. Verify that the agent owns the pool, that other users and groups lack write access, and that the depot account `easywi-depot-cache` has traversal access. For the standard root-run agent, a root-owned pool with mode `0755` is suitable if its parent directories are also protected and traversable.
3. Ensure the mount is available before use. You can set `RequiresMountsFor=/srv/easywi/games-shared` under `[Unit]` in a systemd drop-in for the agent service. This makes the agent wait for the mount and applies to the whole service. After editing the unit, use `systemctl daemon-reload`. Apply the new agent configuration with `systemctl restart easywi-agent.service`.
4. Wait for a current heartbeat, then run **Admin → Webinterface settings → Gameserver → Check Btrfs and reflinks** for the exact pool. Reflinks, atomic directory exchange and depot account access must pass. The node should then report the pool as eligible. [Storage checks and failure modes](../docs/operations/gameserver-storage-rescue.md)
5. Create a test instance of a supported stock template on that pool and select **Shared Storage**. Test installation, startup, joining the game, saving and restart. Register and test a nested mount as a separate pool. The depot and its instance must use the same mount. For mismatches, compare the **mount ID** of both existing paths using `findmnt --target PATH --output ID,TARGET,SOURCE,FSTYPE` in the same shell. A bind mount of the same device still introduces a mount boundary. [Shared Storage operations](Shared-Storage.en.md)

## 4. Move an existing standalone installation

The panel sets the storage mode when the instance is created or ordered. The supported move from a standalone installation to Reflink uses a **new Shared instance**. The agent advertises eligible pools for future installs in its heartbeat. Moving an existing installation onto Btrfs preserves its current storage mode.

1. Provision the target instance with the same game and a compatible version. Check which installation variant, mods and game version the source data requires. Confirm the rental contract assignment before cutover and use the target instance's reserved ports.
2. Save the original world, stop both instances cleanly and wait for any active backup or update jobs. Schedule the transfer outside automatic restarts and export the instance data. The panel's **Restore** button is tied to the original instance and game template. To transfer data, export saves, private configuration, permission lists and required mods. Import them using the game's own procedure or through SFTP as the target instance's account.
3. Transfer the private data selectively. Use the new startup files, reserved ports and paths for the target instance. Review the old configuration against the target game version and copy only the relevant settings. The target agent manages the depot files, installation receipts and `.easywi-game-builds`.
4. Verify the world, ownership, authentication and game connection. Update DNS and customer connection details if the endpoint changes. To roll back, first save changes made on the new instance, stop it and switch back to the retained original server. Keep the original instance stopped once customers are playing on the new one and retain it until acceptance.
5. For a disk replacement that keeps the same mount path, you can copy a pool of standalone installations during a maintenance window. To move existing managed **Shared instances** to a different filesystem, provision new instances and transfer the exported private data. Installation receipts validate device and inode identity and belong to the original installation. [Copy and rollback procedure](../docs/operations/gameserver-storage-rescue.md)

## Convert a separate ext4 data volume offline

This procedure replaces step 2 for an existing **separate ext4 data volume**. Choose between the additional empty pool and the offline conversion before proceeding. If the gameserver files share the root filesystem, use the additional pool. Conversion requires a verified external backup, sufficient free space, `e2fsprogs` and a version of `btrfs-progs` that supports the existing ext4 features.

Boot the node into rescue mode and identify the data volume again by its recorded UUID and size. For RAID, LVM or LUKS, use the device containing the ext4 filesystem. Verify that it is fully unmounted. Adjust the example path.

```bash
DATA_DEV=/dev/disk/by-id/YOUR-EXT4-DATA-VOLUME-part1
lsblk --output NAME,PATH,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS "$DATA_DEV"
findmnt --source "$(readlink -f "$DATA_DEV")"
```

Check ext4 and resolve any filesystem errors. The converter starts only after the check completes cleanly. If the converter reports unsupported features or insufficient space, migrate using the additional pool.

```bash
e2fsck -f "$DATA_DEV" &&
    btrfs-convert "$DATA_DEV" &&
    blkid "$DATA_DEV"
```

Inspect the new filesystem read-only first and verify that the game saves and configuration are present.

```bash
CHECK_MOUNT=/mnt/easywi-conversion-check
install -d -m 0755 -- "$CHECK_MOUNT" &&
    mount -t btrfs -o ro,nologreplay "$DATA_DEV" "$CHECK_MOUNT" &&
    findmnt --mountpoint "$CHECK_MOUNT" --output ID,TARGET,SOURCE,FSTYPE,OPTIONS
```

After inspection, remove the test mount with `umount "$CHECK_MOUNT"`. Update the **installed system's** `fstab` with the new UUID and type `btrfs`. After a normal boot, verify the live mount and repeat step 3 for the existing pool path.

### Roll back to ext4

Keep the `ext2_saved` subvolume and avoid balance and defragmentation during the rollback period. Save data written since conversion to external storage. Boot into rescue mode again, set `DATA_DEV` to the verified data volume again and use `lsblk` and `findmnt` to confirm that it is unmounted.

```bash
btrfs-convert -r "$DATA_DEV" &&
    e2fsck -f "$DATA_DEV" &&
    blkid "$DATA_DEV"
```

Rollback restores the ext4 contents from the time of conversion. If `e2fsck` made corrections, repeat the check until it completes cleanly. Restore the original mount entry in the installed system's `fstab` and verify the mount after normal boot. [Rescue procedure](../docs/operations/gameserver-storage-rescue.md#bestehendes-ext4-datenvolume-im-rescue-modus-konvertieren) · [Btrfs conversion and rollback](https://btrfs.readthedocs.io/en/latest/btrfs-convert.html)
