# Lab 4 -- Partition, mirror, fail, recover

Pair: <Surname> / <Partner>  Driver first half: <Surname>
Machine: host laptop (HP OMEN 16), guests `osarch-ubuntu` (+3 virtual disks of 2 GiB: sdb, sdc, sdd) and `osarch-win11` (+1 disk of 2 GiB)
Date: 12.12.2026

## What I did

### Preparation: three extra disks for Ubuntu

VM powered off, snapshot first so the whole lab can be undone:

```powershell
VBoxManage snapshot osarch-ubuntu take before-lab4
VBoxManage storagectl osarch-ubuntu --name SATA --portcount 5
VBoxManage createmedium disk --filename D:\VMs\osarch-ubuntu\osarch-ubuntu-raid1.vdi --size 2048 --format VDI   # and raid2, raid3
VBoxManage storageattach osarch-ubuntu --storagectl SATA --port 2 --device 0 --type hdd --medium D:\VMs\osarch-ubuntu\osarch-ubuntu-raid1.vdi --nonrotational on   # ports 3, 4 the same
```

Inside the guest they appear as `sdb`, `sdc`, `sdd`, model `VBOX HARDDISK`
([lsblk-before.txt](evidence/lsblk-before.txt)). `mdadm` is already part of Ubuntu
Server 24.04, nothing to install.

### Linux: RAID 1 from two disks ([array-create.txt](evidence/array-create.txt))

```bash
for d in sdb sdc; do sudo parted -s /dev/$d mklabel gpt mkpart raid 1MiB 100% set 1 raid on; done
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 --run /dev/sdb1 /dev/sdc1
cat /proc/mdstat                          # resync = 9.6% ... at ~200 MB/s
sudo mdadm --wait /dev/md0                # until [UU]
sudo mkfs.ext4 -q -L mirror /dev/md0
sudo mkdir -p /mnt/mirror && sudo mount /dev/md0 /mnt/mirror
sudo mdadm --detail /dev/md0              # STATE 1 -> array-healthy.txt
```

A recognisable file, a 200 MiB random file, and their checksums
([checksum-before.txt](evidence/checksum-before.txt)):

```bash
echo "OSArch lab 4 -- $(date -Is)" | sudo tee /mnt/mirror/proof.txt
sudo dd if=/dev/urandom of=/mnt/mirror/blob.bin bs=1M count=200 status=none && sync
sha256sum /mnt/mirror/proof.txt /mnt/mirror/blob.bin
```

### Fail one half ([array-degraded.txt](evidence/array-degraded.txt), [checksum-after-failure.txt](evidence/checksum-after-failure.txt))

```bash
sudo mdadm /dev/md0 --fail /dev/sdc1      # kernel: "Disk failure on sdc1, disabling device. Operation continuing on 1 devices."
sudo mdadm /dev/md0 --remove /dev/sdc1
sudo mdadm --detail /dev/md0              # STATE 2: State : clean, degraded  /proc/mdstat [2/1] [U_]
sync; echo 3 | sudo tee /proc/sys/vm/drop_caches   # drop the page cache so the read really hits the remaining disk
sha256sum /mnt/mirror/proof.txt /mnt/mirror/blob.bin
```

Both checksums identical to the ones taken before the failure.

### Rebuild with the third disk ([array-rebuilt.txt](evidence/array-rebuilt.txt))

```bash
sudo parted -s /dev/sdd mklabel gpt mkpart raid 1MiB 100% set 1 raid on
sudo mdadm /dev/md0 --add /dev/sdd1
cat /proc/mdstat                          # sampled every 2 s: recovery 0% -> 19% -> 38% -> 57% -> 76% -> 95%
sudo mdadm --wait /dev/md0
sudo mdadm --detail /dev/md0              # STATE 3: State : clean, sdb1 + sdd1 active sync, [UU]
```

The 2 GiB rebuild took about 10 s (`md: recovery of RAID array md0` at 99.8 s,
`recovery done` at 110.2 s in `dmesg`). Checksums after the rebuild: unchanged.

### Make the array survive a reboot ([array-after-reboot.txt](evidence/array-after-reboot.txt))

```bash
echo 'ARRAY /dev/md0 metadata=1.2 UUID=7c29acd3:d172f62c:31dca0fb:f59862b3' | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u
echo "UUID=$(sudo blkid -s UUID -o value /dev/md0) /mnt/mirror ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab
sudo systemctl reboot                     # after boot: md0 [UU], mounted on /mnt/mirror, checksums unchanged
```

