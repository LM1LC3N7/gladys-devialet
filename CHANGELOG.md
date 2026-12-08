# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.6] - 2026-12-08

### Fixed

- French trademark notice: "et" instead of "and" between the two brand names

## [0.1.5] - 2026-12-08

### Changed

- Trademark notice for Devialet and Phantom

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-24

### Changed

- Integration SDK 0.16.1 (no change for the speakers).

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-18

### Added

- Devialet Phantom speakers over their local IP control API, without any
  cloud: added by IP address, or found with an optional mDNS search through
  Gladys, and kept by their serial number when their address changes. One
  Gladys device per Devialet system (a stereo pair typed twice is shown once).
- Volume (0 to 100, validated strictly before anything is sent), mute (each
  press reads the mute from the speaker and sets the opposite), play, pause,
  next, previous, playback state, a "Source" dropdown read and set (stereo-pair
  optical inputs by side), the title playing, and a standby button. Every
  command is answered to Gladys within 5 seconds, or dropped, never sent late.
- A speaker in standby, off or unreachable shows its power at 0 and is named
  in the integration status; it is asked again at spaced intervals (5 minutes
  at most). Answers are read with a 64 KB limit and only the expected fields
  are kept.
- "Find the speakers" and "Check the speakers" buttons.
- A created speaker whose address went to another speaker shows its power at
  0, is named in the status ("address unknown, run Find the speakers"), and a
  search runs by itself every 10 minutes until it is found again.

### Fixed

- A command the speaker accepted is no longer reported as failed when Gladys
  is slow to take the states; a command whose request may have left is
  answered "sent, without confirmation" at the deadline, "nothing sent" only
  when no request left, and no needless re-read after a pre-read timeout.
- The speakers are still read when the list of the Gladys devices cannot be
  fetched at start (the SDK's list is used, the fetch is retried every round).
- Answers that are HTTP errors or unreadable are asked again at spaced
  intervals; the identity and the system name are read again every 10
  minutes; the Source options of a created device are never dropped.
- One search at a time, its answers asked 4 at a time within 35 seconds.
- The identity and the system name have their own 10-minute timestamp (a
  failing source list no longer makes them read at every round); the devices
  are published again when the set of created speakers changes (the member
  shown for a stereo pair follows it); the automatic search stops with the
  integration and publishes nothing after it.

### Security

- A serial number or an id `__proto__`, `constructor` or `prototype` from the
  network or from `/data` is refused: the speaker table has no prototype.
- More invisible characters are removed from the texts (bidi marks U+200E,
  U+200F, U+061C, and the separators U+2028, U+2029).

[Unreleased]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-devialet/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-devialet/releases/tag/v0.1.1
