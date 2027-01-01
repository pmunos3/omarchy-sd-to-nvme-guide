# Case study: a migration candidate whose source disk was corrupt

*Published by [Omega23Gamma](https://www.omega23gamma.net/) · part of the [Omarchy SD-to-NVMe Migration Guide](README.md) · CC BY 4.0*

An anonymized real-world review of the [main guide](guide.md) applied to a
specific machine. The review was performed on 2026-09-20 by an AI assistant
session (HELIX) against a live Omarchy installation running from an SD card
with active Btrfs corruption. All identifying details — disk serials,
filesystem UUIDs, mount paths, user names — have been generalized; the
technical findings and decision logic are unchanged.

> [!IMPORTANT]
> **This case study does not supersede the main guide for healthy sources.**
> The routine migration procedure in `guide.md` remains the correct workflow
> when the source disk is healthy. This document exists to show what happens
> when the "check your source first" stop-conditions actually trip, and why
> recovery-first planning is different from cloning.

## Verified current layout

| Role | Current identity | Finding |
|---|---|---|
| Running system / user-reported SD card | USB MassStorageClass device | ~512 GB (511,868,665,856 bytes); 512-byte logical sectors; a 2 GiB EFI partition mounted `/boot`; a LUKS partition containing Btrfs root |
| Proposed destination disk | SATA-labeled 512 GB device | ~512 GB (512,110,190,592 bytes); 512-byte logical sectors; **reports SATA, not NVMe** — a discrepancy to resolve with the owner |
| User-named first partition | 100 MiB FAT EFI partition, label SYSTEM | NOT a whole drive and NOT large enough for the installation |
| Other destination partitions | reserved-looking, exFAT (mounted), NTFS Recovery | A whole-disk overwrite would erase ALL of them |
| Independent file backup | exFAT removable disk | Mounted at a removable-media path; ~120 GiB available at inspection |

Device paths may change at reboot. Reidentify by serial, capacity, partition
layout, and physical hardware before any destructive operation. The proposed
disk had sufficient raw capacity and matching logical sectors for an eventual
whole-disk copy, but that does not establish source health, target health, or
bootability.

## Critical findings

1. **Active Btrfs corruption:** the inventory read returned Input/output error
   for application extension files and browser/application caches.
   Current-boot kernel messages report bad tree block start (both mirror
   attempts) and error loading properties (-5). This was no longer merely a
   historical-counter concern.
2. **Earlier mount counters** showed nonzero write errors, read errors, and
   corruption counts. These do not identify the underlying cause (media,
   reader, memory, or other faults).
3. **Root `/` was overlayfs** (rw), with boot selecting a read-only snapshot.
   `/home` was the separate persistent Btrfs subvolume. Booting a snapshot is
   NOT proof that restoration to the normal root subvolume was complete.
4. **An offline sector clone will not include volatile overlay changes.**
   Merely copying the SD card does not necessarily reproduce the exact active
   merged root visible at inspection time.
5. **`/etc/fstab` expected the normal root subvolume.** The current
   root-remount service failed because overlay reconfiguration was disallowed.
   Snapshot restoration does not restore `/home`.[^review1]
6. **`/home` enumeration reported ~17.1 GB apparent data**, an incomplete
   lower-bound estimate because some metadata was unreadable. The backup disk
   was much smaller than the complete encrypted source: it is a file-backup
   destination, not adequate for an uncompressed whole-card recovery image.

## Revised action plan — execute in this order

### A. Preserve readable user data first

- Do not clone, format, resize, scrub, run `btrfs check --repair`, or restore
  snapshots on the damaged source as part of this review. Do not force a
  read-write remount.
- Save work and close unnecessary applications; avoid updates, downloads, and
  heavy activity. Keep power stable. Do not reboot before preserving any
  required volatile overlay changes. A live backup is not an
  application-consistent snapshot.
- Back up `/home` (including hidden files and all accessible home directories)
  to a NEW directory on the backup disk without deleting or overwriting
  existing backup contents. Prioritize documents, projects, pictures and other
  personal files before caches.
- Use a GNU tar archive with ACLs, extended attributes, sparse-file support
  and numeric ownership metadata; exFAT cannot directly retain Unix filesystem
  semantics. Do not follow symlinks outside `/home` or recurse into other
  mounted filesystems.
- This archive is UNENCRYPTED and may contain SSH keys, browser profiles and
  credentials. Keep the removable backup physically secure. Do not upload it
  or share its contents.
- Record all read/stat/permission failures and changed-file warnings. A nonzero
  tar exit means the backup must not be advertised as complete. Sockets are
  runtime objects, not restorable regular files. Files outside `/home`,
  `/root`, inaccessible files, mounted external trees and volatile
  system-overlay changes are NOT covered by this scope.
- Verify the destination archive by reading it back, comparing its SHA-256
  with the digest computed while writing, and checking tar structure. This
  proves stored bytes match the stream, NOT that unreadable source files were
  recovered or live databases are consistent. Restore-test representative
  files to a separate location.
- If reads cause disconnects, hangs, worsening instability, or important files
  cannot be recovered, stop repeated file scans and obtain a recovery-first
  offline image. Live filesystem backups need consistency caution.[^review2]

### B. Recover the installation before migration

- For irreplaceable unrecovered data, consider professional recovery before
  more reads.
- Prepare a separate trusted maintenance USB and a healthy recovery destination
  large enough for the ENTIRE source plus a persistent recovery mapfile. The
  file-backup disk was too small for this.
- From the maintenance environment, with the source unmounted, use a tailored
  GNU ddrescue recovery plan that prioritizes readable regions and retains its
  mapfile. Do not improvise a command from current `/dev/sdX` letters. Limit
  retries; do not repair the only original. Diagnose the reader/media and
  obtain hardware health information.
- Preserve the original offline. Inspect/recover from a working copy, keeping
  a pristine recovered image where practical. A raw image may still contain
  filesystem corruption.
- Decide explicitly between repairing/recovering the installation ON A COPY
  and a fresh Omarchy installation followed by restoration of verified user
  files. A fresh install is often safer than trusting a corrupt cloned OS, but
  does not recreate every app/state.
- Identify and preserve any desired changes existing only in the live overlay
  before shutting down. Do not blindly merge overlay upperdir files (whiteouts
  matter). Reconstruct the desired bootable persistent root on healthy
  storage; verify normal root-subvolume boot rather than assuming the current
  snapshot overlay is a restored installation.

### C. Migrate only after the stop conditions are cleared

- Obtain explicit approval to erase the correctly identified WHOLE
  destination disk, including its existing EFI, exFAT and Recovery partitions.
  A single 100 MiB EFI partition alone is not the destination for a
  whole-installation clone.
- If preserving those partitions is required, stop and design a separate
  partition-level migration; the whole-disk Clonezilla workflow does not
  apply.
- If a recovered, healthy and coherent disk image is available, the original
  offline Clonezilla workflow can be used conditionally, selecting the WHOLE
  destination and retaining the conservative partition layout. Do not
  routine-clone a live corrupt filesystem.
- Disconnect the backup disk during destructive migration and reidentify every
  disk in the maintenance environment. Keep the source offline when booting
  its clone to avoid duplicate identifiers. Account for bootloader/UEFI
  entries and encryption unlock.
- Verify boot with the SD card removed, root and boot storage identity, normal
  persistent root (not accidental snapshot overlay), important data,
  applications, absence of new storage errors, and a second successful reboot.
  Expand capacity only afterward.

## Capability and reliability statement

The assisting session could inspect, prepare files, copy readable data and
verify measured results while the session remained running. It could not
guarantee complete recovery, zero faults, or no crash. Active source corruption
already prevented such a guarantee. Privileged work, firmware boot selection,
media handling, unlock passphrases and reboots required user participation or
a separately arranged maintenance environment. No migration or successful
boot from new storage was claimed or performed at review time.

## Review evidence and sources

Live commands: `lsblk` (including byte sizes, transport, serial and logical
sectors), `findmnt`, `df`, `du`, current-boot `journalctl`, GNU tar
`--version`; `/etc/fstab`; the original guide. The original guide text is
preserved as [`guide.md`](guide.md) in this repository. Historical citations
below remain historical, not revalidated on the review date.

[^review1]: Omarchy official snapshot manual (pinned to the `quattro` branch
    commit cited in `guide.md`):
    https://github.com/omacom/omarchy/blob/6392e3c75e47d96179e6b87ed1c5b25667cac6cf/manual/47-system-snapshots.md
[^review2]: GNU tar manual, live-data cautions:
    https://www.gnu.org/software/tar/manual/html_node/Live-untrusted-data.html
---

*Published by [Omega23Gamma](https://www.omega23gamma.net/) · [Twitch](https://www.twitch.tv/omega23gamma) · [CC BY 4.0](LICENSE)*