`nofail` so that a missing array does not stop the server from booting.

### Windows: partition, format, letter ([windows-disk.txt](evidence/windows-disk.txt))

A new 2 GiB disk, attached with the VM powered off (the running VM refused it, see
"What did not work"):

```powershell
VBoxManage createmedium disk --filename D:\VMs\osarch-win11\osarch-win11-data.vdi --size 2048 --format VDI
VBoxManage storagectl osarch-win11 --name SATA --portcount 3
VBoxManage storageattach osarch-win11 --storagectl SATA --port 2 --device 0 --type hdd --medium D:\VMs\osarch-win11\osarch-win11-data.vdi --nonrotational on
```

In the guest, elevated PowerShell:

```powershell
Get-Disk                                   # Disk 1: VBOX HARDDISK, RAW, 2 GiB
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E | Format-Volume -FileSystem NTFS -NewFileSystemLabel Data
Get-Disk -Number 1                         # PartitionStyle : GPT
Get-Partition -DiskNumber 1                # 1: Reserved 16 MiB (MSR), 2: E: Basic 2032 MiB
Set-Content E:\proof.txt "OSArch lab 4 on E:"; Get-Volume -DriveLetter E    # Data, NTFS, Healthy
```

GPT put a 16 MiB **Microsoft Reserved Partition** in front of the data partition on
its own (GPT type `e3c9e316-...`); the data partition has the "basic data" type
`ebd0a0a2-...`. On MBR there would be no MSR. Disk Management shows the same
([windows-disk-management.png](evidence/windows-disk-management.png)): Disk 1,
1.98 GB, "Data (E:) NTFS, Healthy (Basic Data Partition)". It also shows that C:
is **BitLocker Encrypted**: Windows 11 turned on device encryption by itself
during setup.

MBR or GPT: **GPT** -- the guest boots UEFI (Windows 11 requires it), GPT has no
2 TiB limit, allows 128 partitions and keeps a backup copy of the partition table
at the end of the disk. MBR only makes sense for legacy BIOS boot.

## Result

Layout before (from `lsblk-before.txt`) and after the rebuild (from `array-rebuilt.txt`):

```
before                               after
sda   25G disk  (system, LVM)        sda   25G disk  (system, LVM)
sdb    2G disk                       sdb    2G  └─sdb1 └─md0 raid1 /mnt/mirror
sdc    2G disk                       sdc    2G  └─sdc1          (failed, removed)
sdd    2G disk                       sdd    2G  └─sdd1 └─md0 raid1 /mnt/mirror
```

| Moment | `/proc/mdstat` | `mdadm --detail` State | Members | sha256 of proof.txt / blob.bin |
|---|---|---|---|---|
| 1. healthy | `[2/2] [UU]` | clean | sdb1, sdc1 | `fa5d28c3…` / `b6d5ea6c…` |
| 2. one disk failed | `[2/1] [U_]` | clean, degraded | sdb1 | `fa5d28c3…` / `b6d5ea6c…` -- match |
| 3. rebuilt | `[2/2] [UU]` | clean | sdb1, sdd1 | `fa5d28c3…` / `b6d5ea6c…` -- match |
| after reboot | `[2/2] [UU]` | md0, mounted | sdb1, sdd1 | match |

**The colleague deleted the wrong file from the mirror an hour ago. Does RAID 1 help?**
No. RAID 1 writes every change to both disks at once, so the deletion reached the
second disk in the same instant, and there is no older copy to go back to. RAID
protects against a disk *failing*, not against a person or a program *changing*
data. For that you need a backup or a snapshot taken before the mistake.

I tested it ([deleted-file-test.txt](evidence/deleted-file-test.txt)): deleted
`proof.txt`, failed the disk the deletion was made on, and read the array from
the other disk only. `No such file or directory`. Only a separate copy brought it
back.

## What did not work the first time

**`sudo` lost its password halfway through.** Every command ran over a fresh
non-interactive SSH session. The first try authenticated once with `sudo -v`, and
`parted` ran, but the next `sudo mdadm --create` stopped with `a terminal is
required to read the password`, and every following step failed because `/dev/md0`
did not exist. sudo's cached credentials are tied to the terminal or parent process,
which differ in every session. The fix was an askpass helper (`sudo -A`) created
for each command. It first lived in `/dev/shm` across sessions, but that also
vanished (`unable to run /dev/shm/.ap`), because systemd-logind empties a user's
`/dev/shm` when the last session ends (`RemoveIPC=yes`). The final version
creates the helper inside the same command and deletes it right after. The partial
failed run was overwritten; `lsblk-before.txt` was taken before any change.

