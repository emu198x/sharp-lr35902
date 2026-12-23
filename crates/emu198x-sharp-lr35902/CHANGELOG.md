# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.1](https://github.com/emu198x/sharp-lr35902/compare/emu198x-sharp-lr35902-v0.2.0...emu198x-sharp-lr35902-v0.2.1) - 2026-12-23

### Fixed

- return to a HALT that follows EI when an interrupt was waiting

## [0.2.0] - 2026-12-01

### Added

- Expose the CPU's pre-update increment and decrement address during the
  affected M-cycle so the DMG board can model OAM corruption.

### Changed

- Exhaustive `Sm83` struct literals need the new `idu_addr` field. The
  serialized CPU layout remains compatible.

## 0.1.0

### Added

- First release under the `emu198x-sharp-lr35902` name. Until now the crate was
  `sharp-lr35902`, versioned with the Emu198x suite and unpublished; the entries
  below are from that name.

## [Legacy sharp-lr35902 0.2.0](https://github.com/emu198x/emu198x/releases/tag/sharp-lr35902-v0.2.0) - 2026-06-04

### Other

- *(release)* independent per-machine versioning, baseline 0.2.0
- point CPU test-corpus resolvers at assets/test-suites
- Open Emu198x for public release
- Apply cargo fmt across in-tree edits + refresh Cargo.lock
- Split sharp-lr35902 opcode dispatcher per instruction class
- Add Game Boy skipped boot profiles
- Fix Game Boy sprite mode timing
- pass phase 2 verification gates
- Validate sharp-lr35902 against 49,600 SM83 single-step tests
- Port sharp-lr35902 (SM83) CPU — Phase 1 steps 1-5
