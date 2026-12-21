# Changelog

## Unreleased

### Added

- Add CONTRIBUTING.md (2026-12-02, `4254592`)
- Add SECURITY.md (2026-12-02, `97f61b1`)
- Add docs directory (2026-12-02, `ec2b945`)
- Add CHANGELOG.md (2026-12-02, `7c8ccf8`)
- Implement DKMS kernel module manager with per-kernel status tracking (2026-11-24, `4f13ba3`)
- Add Wiki documentation link to README (2026-11-24, `d3d4110`)
- Add AGENTS.md and COMPONENT.tomL for SigmaOS standards (2026-11-23, `0475b8c`)
- Add COMPONENT.toml manifest and sigmaos interconnect helper (2026-11-22, `e9d01c8`)

### Fixed

- Fix ambiguous Into conversion in status command (2026-11-24, `a3d91bd`)

### Changed

- cover dkms db — module lifecycle, per-kernel status, missing_for_kernel (2026-11-26, `6cc7b18`)
- tools-sigmaos v2.1: dual manifest dep parsing + check command (2026-11-24, `4c089a6`)
- Upgrade tools-sigmaos.sh to v2 with interconnect commands (2026-11-24, `55e6eb8`)
- Initial SigmaOS component scaffold: dkms (2026-11-22, `6bd6f8e`)
