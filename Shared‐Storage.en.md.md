# Shared Storage for gameservers

Shared Storage keeps one verified build per node, installation pool and game version under `.easywi-game-builds`. Each instance has a complete file tree with its own names and permissions. Reflinks share unchanged blocks with the depot. Changes to save games, settings, plug-ins and logs take up private space.

- [Add Shared Storage to an existing node](Shared‐Storage‐Nachruesten.en.md)
- [Set up a new Hetzner server for Shared Storage](Shared‐Storage‐Hetzner.en.md)
- [Deutsche Fassung](Shared-Storage.md)

## Requirements

| Requirement | What to check |
| --- | --- |
| Current panel and Linux agent | The node is online and has the **Game** role under **Agents → node → Manage roles**. Use a supported x86-64 node for native game profiles. Downloads require outbound access from the node to Steam or the applicable publisher source. |
| Suitable storage pool | Use Btrfs or XFS with `reflink=1`. The chosen path must support reflinks and atomic directory exchanges. |
| A single mount | `.easywi-game-builds` and the instance directory belong on the same mount. This also applies to bind mounts and separately mounted subdirectories on the same disk. |
| Protected pool path | The agent service has write access. In a standard installation, `root` owns the pool and other users have no write access. The `easywi-depot-cache` account can traverse its parent directories. Gameservers run in their own account directories. |
| Compatible stock template | The stock install template and node must advertise the same supported profile. Public Steam installs use anonymous SteamCMD login. Certain profiles, such as DayZ and Arma 3, require a publisher build registered on the node. |
| Enough free space | Allow room for at least one complete build, new builds in preparation and each instance’s private files. Updates can temporarily keep several builds and staging files on disk. |

For **new** Shared installs, the verified, unpacked base files must exceed **5 GB**, or 5,000,000,000 bytes. Save games, mods and the booked storage allowance are separate from that calculation.

- Eligible profiles include CS2, CS:GO Legacy, Garry’s Mod, Team Fortress 2, Left 4 Dead, Left 4 Dead 2, Rust, Project Zomboid, ARK: Survival Evolved, 7 Days to Die, Squad, Enshrouded, DayZ and Arma 3. The panel checks the precise profile and target node.
- Games at or below 5 GB, such as Counter-Strike: Source, Valheim, Palworld and Conan Exiles Enhanced for Linux, use separate installations for new orders. Minecraft uses a separate installation. New Hytale and Windrose instances also use separate installations while their applicable base size is unverified.
- Existing Shared instances can continue to start, update and reinstall with their current profile.

Enshrouded uses the Windows depot on Linux and requires Wine, Xvfb and xauth. For DayZ and Arma 3, use an authorised Steam account to download the official Linux server files. Register a clean copy of those files and the matching Steam app manifest in the target pool. Use the build ID from the app manifest. Keep private server files and Steam credentials in separate locations. Replace `STEAM_BUILD_ID` in this example with the build ID.

```bash
sudo easywi-agent game-depot register --game dayz --build-id STEAM_BUILD_ID \
  --pool /srv/easywi/instances --source /srv/operator/dayz-release
```

For Arma 3, use `--game arma3` and its own source directory. Wait for the next agent heartbeat after registering a build.

## Choose an installation mode

| Mode | Behaviour |
| --- | --- |
| **Shared Storage** | The compatible template uses reflinks. A failed check stops the installation and reports the cause. |
| **Automatic** | Eligible templates can use the depot cache. Depending on the path, the agent can reflink, copy or run a regular installation. Small or unverified templates use separate installations. |
| **Separate full installation** | The instance receives its own installation. |

For a manual installation, open **Game Servers → New Server**. Select the node, template and **Instance base directory**. Select **Use shared storage** when the chosen path and template offer it.

For customer orders, open **Shop → Products & Plans → Gameserver → Provisioning**. Select the **Target agent**, an optional **Installation base directory** and the **Installation mode**. For a product with a game picker, every enabled template must support Shared Storage on the chosen pool.

