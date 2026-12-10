# Stage 4: Storage Identity and Persistent Mounts

**Goal:** Identify additional storage, mount it reliably, and give authorized users appropriate access.

**Prerequisite:** Complete [Stage 3: Network Identity and Secure Remote Administration](02-network-identity-remote-access.md). This guide uses Ubuntu Server 24.04 LTS and a local ext4 data drive.

> **Safety rule:** Partitioning and formatting can destroy data. Identify the exact device and verify independent backups before making changes. Never run destructive commands against an unidentified drive.

If you are using only your Ubuntu system drive, you can skip the additional-drive preparation and mounting procedures. Learn the permission and health checks using a dedicated directory on your existing filesystem instead. Network shares, RAID, LVM and storage pools require separate procedures.

## 1. Understand Linux storage

Linux uses a single directory tree rather than Windows-style drive letters. Mounting a filesystem makes its contents accessible at a directory called a mount point.

| Term | Meaning |
| --- | --- |
| Disk | Physical or virtual storage device |
| Partition | Defined region of a disk |
| Filesystem | Structure used to organize files and directories |
| Mount point | Directory through which a filesystem is accessed |
| UUID | Identifier associated with a filesystem |

For example, a media drive mounted at `/mnt/media` can hold files under `/mnt/media/library`. Creating the directory alone does not connect the drive.

## 2. Identify your storage devices

Run these read-only checks:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,SERIAL,UUID,MOUNTPOINTS
findmnt /
```

Example inventory (simplified):

```text
NAME         SIZE TYPE FSTYPE MOUNTPOINTS
sdb          3.6T disk
└─sdb1       3.6T part ext4
nvme0n1    931.5G disk
├─nvme0n1p1    1G part vfat   /boot/efi
└─nvme0n1p2 930G part ext4   /
```

In this example, the NVMe disk contains Ubuntu and the additional disk has an existing ext4 partition. Your device names will differ.

Check the model, serial number where available, capacity, partitions and mount points together. Device names such as `/dev/sdb` can change between boots. Trace the root filesystem back to its underlying disk; if it uses a storage layout you do not understand, stop before making changes.

To inspect recognized filesystem signatures:

```bash
lsblk -f
sudo blkid
```

An empty filesystem field does not prove that a disk is empty. It may contain encryption, damaged metadata or an unfamiliar storage structure.

## 3. Choose a filesystem and prepare the drive

| Filesystem | Typical use |
| --- | --- |
| ext4 | General-purpose Linux storage; our recommended baseline |
| NTFS | Windows storage; Linux permissions differ |
| exFAT | Portable cross-platform storage without native Unix ownership |
| XFS | Linux storage and larger workloads |
| Btrfs / ZFS | Advanced storage features, including snapshots |

Ext4 is widely supported and uses journaling to help maintain filesystem consistency after interruptions. Journaling and snapshots do not replace independent backups.

**Choose your path:**

- Existing suitable ext4 filesystem: preserve it and skip to Section 4.
- Confirmed empty, expendable disk: follow the preparation steps below.
- Unknown contents, important data, hardware errors or unfamiliar storage layout: stop and investigate.

### Prepare an expendable disk only

> **Destructive operations:** The following procedure replaces the partition table and creates a filesystem. Use an empty spare disk or disposable virtual disk for practice. Confirm that the target is not the OS disk and has no mounted partitions, active swap or active storage-pool membership. If unsure, stop.

Check that `parted` is available:

```bash
parted --version
```

If needed, install it with `sudo apt update` followed by `sudo apt install parted`.

Replace `/dev/sdX` with the verified **whole disk**, not a partition. NVMe disks use different names.

```bash
sudo parted /dev/sdX
```

At the `(parted)` prompt, enter `print` and review the selected disk and existing partition table. If anything is unexpected, enter `quit` without making changes.

Only after confirming the entire disk may be erased, enter these commands individually at the `(parted)` prompt:

```text
mklabel gpt
mkpart primary ext4 1MiB 100%
print
quit
```

`mklabel gpt` replaces the partition table. `mkpart` creates a partition but does not format it. GPT supports large disks, and the 1 MiB starting offset provides conventional alignment.

**Parted applies changes immediately.** Quitting does not undo changes already made.

Back in the normal shell, inspect the new partition:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MODEL,SERIAL,MOUNTPOINTS
```

Confirm that the new partition belongs to the intended disk and is not mounted. Replace `/dev/sdX1` below with that verified partition (for example, an NVMe partition may end in `p1`).

```bash
sudo mkfs.ext4 -L homelab-data /dev/sdX1
lsblk -f
```

**Expected:** The new partition shows `ext4`, the label `homelab-data`, and a filesystem UUID. Do not force formatting if the tool reports unexpected existing signatures.

