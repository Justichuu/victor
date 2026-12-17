# Changelog

Every notable change to this project, newest first, written for the people who use it, not a list of commits.
Format: Keep a Changelog 2.0.0 (keepachangelog.com/en/2.0.0). Versions: ChuuVersion, tags invented in U's naming: up to 8 faces of 1, 0 and u with a dot (u.1.0u, 1u10.01uu).
Stages: experimental, staging (waiting for a Review yes), stable (HEAD at a version tag); manifests keep their formats.
A release moves everything under Unreleased to `## [VERSION] - YYYY-MM-DD`; empty sections are left out.
Each entry carries its tag: [W] witnessed, naming the run that showed it; [R] reasoned; [A] asserted.
Not checked says what was not, and the one thing that would settle it.

## [Unreleased]

### Changed

- 2026-12-14: The README says who Victor is for, that the probe needs Node.js and no packages, and that the overlap score reads only a to z and 0 to 9. [R]

### Fixed

- 2026-12-17: The hashed probe takes each 3-gram's sign from the hash's top bit. The low bit it used is the bucket's own parity when the size is even, so every sign was fixed and unrelated text scored high: the old README pair shares no 3-gram yet read 0.4113; it now reads -0.0387. `npm run try` and the README use a pair that does share pieces. [W] `npm test`, 10 passed.
- 2026-12-14: The README and the top of `tests/space.test.js` count five checks in that file, not four. [R]
- 2026-12-14: The README sample output includes the last line the probe prints. [R]
- 2026-12-14: A test comment dates its quote without a pronoun. [R]

### Not checked

- 2026-12-14: No command was run, because no shell was available. Running `npm test` and `npm run try` on a fresh copy would settle it. [R]
