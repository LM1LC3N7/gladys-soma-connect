# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-09

### Changed

- Cover: the official logo of SOMA (with its trademark notice)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.2] - 2026-10-27

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.1] - 2026-10-26

### Added

- SOMA Smart Shades and SOMA Tilt through the local HTTP API of SOMA Connect
  (port 3000, no account, no cloud; the Bluetooth link stays inside SOMA
  Connect): each device is a shutter of the Discovery tab with open, close,
  stop, its position and its battery. Never a switch.
- Both URL forms of SOMA Connect (firmware 3 and later, and older ones),
  chosen from the version it gives.
- Moves sent within 3.5 s or refused, one at a time per shade and side by side
  across shades; positions bounded to 0..100; a position confirmed only by a
  read of it, a position not reached shown on the badge and in the status.
- Stop that goes first: no queue, no read, through a pause, before the first
  read (from `/data`), cancelling the moves not sent yet, cutting a silent
  read, tried again within 3.5 s, then kept and sent again by the next reads
  (3 times at most), and sent again when the reads show the shade still moving.
- Reads never sooner than the interval (also after a restart), the battery at
  most once an hour; pauses after a 429 or a 5xx; the configuration of Gladys
  read again while it fails.
- Close (and the position 0 %) is protective like stop: through a pause,
  before the configuration is read, never refused by a full queue.
- Documentation in English and French.

### Fixed

- No more two useless writes to `/data` per read cycle (the URL form is kept, not
  erased then written again).
- A move replaced by a close is told so, not "cancelled by a stop"; a close
  answered "not sent" or "refused" is never sent afterwards.
- A move started from the SOMA app or a remote after a stop is no longer
  stopped by Gladys: only the reads 2 and 5 s after a stop check it.
- An error 5xx on one shade no longer pauses the moves of all the shades; a
  pause without Retry-After holds the moves 5 min at most, and says its cause.
- A stop kept in `/data` leaves at the start even when the configuration of
  Gladys cannot be read.
- Both URL forms are tried after a 404 whatever the firmware says, and the one
  that answered is kept (firmware 4 on the path form, as pysoma expects).
- A read cut to give the way to a stop no longer marks SOMA Connect
  unreachable.
- The store category is `lighting` (shutters and blinds).
- A decimal position is rounded instead of taken as a wrong answer; the
  follow-up reads conclude "not reached" on a fresh read only; the reads of
  SOMA Connect are 4 at a time at most.

[Unreleased]: https://github.com/LM1LC3N7/gladys-soma-connect/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-soma-connect/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-soma-connect/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-soma-connect/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-soma-connect/releases/tag/v0.1.1
