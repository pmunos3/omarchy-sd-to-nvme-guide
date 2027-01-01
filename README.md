<p align="center">
  <a href="https://www.omega23gamma.net/"><img src="assets/omega23gamma.png" width="104" height="104" alt="Omega23Gamma website"></a><br>
  <strong>Omega23Gamma</strong> · <a href="https://www.omega23gamma.net/">Website</a> · <a href="https://www.twitch.tv/omega23gamma">Twitch</a>
</p>

# Omarchy SD card → NVMe migration guide

**v1.1.0 · Beginner migration guide · Clonezilla Live / whole-disk clone**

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
| [`CHANGELOG.md`](CHANGELOG.md) | Version history of the guide; current version v1.1.0. |
| [`LICENSE`](LICENSE) | Creative Commons Attribution 4.0 International (CC-BY-4.0). |
| `assets/omega23gamma.png` | Publisher logo used in this README header. |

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

## License and attribution

Copyright © 2026 pmunos3 (Omega23Gamma).

- **Documentation — [CC BY 4.0](LICENSE).** This includes the guide, the case
  study, and commands embedded in the Markdown. You may share and adapt them,
  including commercially. Give appropriate credit, link to the license,
  indicate changes, and retain applicable notices. Do not imply endorsement.
  [Plain-language summary](https://creativecommons.org/licenses/by/4.0/).

The Omarchy project itself is separately licensed (MIT); this license applies
only to this guide's text, not as an alternative for the same material.
Referenced third-party software retains its own licenses.

The Omega23Gamma name and logo identify the publisher. The CC BY license does
not grant rights to the logo or permission to imply endorsement. For
adaptations, we recommend using your own header and crediting the source as
shown below.

**Example credit** (adjust the changes statement to match your use):

> Adapted from [Omarchy SD-to-NVMe Migration Guide](https://github.com/pmunos3/omarchy-sd-to-nvme-guide) by pmunos3 (Omega23Gamma), © 2026, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes: shortened the checklist for a classroom lab.