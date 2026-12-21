# Changelog

## Unreleased

### Added

- add apt/dpkg fallback to package wrapper (Debian-family support) (2026-12-09, `dc3efec`)
- Add Default impl for TimerConfig (fix build) (2026-12-07, `c02e36c`)
- Implement real 'run' + cron validation; fix state load panic (2026-12-07, `59671f7`)
- Add CONTRIBUTING.md (2026-12-02, `22f4fa6`)
- Add SECURITY.md (2026-12-02, `c630743`)
- Add docs directory (2026-12-02, `ed01a6d`)
- Add CHANGELOG.md (2026-12-02, `959c43c`)
- Add CI workflow and normalize formatting (2026-11-30, `69511e8`)
- Add tools-sigmaos.sh interconnect script (2026-11-30, `8c996c7`)
- initial timer implementation (2026-11-30, `7d5e3f2`)
- Add sigmatimer module (extracted from SigmaOS-system) (2026-11-21, `2ebb092`)
- Add .gitignore policy: *.md files moved to Wikis (2026-11-20, `6a141b7`)
- Add README and LICENSE (2026-11-16, `158df81`)
- Add timer2 component domain model (2026-11-16, `81b7667`)

### Fixed

- component name matches repo (SigmaOS-timer2) (2026-12-07, `48c5e2e`)
- replace phantom Component boilerplate in main.rs with compiling entry (2026-11-17, `67fc464`)

### Changed

- Revert "consolidate: identical duplicate of SigmaOS-timer" (2026-12-08, `af92203`)
- identical duplicate of SigmaOS-timer (2026-12-07, `cdd26dc`)
- Revert "fix(manifest): component name matches repo (SigmaOS-timer2)" (2026-12-07, `67dbd50`)
- Revert "Mark consolidated into SigmaOS-timer (identical duplicate)" (2026-12-07, `af55989`)
- Mark consolidated into SigmaOS-timer (identical duplicate) (2026-12-07, `e33d2bf`)
- Update Cargo.lock (2026-12-01, `3313f82`)
- standardize to GPL-3.0-or-later (2026-11-30, `8fa7992`)
- Update wiki: Standardize format with AAA pattern, principles, architecture (2026-11-22, `a4d5503`)
- remove scaffold README (docs live in wiki) (2026-11-21, `4b2c84d`)
- convert scaffold to SigmaOS app-integration component (2026-11-21, `8753a25`)
- Initial wiki content for SigmaOS-SigmaOS-timer2 component (2026-11-20, `45f08fc`)
- Initial wiki content for SigmaOS-SigmaOS-timer2 component (2026-11-20, `193146d`)
- Remove build artifacts and ignore target dir (2026-11-16, `b45934b`)
