# Changelog

All notable changes to this guide are documented here.
Versioning follows [SemVer](https://semver.org/); this is a documentation-only
repository, so version bumps track content changes to the procedure.

## [1.1.0] - 2026-12-31

### Added

- Omega23Gamma publisher branding: logo header block with website and Twitch
  links in `README.md`, publisher logo at `assets/omega23gamma.png`, version
  line, and brand/attribution notice with a CC BY 4.0 credit example —
  matching the sibling `omarchy-luks2-migration` guide's branding.
- Publisher footer lines in `guide.md` and `case-study.md`.

### Changed

- License section rewritten as "License and attribution": copyright stated as
  pmunos3 (Omega23Gamma); clarifies that the CC BY license covers this guide's
  text and does not grant rights to the Omega23Gamma name or logo.

No changes to the migration procedure itself.

## [1.0.0] - 2026-12-31

### Added

- Initial public release.
- `guide.md`: beginner-friendly Clonezilla Live whole-disk migration procedure
  (SD card → NVMe), with safety checkpoints, verification steps, troubleshooting
  table, and planning-only time estimates. All eight citations verified at
  publication; Omarchy manual references pinned to commit
  `6392e3c75e47d96179e6b87ed1c5b25667cac6cf`.
- `case-study.md`: anonymized real-world review of a migration candidate whose
  source disk had active Btrfs corruption; documents the recovery-first plan
  (data preservation → ddrescue recovery → conditional migration) and why the
  guide's stop-conditions exist.
- `README.md`: repository overview, independence statement (not affiliated with
  the Omarchy project), and provenance/honesty disclosures.
- `LICENSE`: CC-BY-4.0 (official legal text).

### Notes

- The procedure is a researched deliverable, not an executed migration; no disk
  clone described was performed by the authors.
- Pre-publication validation: independent Claude Code read-only audit
  (verdict: SHIP WITH FIXES; all findings resolved before publication).

## [Unreleased]

- Nothing planned at present. Corrections to procedure text or citations will
  be released as patch versions; structural changes minor versions.