**After a reboot the array came back as `md127`, not mounted.** Nothing in
`/etc/mdadm/mdadm.conf` described the array (only `HOMEHOST` and `MAILADDR`). At
boot the initramfs assembled it from the superblocks alone, with a fallback name:
`/dev/md127`, plus the link `/dev/md/osarch-ubuntu:0`. With no `fstab` entry,
`/mnt/mirror` stayed empty. Fixed with an `ARRAY /dev/md0 ...` line, `update-initramfs -u`
(the initramfs carries its own copy of `mdadm.conf`), and an `fstab` entry by filesystem
UUID. The second reboot came up as `md0`, mounted, checksums unchanged.

**The first "reboot" did not reboot.** I sent `sudo systemctl reboot` with its
output thrown away (`2>/dev/null`), and the "after reboot" check showed `md0` still
mounted. `uptime` showed the boot time had not changed: the reboot had silently
failed, most likely for the same sudo reason as above (the error went to
`/dev/null`; the same command with its output visible worked). Lesson: check `uptime -s` before trusting
an "after reboot" result.

**The Windows disk could not be attached to the running VM.**
`VBoxManage storageattach ... --hotpluggable on` gave `The device slot 0 on port 1
of controller 'SATA' does not support hot-plugging`. A port must be marked
hot-pluggable while the VM is off, and the controller had only two ports, both in
use (system disk and the install ISO). So the VM had to be shut down. The ACPI
power button was ignored again, and `Stop-Computer -Force` led to "Updates are
underway. Please keep your computer on." for about 7 minutes. I waited for it and
did not cut the power, because a hard power-off during an update can leave Windows
unbootable. After that, I added a third port and attached the disk there.

**`Initialize-Disk -PassThru` printed `RAW`.** That looked like the initialisation
had failed. It had not: `-PassThru` returns the disk object as it was read
*before* the change. The next `Get-Disk -Number 1` showed `PartitionStyle : GPT`.
Lesson: confirm a change with a fresh query, not with the object the command
hands back.

## Evidence

- [x] [evidence/lsblk-before.txt](evidence/lsblk-before.txt) -- disks before anything: sdb, sdc, sdd empty, no arrays
- [x] [evidence/array-create.txt](evidence/array-create.txt) -- partitioning, `mdadm --create`, resync in progress, mkfs and mount
- [x] [evidence/array-healthy.txt](evidence/array-healthy.txt) -- STATE 1, taken right after creation: clean, [UU]
- [x] [evidence/checksum-before.txt](evidence/checksum-before.txt) -- test files and sha256 before the failure
- [x] [evidence/array-degraded.txt](evidence/array-degraded.txt) -- STATE 2, taken at the failure: [U_], clean, degraded, kernel message
- [x] [evidence/checksum-after-failure.txt](evidence/checksum-after-failure.txt) -- sha256 read from one disk with cache dropped, compared: match
- [x] [evidence/array-rebuilt.txt](evidence/array-rebuilt.txt) -- STATE 3: recovery progress every 2 s, clean, [UU], checksums, lsblk after
- [x] [evidence/array-after-reboot.txt](evidence/array-after-reboot.txt) -- md127 after the first reboot, the fix, md0 after the second
- [x] [evidence/deleted-file-test.txt](evidence/deleted-file-test.txt) -- RAID 1 does not bring back a deleted file
- [x] [evidence/windows-disk.txt](evidence/windows-disk.txt) -- Windows: `Get-Disk` before (RAW), initialise GPT, partition + format E:, PartitionStyle GPT, partitions, test file
- [x] [evidence/windows-disk-console.png](evidence/windows-disk-console.png) -- the guest's PowerShell right after the run: GPT, MSR + E: partitions, E: Data NTFS Healthy
- [x] [evidence/windows-disk-vbox-window.png](evidence/windows-disk-vbox-window.png) -- the same console inside the VirtualBox window, title `osarch-win11 (lab2-network-ok)`
- [x] [evidence/windows-disk-management.png](evidence/windows-disk-management.png) -- Disk Management: Disk 1, Data (E:) NTFS, Basic Data Partition