## 4. Mount and verify storage

Create a mount point and inspect it:

```bash
sudo mkdir -p /mnt/media
sudo ls -la /mnt/media
findmnt --mountpoint /mnt/media
```

The directory should be empty apart from `.` and `..`, and `findmnt` should report no existing mount. Stop if files or another mount are present. Mounting over existing files temporarily hides them.

Use `lsblk -f` to identify the intended filesystem UUID. Verify it belongs to the correct partition and is not duplicated on another attached filesystem.

Replace `YOUR_FILESYSTEM_UUID` with the actual UUID:

```bash
sudo mount UUID=YOUR_FILESYSTEM_UUID /mnt/media
findmnt -o TARGET,SOURCE,FSTYPE,UUID,OPTIONS --mountpoint /mnt/media
df -h /mnt/media
ls -la /mnt/media
```

**Expected:** `/mnt/media` is an actual mount point, the UUID matches the intended ext4 filesystem, and the capacity is appropriate. A new ext4 filesystem commonly contains `lost+found`.

### Lessons from the homelab: The empty directory trap

In one deployment, an external media drive was unavailable after a restart, and Docker applications could not access their expected files. Filesystem investigation and mount verification were needed before service could be restored.

An unmounted `/mnt/media` may still exist as an ordinary directory on the OS drive. Applications can fail or accidentally fill the OS filesystem by writing there.

`findmnt --mountpoint /mnt/media` checks for an actual mount at that location. `findmnt --target /mnt/media` reports the filesystem containing the path, which may be the OS filesystem instead. Check the exact mount and its identity before starting dependent applications.

## 5. Configure persistent mounts

`/etc/fstab` describes filesystems and how they should be mounted. A UUID-based entry avoids relying on changing device names.

Inspect and back up the existing configuration:

```bash
cat /etc/fstab
sudo cp -a /etc/fstab "/etc/fstab.backup-$(date +%Y%m%d-%H%M%S)"
ls -l /etc/fstab*
```

Record the backup filename. Open the file:

```bash
sudo nano /etc/fstab
```

Add the following line, replacing the UUID with your verified value. Do not change existing system entries or create duplicate mount entries.

```text
UUID=YOUR_FILESYSTEM_UUID /mnt/media ext4 defaults 0 2
```

| Field | Purpose |
| --- | --- |
| UUID=... | Identifies the filesystem |
| /mnt/media | Mount location |
| ext4 | Filesystem type |
| defaults | Standard mount options |
| 0 | Disables the legacy dump backup flag |
| 2 | Filesystem check order after root |

Save with Ctrl + O, Enter, then Ctrl + X.

### Validate before rebooting

```bash
sudo findmnt --verify --verbose
sudo systemctl daemon-reload
```

Resolve errors before continuing. Stop dependent applications, ensure nobody is using the drive, and leave the mount directory before unmounting:

```bash
cd ~
sudo umount /mnt/media
```

If the target is busy or unmounting fails, stop and investigate; do not force it. After a successful unmount, test the fstab entry:

```bash
sudo mount /mnt/media
findmnt -o TARGET,SOURCE,FSTYPE,UUID --mountpoint /mnt/media
df -h /mnt/media
```

**Expected:** The intended filesystem mounts using only its configured path.

### Required versus optional storage

Our baseline uses `defaults` for required storage. A missing drive may delay boot or cause emergency mode. Optional storage may instead use `defaults,nofail` to allow startup to continue.

`nofail` does not ensure storage is ready before applications start. Neither mount policy replaces application-level dependency checks. We'll address service startup safeguards during Docker deployment.

### Test a controlled restart

With local console access available and no important operations running, restart using `sudo reboot`. After signing in, repeat the exact mount and capacity checks above. Confirm that existing files remain accessible.

If configuration validation fails, correct the entry or restore the recorded backup before restarting:

```bash
sudo cp -a /etc/fstab.backup-YYYYMMDD-HHMMSS /etc/fstab
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
```

Replace the backup filename with the actual one. Restoring fstab does not automatically change existing mounts. If a mistake already prevents startup, use local console or Ubuntu recovery access to restore the configuration.

## 6. Configure ownership and permissions

Linux associates files and directories with an owner and group. Permissions control what the owner, group and others can do.

```bash
id
ls -ld /mnt/media
```

`id` displays your UID, GID and group memberships. These identities will matter when containers need storage access.

| Permission | Value | File | Directory |
| --- | --- | --- | --- |
| Read (r) | 4 | Read contents | List entries |
| Write (w) | 2 | Modify contents | Modify entries with required traversal access |
| Execute (x) | 1 | Execute | Traverse and access known entries |

For example, `750` means owner `rwx`, group `r-x`, others `---`.

### Prepare a dedicated directory