## Register and check the pool

This example uses `/srv/easywi/instances`. The agent falls back to `/home` when no instance base directory is configured. An installer may already have set a different path.

1. Mount the filesystem at its final path. Check which mount and filesystem the path actually uses.

   ```bash
   POOL=/srv/easywi/instances
   findmnt --target "$POOL" --output TARGET,SOURCE,FSTYPE,OPTIONS
   df -h "$POOL"
   ```

2. Under **Agents → node → Agent (TS/Sinusbot) → Instance base directories**, add the absolute path on its own line.
3. Add the path to `file_base_dirs` in the agent configuration. The default file is `/etc/easywi/agent.conf`. Retain existing paths in the comma-separated list. To also change the agent’s default, set `EASYWI_INSTANCE_BASE_DIR` in a systemd drop-in.

   ```ini
   file_base_dirs=/home,/var/www,/srv/easywi/instances
   ```

4. Restart the agent after changing its configuration. Wait for a fresh heartbeat in the panel.

   ```bash
   sudo systemctl restart easywi-agent.service
   ```

5. In **Admin → Webinterface settings → Gameserver → Check Btrfs and reflinks**, select the **Node and installation path** and run the storage check. Both **Reflink copy** and **Atomic directory exchange** must succeed. The agent should also confirm depot account access. The node display lists the directories where the reflink test passed.

The check uses small temporary files. A path on the root filesystem can show `/` as its mount point. A separate Btrfs mount on the node applies to instances whose pool actually uses that mount.

## Verify a test instance and its disk usage

1. Create a test instance for an eligible game such as 7 Days to Die and explicitly select **Shared Storage**. After its first start, check the ports, live console and a test save.
2. Open **Admin → Jobs → Install gameserver → Output**. `game_depot_mode=reflink` confirms a reflink. In **Automatic** mode, `game_depot_mode=copy` can appear. `game_depot_reused=true` means a matching build was already in the depot.
3. You can compare free space before and after a second instance on the same build and pool. On Btrfs, the command below shows **Exclusive** usage per instance. Replace the example with the actual instance path.

   ```bash
   INSTANCE=/srv/easywi/instances/gs123
   sudo btrfs filesystem du -s "$INSTANCE"
   df -h "$INSTANCE"
   ```

A reading such as 17 GB per instance from `du -sh` can count the same reflinked blocks for each instance. `df` reports use of the whole filesystem. On Btrfs and XFS, the current panel shows exclusive file extents for a reflink instance after a successful disk scan. The booked allowance is shown separately. Enforcement uses the full visible file size.

## Updates and operation

- Set the daily check time in UTC and the update policy under **Admin → Webinterface settings → Gameserver**. By default, the next eligible restart in the panel applies the prepared build. Some games require a clean save and shutdown first.
- Keep backups of worlds, settings and private files outside the pool. The shared build is the installation base and does not replace a backup.
- A new default path on the node or a changed product mode applies to future installations. For an existing separate install, follow [Add Shared Storage and restore the game data](Shared-Storage-Nachruesten.en.md).

## When Shared Storage is unavailable

| Symptom | What to check |
| --- | --- |
| The path is missing from the panel | Check both path settings, the agent service and its last heartbeat. Run the storage check on the final mount. |
| The path uses ext4 or the check fails | Inspect the mount with `findmnt`. Use a separate reflink pool or see [how to retrofit a data volume](Shared-Storage-Nachruesten.en.md). |
| The storage check passes but Shared is missing from the template | Check game size, the stock template, the required profile and any publisher build registration. Shared plans follow the managed build and exclude new Steam version locks. |
| The installation reports separate mounts | Check `findmnt --target` at both the pool and actual instance path. Keep the instance and depot on the same mount. |
| Output is missing from the live console after startup | Update the panel and agent and restart the instance from the panel. The Linux stock 7 Days to Die launcher then sends output to the live console and to `output_log__*.txt`. |
