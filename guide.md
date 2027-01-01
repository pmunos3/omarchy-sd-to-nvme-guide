# Clone Omarchy from an SD card to an NVMe drive

A beginner-friendly migration guide.

> [!NOTE]
> Independent guide — not affiliated with the Omarchy project. Published by
> [Omega23Gamma](https://www.omega23gamma.net/) ·
> [Twitch](https://www.twitch.tv/omega23gamma). See
> [README](README.md) and [LICENSE](LICENSE).

## Query and scope

> Clone an Omarchy OS image running on an SD card to a formatted FAT32 NVMe drive. Recommend a beginner-friendly process, include referenced information as footnotes, timestamp the query, report elapsed time, and save the results as Markdown.

- **Query timestamp:** 2026-09-19 03:17:04 EDT (UTC−04:00). This is the first recorded processing timestamp, not an independently verified message-arrival time.
- **Prepared by:** an AI-assisted research session (model identified in session metadata as gpt-6-astra, provider openai-codex).
- **Deliverable:** A researched procedure, not an executed disk migration. No SD card or NVMe contents were inspected or modified.
- **Assumption:** The SD card contains a complete installed Omarchy system, and you want that installation to boot from the NVMe on the same computer. If the card contains only an installer or an `.img` file, this procedure is not the correct starting point.
- **Hardware assumption:** An x86-64 PC that can boot from its NVMe. An ARM board, Raspberry Pi, or move to a different computer requires hardware-specific guidance.

## Recommendation

**Use Clonezilla Live from a separate USB flash drive to clone the entire SD card onto the entire NVMe drive while Omarchy is shut down.** Clonezilla documents this disk-to-disk replacement workflow and requires the partitions being cloned to be unmounted.[^1][^2]

**The NVMe's existing FAT32 formatting and all its existing data will be replaced.** You do not need to format it again beforehand. A whole-disk clone transfers the partition layout and contents of the source, including its boot partition and Linux installation.[^1][^3]

Do not drag files from the SD card onto FAT32. FAT does not preserve normal Linux file permissions, and copying files alone does not recreate the complete bootable disk layout.[^3][^4] A small FAT-formatted EFI System Partition is normal on UEFI systems; that does not mean the entire Linux system should live on FAT32.[^5]

If you must preserve the NVMe's current FAT32 partition or files, **stop here**. A whole-disk clone is incompatible with that requirement. An image backup stored as files is a different workflow and is not, by itself, a directly bootable replacement drive.

## Before you start

You need:

- The working Omarchy SD card and a reliable reader.
- The NVMe connected internally, or through a compatible **NVMe** USB enclosure. An M.2 SATA-only enclosure is not interchangeable with an NVMe enclosure.
- An expendable USB flash drive for Clonezilla Live; 4 GB or larger is a practical choice. Preparing it can erase its contents.
- A separate backup location for important files—not the NVMe that will be overwritten.
- Stable power, ideally AC power for a laptop.
- Your drive-unlock passphrase, if encrypted, and a keyboard that works before the operating system starts. Do not send anyone your passphrase.

The destination must be at least as large as the **entire SD card**, not merely the used space, for this recommended workflow. Compare exact byte sizes because devices with the same advertised capacity can differ.[^1] Also require matching **logical sector sizes**; ArchWiki cautions against disk cloning between different logical sector sizes.[^3]

Omarchy's current installation instructions default to encryption. Your actual installation may differ. Clonezilla supports LUKS encryption, but encrypted containers may require a block-level copy of the full container, including space that appears unused inside it. Plan for SD-card-sized copying rather than assuming only personal files will be transferred.[^2][^3][^6]

## Step 1 — Back up and identify the drives

1. While Omarchy still runs normally, copy irreplaceable documents, projects, photos, and other important data to a separate backup destination. Open a few backed-up files to check that they are readable.
2. Back up anything currently on the NVMe that you want to keep.
3. Do not treat an Omarchy snapshot as your only backup: the documented snapshot restoration does not restore `/home`, and a snapshot on the source card is not independent protection against card failure.[^7]
4. Open a terminal and run these **read-only** commands:

   ```bash
   lsblk -o NAME,PATH,SIZE,MODEL,SERIAL,TRAN,TYPE,FSTYPE,MOUNTPOINTS
   lsblk -b -d -o NAME,PATH,SIZE,LOG-SEC,MODEL,SERIAL
   findmnt -no SOURCE,FSTYPE /
   ```

5. Write down each drive's size, model, serial number if available, and role:

   | Role | Device path you observed | Exact size in bytes | Model / serial | Logical sector size |
   |---|---|---|---|---|
   | SOURCE — SD card to read | Fill in | Fill in | Fill in | Fill in |
   | DESTINATION — NVMe to erase | Fill in | Fill in | Fill in | Fill in |
   | Clonezilla USB — boot tool only | Fill in | Fill in | Fill in | Fill in |

Device names are **not fixed identities**. A card may appear as `/dev/mmcblk0` or `/dev/sdX`. An internal NVMe may appear as `/dev/nvme0n1`, while a USB-connected NVMe may appear as `/dev/sdX`. These are examples, not your confirmed devices.

A whole drive has `TYPE` equal to `disk`; a numbered child such as `/dev/nvme0n1p1` is a partition. Choose the **whole drive** when cloning. If `/` is on a `/dev/mapper/...` device, follow the `lsblk` tree upward to its physical disk; encryption commonly adds this extra layer.

**Stop if:** the SD card does not contain all the required OS and boot partitions; another disk supplies `/boot`, `/efi`, `/home`, or part of the installation; the destination is smaller; logical sector sizes differ; or you cannot confidently identify the devices. Multi-disk, RAID, and multi-device Btrfs layouts need a tailored plan.

## Step 2 — Prepare a separate Clonezilla USB

The separate USB keeps the boot tool distinct from both the source and destination. Do not use the running Omarchy SD card or the target NVMe for this beginner workflow.

1. Follow the official [Clonezilla USB preparation page](https://clonezilla.org/liveusb.php). Its GNU/Linux instructions include a graphical Etcher method.[^8]
2. Follow its download link and select an appropriate stable **amd64/x86-64 ISO** for an x86-64 PC. Use the official checksum information to verify your download where available.
3. Use a graphical image writer such as Etcher: select the ISO, select **only the expendable USB flash drive**, inspect its displayed identity, and write the image. Wait for the writer's verification to finish.
4. If no suitable writer is installed or your machine cannot run it, use the documented alternative appropriate to your OS rather than improvising a destructive terminal command.
5. Safely eject the USB when the writer finishes.

The USB is only a temporary maintenance environment; it does not install Clonezilla over Omarchy.

## Step 3 — Shut down Omarchy and boot Clonezilla

1. Shut down fully. Do not merely suspend or hibernate.
2. With power off, disconnect unnecessary external drives, including the backup drive. Keep the source SD card, target NVMe, and Clonezilla USB connected. Do not open the computer to disconnect internal drives unless you know how to do so safely.
3. Start the computer and open its one-time boot menu. The key is manufacturer-specific; consult the device manual rather than assuming a particular key.
4. Select the Clonezilla USB. For an existing UEFI installation, use the USB's UEFI boot entry.
5. Use the normal Clonezilla Live entry, choose your language and keyboard, and select **Start Clonezilla**.

Do not change Secure Boot, TPM, storage-controller mode, or unrelated firmware settings merely for this guide. If the maintenance USB will not boot, investigate that specific error first.

Clonezilla must run from the maintenance USB, **not from the Omarchy installation being copied**. Do not mount or browse either disk's partitions from the live environment.[^2]

## Step 4 — Select whole-disk cloning

Follow these selections from Clonezilla's documented disk-to-disk workflow. Wording and prompt order may vary by release.[^1]

1. **device-device** — work directly from one device to another.
2. **Beginner** — use the guided options.
3. **disk_to_local_disk** — copy an entire local disk to another local disk.
4. **Source:** your SD card, identified by capacity and model/serial.
5. **Target:** your NVMe drive, identified by capacity and model/serial.

Recheck device identities in the live environment. Names may have changed since Step 1. If the menus are ambiguous, stop and use Clonezilla's shell option to rerun the `lsblk` commands, then return to the workflow. If any source or destination partition shows a mount point, stop and resolve that before proceeding.

For a healthy source, choose **skip source filesystem checking/repair** when asked; this migration should not automatically repair or modify your original. If the source already has errors, stop and plan recovery rather than treating a routine clone as a repair.

When asked how to create the destination partition table, choose **`-k0` — use the source partition table**. This keeps the initial migration conservative. Do not select proportional expansion (`-k1`) for this beginner procedure; leave capacity expansion for after a successful boot, especially with encryption.[^1]

Choose **power off** when finished, or select power off at the final completion menu.

### Final safety checkpoint

Before approving any overwrite prompt, say or read this aloud:

> I am reading FROM the SD card and overwriting TO the NVMe. The NVMe contains nothing I still need. The Clonezilla USB is neither the source nor the destination.

Confirm the displayed direction each time Clonezilla asks. If a boot-loader copying prompt appears, allow copying the source's boot data as part of the whole-disk migration. Do not substitute a generic GRUB repair command: Omarchy installations can use different boot arrangements, including Limine.[^7]

## Step 5 — Let the clone finish

- Do not remove drives, close the laptop lid, or interrupt power.
- Watch for read errors, write errors, disconnects, or a failed completion message.
- If Clonezilla offers a relevant verification option, use it. Regardless, a success message is not a substitute for booting and checking the new installation.
- Photograph or record the final result and any errors.
- Power off only after Clonezilla reports completion.

If the SD card produces read errors, stop routine migration attempts. A failing card may need a recovery-first workflow such as GNU ddrescue, not repeated cloning or automatic filesystem repair.[^3]

## Step 6 — First boot: NVMe only

1. With the computer powered off, remove the Clonezilla USB and **remove the original SD card**.
2. If the NVMe was connected through an enclosure, install it in its intended internal slot, if that is your intended boot arrangement. Follow the computer manufacturer's service instructions or obtain help.
3. Start the computer and use the firmware boot menu to choose the NVMe or its appropriate Omarchy boot entry.
4. If encrypted, enter your existing unlock passphrase yourself.
5. Log in normally.

**Keep the original SD card disconnected whenever booting the clone.** Cloning duplicates identifiers such as filesystem UUIDs; with both connected, the system can select the wrong filesystem.[^1] Do not change UUIDs as a beginner workaround because boot and mount configuration may depend on them.

A whole-disk clone copies on-disk boot files, but it does not guarantee that firmware boot entries will point to the replacement device. A boot-entry repair may be needed. That is a reason to preserve the SD card, not a reason to erase or reinstall immediately.

## Step 7 — Verify before declaring success

After booting with the SD card physically removed, run:

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,PATH,SIZE,MODEL,TYPE,FSTYPE,MOUNTPOINTS
findmnt /boot
findmnt /efi
findmnt /boot/efi
```

Not every boot mount point will exist; that alone is not an error. Check whichever location your installation actually uses. For an encrypted root, use the `lsblk` tree to confirm that the mapped root device is backed by the NVMe.

Then verify:

- [ ] Omarchy reaches the desktop without the SD card.
- [ ] The root filesystem and required boot partition are on the NVMe.
- [ ] Expected files, applications, settings, and networking work.
- [ ] You can create, save, reopen, and remove a small test document.
- [ ] A second restart succeeds without the SD card.
- [ ] Clonezilla did not report unresolved copy errors.

These are practical operational checks, **not a claimed byte-for-byte comparison**. Keep both your independent backup and the original SD card until you have several successful boots and are satisfied that important data is intact. Treat the card as an offline fallback, not an extra drive to reconnect during normal use.

## Step 8 — Use the extra NVMe capacity later

With the source partition layout retained, the new installation may initially have approximately the SD card's original usable capacity, with the rest of the NVMe unallocated. That is expected.[^1]

Do not resize during the first migration attempt. First prove that the NVMe boots reliably.

Afterward, obtain a layout-specific expansion procedure. An encrypted installation may require expanding the partition, the unlocked encryption mapping, and the filesystem in the correct order; an LVM layout adds another layer. Do not assume that dragging a partition edge in a GUI completes every layer. Never reformat the Linux or encryption partition to reclaim space.

## If something goes wrong

| Symptom | Beginner-safe next step |
|---|---|
| Destination is smaller or logical sectors differ | Cancel. Use a suitable target or get a tailored migration plan; do not bypass safety checks. |
| Clonezilla cannot see the NVMe | Stop. Check enclosure compatibility, connections, and firmware detection; do not guess which disk is the NVMe. |
| Clonezilla reports I/O errors | Record the exact error. Do not erase the source or assume the clone is complete. |
| NVMe is not a boot option | Check firmware NVMe boot support and installation/enclosure arrangement. Boot-entry repair may be necessary. |
| Boot menu appears but Omarchy cannot find its root filesystem | Record the error. Storage drivers in the initramfs or boot configuration may need attention. Keep the source intact. |
| It boots only with the SD card inserted | Migration is not verified. Boot files or root selection may still depend on the SD card. |
| Files seem missing | Stop writing to the destination and compare against your independent backup and preserved source. |

To return to the original system, power off, disconnect the clone or have the NVMe safely disconnected if needed, reinsert the original SD card, and boot it. Avoid booting either installation with both duplicate disks attached. If physical access is difficult, get assistance rather than opening unfamiliar hardware.

## How long will the migration take?

**Actual cloning duration: not measured; no clone was performed.** Capacity, encryption, SD-card speed, reader speed, and connection quality are unknown.

For planning only, assuming a sustained **30 MB/s** and decimal GB/MB:

| Amount actually copied | Calculated transfer time, excluding overhead |
|---|---|
| 64 GB | About 36 minutes |
| 128 GB | About 71 minutes |

Formula: `seconds = bytes copied / bytes per second`. These examples were calculated with Python; they are not measurements or promises. Add time for backups, USB preparation, setup, verification, and possible boot troubleshooting. The SD card/reader can remain the bottleneck even with a fast NVMe. A raw copy of an encrypted container can take substantially longer than a used-block copy of a mostly empty filesystem.[^2][^3]

## Completion and provenance

- The guide is based on the official Clonezilla documentation, ArchWiki, and the official Omarchy manual source listed below.
- The hosted Omarchy website/manual returned HTTP 403 during research; the manual was successfully consulted through the official repository instead.
- The instructions have not been tested on any particular SD card, NVMe, firmware, or disk layout. No device-specific paths have been assumed as confirmed.
- **Guide preparation elapsed time: 00:03:40 (HH:MM:SS).** Measured from the first recorded processing timestamp through content readback and footnote validation at 2026-09-19T03:20:44-04:00. Excludes the final metadata write and response rendering. Actual disk cloning was not performed.
- A follow-up review of a real (anonymized) migration candidate on a source disk with active Btrfs corruption is documented in [`case-study.md`](case-study.md); it does not change the procedure above but shows why its stop-conditions exist.

## Footnotes

All Omarchy manual citations are pinned to commit `6392e3c75e47d96179e6b87ed1c5b25667cac6cf` of the `quattro` branch so they remain stable as the branch moves.

[^1]: Clonezilla, **Disk to disk clone**. Covers whole-disk source/target selection, Beginner mode, equal-or-larger destination, `-k0`/`-k1`, overwrite warnings, poweroff, and the duplicate-UUID warning. https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live/doc/03_Disk_to_disk_clone — accessed 2026-09-19.

[^2]: Clonezilla, **About / Features / Limitations**. Documents supported filesystems and LUKS, block-copy fallback, x86 live-environment requirements, and the requirement that cloned partitions be unmounted. https://clonezilla.org/ — accessed 2026-09-19.

[^3]: ArchWiki, **Disk cloning**. Documents logical-sector-size incompatibilities, cloning approaches, encrypted-container block-copy fallback, and recovery tools. Only relevant migration guidance was used; recovery commands are deliberately not reproduced as a beginner procedure. https://wiki.archlinux.org/title/Disk_cloning — accessed 2026-09-19.

[^4]: ArchWiki, **FAT**. Notes that FAT does not support Linux file permissions. https://wiki.archlinux.org/title/FAT — accessed 2026-09-19.

[^5]: ArchWiki, **EFI system partition**. Explains the FAT-formatted partition used to hold UEFI boot files, distinct from the Linux root filesystem. https://wiki.archlinux.org/title/EFI_system_partition — accessed 2026-09-19.

[^6]: Omarchy official manual, **Getting Started**, repository source pinned to the `quattro` branch commit above. Documents encryption by default and the need for a pre-boot-capable keyboard. The repository README identifies `manual/` as the authoritative manual source. https://github.com/omacom/omarchy/blob/6392e3c75e47d96179e6b87ed1c5b25667cac6cf/manual/02-getting-started.md and https://github.com/omacom/omarchy/blob/6392e3c75e47d96179e6b87ed1c5b25667cac6cf/README.md — accessed via raw GitHub content on 2026-09-19; URLs re-pinned 2026-12-31.

[^7]: Omarchy official manual, **System snapshots**, repository source pinned to the `quattro` branch commit above. Explains Limine integration and that snapshot restoration does not restore `/home`. https://github.com/omacom/omarchy/blob/6392e3c75e47d96179e6b87ed1c5b25667cac6cf/manual/47-system-snapshots.md — accessed via raw GitHub content on 2026-09-19; URL re-pinned 2026-12-31.

[^8]: Clonezilla, **Clonezilla Live on USB flash drive or USB hard drive**. Official USB-creation methods, including GNU/Linux Etcher and UEFI options. https://clonezilla.org/liveusb.php — accessed 2026-09-19.
---

*Published by [Omega23Gamma](https://www.omega23gamma.net/) · [Twitch](https://www.twitch.tv/omega23gamma) · [CC BY 4.0](LICENSE)*