Verify the intended mount again before creating directories. Use the following only for a **new** directory; if it already exists, inspect its ownership and purpose first.

```bash
findmnt --mountpoint /mnt/media
```

After confirming the correct filesystem, run from your regular administrator account:

```bash
sudo mkdir /mnt/media/library
```

If creation fails or the directory already exists, stop before changing ownership.

```bash
sudo chown "$(id -un):$(id -gn)" /mnt/media/library
chmod 750 /mnt/media/library
ls -ld /mnt/media/library
```

`chown` assigns ownership to your current user and primary group. `chmod` sets the permission mode. Expected: your account owns the directory and its basic permissions are `drwxr-x---`.

Test access without sudo:

```bash
mktemp /mnt/media/library/.homelab-write-test.XXXXXX
```

The command prints a unique test filename. Remove only that exact file using `rm -i` followed by its actual path.

This verifies your account can create and remove files, not that future containers can do so. Avoid blanket `chmod 777` or recursive ownership changes. Grant each application only the access it needs.

**Optional intermediate topics:** Shared groups, setgid, umask, ACLs and container UID/GID mapping will be covered when needed.

## 7. Check storage health and troubleshoot

Capacity and hardware health are different. A nearly empty drive can be failing, and a healthy full drive can interrupt services.

```bash
df -h
sudo journalctl -k -b -p warning --no-pager
```

After verifying the intended mount, inspect directory usage when needed:

```bash
sudo du -h --max-depth=1 /mnt/media
```

`df` reports filesystem usage; `du` estimates space occupied by files. Metadata, hardlinks and deleted files held open by processes can affect the comparison. Large scans may generate substantial disk activity.

### Optional hardware diagnostics

Install `smartmontools` with `sudo apt install smartmontools` if needed. Identify supported physical devices:

```bash
sudo smartctl --scan
```

After verifying the actual physical disk, replace the placeholder:

```bash
sudo smartctl -a /dev/sdX
```

Look for reported media errors, pending or uncorrectable sectors, and critical warnings. Attributes vary by device. USB enclosures may hide diagnostic information, and a passing SMART result does not guarantee a healthy drive.

| Symptom | Safe first check |
| --- | --- |
| Drive missing | `lsblk`, power, cable, kernel logs |
| Mount missing or wrong | `findmnt --mountpoint /mnt/media`, UUID and fstab |
| Permission denied | `id`, `ls -ld`, `namei -l /mnt/media/library` |
| Disk full | `df -h`, then targeted `du` checks |
| Read-only filesystem or I/O errors | Kernel logs, hardware condition and backup availability |
| Unmount reports busy | Stop dependent services and identify active users or processes |

**Do not blindly run filesystem repair.** If hardware failure is suspected, prioritize preserving important data and avoid unnecessary writes or intensive scans. Ext4 repair requires a separately verified procedure on an unmounted filesystem; never repair a mounted filesystem. Seek recovery assistance when irreplaceable data is at risk.

## 8. Backups and recovery

Keep independent copies of important files and configuration. A second folder on the same disk is not an independent backup. RAID, journaling and snapshots do not replace backups.

Record the storage layout, mount points, filesystem types and configuration backup location privately. Test that representative backup files can actually be restored to a separate location. A complete backup and recovery workflow will be covered in the operations stages.

## 9. Completion and handoff

**Knowledge check:** Your server reboots and `/mnt/media` exists. Does that prove the drive is mounted? No. Verify the exact mount and its UUID before using it.

- [ ] I identified the OS disk and intended data disk, if applicable.
- [ ] I preserved existing data and prepared only expendable storage.
- [ ] I verified the intended mount and filesystem identity.
- [ ] I backed up and validated fstab, if modified.
- [ ] I verified persistent storage after a controlled reboot.
- [ ] I tested appropriate directory access without sudo.
- [ ] I understand storage warning signs and have an independent backup plan.
- [ ] I recorded the storage layout and any unresolved issues privately.

Mark additional-drive checks not applicable if using only the OS disk. Resolve required storage failures before deploying dependent applications.

**Next:** Return to the [deployment roadmap](README.md) for Stage 5: Docker Engine and Compose.

---

### Maintainer validation status

**Documentation draft; runtime validation pending.** The procedures require an isolated rehearsal using expendable storage before being marked runtime-validated. The homelab incident illustrates an observed storage availability problem, not proof that these procedures have been tested end to end.

References: [Ubuntu Server documentation](https://documentation.ubuntu.com/server/) · [GNU Parted manual](https://www.gnu.org/software/parted/manual/parted.html) · [fstab(5)](https://man7.org/linux/man-pages/man5/fstab.5.html) · [findmnt(8)](https://man7.org/linux/man-pages/man8/findmnt.8.html) · [smartmontools](https://www.smartmontools.org/).
