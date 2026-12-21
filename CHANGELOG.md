# Changelog

All notable changes to `@haruhimemoe/messages` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.16] - 2026-12-21

### Removed

- `train`: the deathstreams and small circles sub-skill labels (`index.sub`, `subskills.names`, `subskills.lines`, `periods.sub`). analysis 0.4.0 dropped both sub-skills.

## [0.2.15] - 2026-12-19

### Added

- `train`: skill tier labels (`index.tiers`, `index.tourneyNote`), the scout play style verdict (`scout.shape`), the "still finding" read progress line (`sources.progressFinding`) and copy for the new sub-skills: aim sharp angles, tapping stamina, alt (spaced streams, cut streams, odd bursts), tech (rhythm changes, mixed snaps, slider tech) and precision high OD.

### Changed

- `train`: skill names follow analysis 0.3.0. Speed is now tapping; stamina is a tapping sub-skill; maps classes add alt and mixed.

### Removed

- `train`: the speed, stamina and accuracy skill names and the `speed.*`, `stamina.sustained`, `accuracy.*` and `precision.sharpAngles` sub-skill names.

## [0.2.14] - 2026-12-19

### Added

- `train`: strings for the skill index and radar, read progress, sub-skills, profile charts and training periods.

## [0.2.13] - 2026-12-18

### Added

- `train`: strings for maps, insights, scout and match costs, tournament training and teams.

## [0.2.12] - 2026-12-18

### Added

- `train`: a catalog for train.haruhime.moe (nav, home, account, palette, footer, legal and brand pages).

## [0.2.11] - 2026-10-12

### Added

- `tourney`: strings for staff signup and applications, people and credits, the Staffing tab and match staff claims.

## [0.2.10] - 2026-10-12

### Added

- `tourney`: strings for modules (Modules tab, module data delete) and the crowdfund module (settings, donations, providers, claims, public block, embed).

## [0.2.9] - 2026-10-12

### Added

- `harumin-bot`: strings for the tournament commands (match, schedule, bracket, pool, roles, result, mp), the Register button and the live draft mirror.

## [0.2.8] - 2026-10-12

### Added

- `tourney`: strings for the Notifications settings tab (webhook targets, event routes, reminder hours, failed and waiting deliveries) and event names.

### Added

- `tourney`: strings for the Notifications tab (Discord webhooks, which events go where, match reminders and failed notifications) and the event names.

## [0.2.7] - 2026-10-12

### Added

- `tourney`: strings for embeds (widget labels, empty state, the embed code builder and Embeds page), the schedule list zone line and match map labels.

## [0.2.6] - 2026-10-12

### Added

- `tourney`: strings for roles and permissions, the Staff tab, the audit log, confirmations and hidden-edition hints.

## [0.2.5] - 2026-10-11

### Added

- `bb`: strings for snippets (the Snippets tool, saving and importing snippet files) and the `snippet` template kind.

## [0.2.4] - 2026-10-11

### Added

- `bb`: strings for template proposals: proposing from a fork, withdrawing, and merging or declining on the original.

## [0.2.3] - 2026-10-11

### Added

- `bb`: strings for the editor's Variables tool.

### Changed

- `bb`: the template form's body hint mentions `{{#key}}...{{/key}}` sections.

## [0.2.2] - 2026-10-11

### Added

- `bb`: strings for the toolbar's tool groups and the Emoji, Table and Art tools, and the flag picker's recent and all lists.

## [0.2.1] - 2026-10-11

### Added

- `bb`: strings for the editor's settings, the problem summary with Fix all, and the profile hover card.

## [0.2.0] - 2026-10-11

### Added

- `bb`: strings for the editor's Markdown and Import tools.

## [0.1.0] - 2026-10-11

### Added

- English catalogs and the loader: `loadMessages`, `messagesLoader`, `LOCALES`, `NAMESPACES`, `DEFAULT_LOCALE`.
- `messages-check-keys`, a command that checks an app's translation keys against the English catalogs.

[unreleased]: https://github.com/haruhimemoe/messages/compare/v0.2.16...HEAD
[0.2.16]: https://github.com/haruhimemoe/messages/compare/v0.2.15...v0.2.16
[0.2.15]: https://github.com/haruhimemoe/messages/compare/v0.2.14...v0.2.15
[0.2.14]: https://github.com/haruhimemoe/messages/compare/v0.2.13...v0.2.14
[0.2.13]: https://github.com/haruhimemoe/messages/compare/v0.2.12...v0.2.13
[0.2.12]: https://github.com/haruhimemoe/messages/compare/v0.2.11...v0.2.12
[0.2.11]: https://github.com/haruhimemoe/messages/compare/v0.2.10...v0.2.11
[0.2.10]: https://github.com/haruhimemoe/messages/compare/v0.2.9...v0.2.10
[0.2.9]: https://github.com/haruhimemoe/messages/compare/v0.2.8...v0.2.9
[0.2.8]: https://github.com/haruhimemoe/messages/compare/v0.2.7...v0.2.8
[0.2.7]: https://github.com/haruhimemoe/messages/compare/v0.2.6...v0.2.7
[0.2.6]: https://github.com/haruhimemoe/messages/compare/v0.2.5...v0.2.6
[0.2.5]: https://github.com/haruhimemoe/messages/compare/v0.2.4...v0.2.5
[0.2.4]: https://github.com/haruhimemoe/messages/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/haruhimemoe/messages/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/haruhimemoe/messages/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/haruhimemoe/messages/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/haruhimemoe/messages/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/haruhimemoe/messages/releases/tag/v0.1.0
