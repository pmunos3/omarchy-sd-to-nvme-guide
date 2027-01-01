# Omarchy SD card → NVMe migration guide

A beginner-friendly, research-backed procedure for cloning a complete
[Omarchy](https://omarchy.org) installation from an SD card to an NVMe drive
using Clonezilla Live, written for a general x86-64 audience.

> [!IMPORTANT]
> This guide is an **independent work**. It is not affiliated with, endorsed by,
> or maintained by the Omarchy project, DHH, or Omacom. Omarchy is a trademark
> of its respective owners and is referenced here for identification only.
> See [LICENSE](LICENSE) for terms (CC-BY-4.0).

## What is in this repository

| File | Purpose |
|---|---|
| [`guide.md`](guide.md) | The main procedure: whole-disk Clonezilla migration from SD card to NVMe, with safety checkpoints, verification steps, and a troubleshooting table. |
| [`case-study.md`](case-study.md) | An anonymized real-world review of a migration candidate whose source disk had active Btrfs corruption. Shows why the "check your source health first" stop-conditions matter, and how a recovery-first plan differs from routine cloning. |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history of the guide; current version v1.0.0. |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC-BY-4.0). |

## Provenance and honesty statements

- The procedure is a **researched deliverable, not an executed migration**. No
  disk clone described in it was performed by its authors.
- Time estimates in the guide are arithmetic planning figures at an assumed
  sustained throughput, explicitly labeled as such — not measurements.
- The guide has not been validated against every firmware, disk layout, or
  Omarchy release. Device names (`/dev/sdX`, `/dev/nvme0n1`, `/dev/mmcblk0`)
  are examples; identify your drives by capacity, model, serial, and partition
  layout before any destructive operation.
- Citations were checked at preparation time and are pinned to commit SHAs
  where they reference the Omarchy manual, so they do not rot as branches move.

## License

Copyright (c) 2026 the guide authors. Released under
[CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). You may share and
adapt commercially with attribution. The Omarchy project itself is separately
licensed (MIT); this guide's license applies only to this guide's text.