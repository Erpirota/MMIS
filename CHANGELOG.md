# Changelog

Versions follow [Semantic Versioning](https://semver.org).

## Unreleased

- MMIS is now released under the MIT license.
- The test suite runs on GitHub Actions.
- The README has screenshots and download instructions.

## 0.1.0 - 2026-10-06

First public release (release candidate).

- Modpack scan for Fabric, Quilt, Forge and NeoForge, with CurseForge, Modrinth and MultiMC manifests.
- Dependency analysis, with detection of missing dependencies and cycles.
- Conflicts: duplicate mod IDs, declared breaks, loader and Minecraft version mismatches.
- Crash log analysis for crash reports, `latest.log` and JVM `hs_err` files.
- Every finding shows the file, field and value it comes from.
- HTML and JSON reports, comparison of scans, backups with SHA-256 checks.
- Desktop application and `mmis-cli.exe`.
