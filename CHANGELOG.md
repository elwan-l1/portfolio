# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow
[Semantic Versioning](https://semver.org/). Each `vX.Y.Z` tag deploys the site and publishes its
section below as the GitHub release notes.

## [Unreleased]

## [4.0.5] - 2026-12-29

### Added

- `/l1/install.sh` redirects to the l1 install script on GitHub.

## [4.0.4] - 2026-12-29

### Changed

- All packages and GitHub Actions updated, including Nitro 3 stable and Pretext 1.0. Prisma stays on
  7 until version 8 is stable for MySQL.

### Security

- Every known vulnerability in the dependencies fixed.

## [4.0.3] - 2026-12-29

### Added

- 404 page with a cell tower drawn in text.

### Changed

- Card art can be up to 200 cells wide or tall, up from 120.

## [4.0.2] - 2026-10-20

### Added

- Link preview image for the home page with Open Graph and Twitter card tags.

### Fixed

- Music starts on iPhone Safari: the audio is unlocked from the tap and plays with the silent switch on.

### Removed

- German and Italian languages.

## [4.0.1] - 2026-10-19

### Fixed

- Deploys upload the release with scp and keep the SSH session open until activation ends, so
  Infomaniak no longer cuts it off and the full output shows in the workflow log.

## [4.0.0] - 2026-10-18

Full rewrite of the portfolio.

### Added

- Content stored in MySQL through Prisma with an idempotent seed.
- Catppuccin Mocha theme in monospace with art drawn as real text: ASCII fields, fitted name, console
  logo and a glitching glyph trail cursor.
- Clickable interests with homelab, printer, shader, logos, FPV and modular synth panels.
- Music with a bass reactive eye and a wall reveal intro.
- Blog with tagged posts, generated text art, view counts and feeds.
- Admin space with a single account, recovery code, todo board and README cards.
- Deployment to Infomaniak on each version tag, with database migrations and GitHub releases.

### Changed

- Moved from Next.js to TanStack Start for a smaller bundle and faster server.

### Security

- Rate limits on auth and blog views per client, and cross site server calls blocked.

[Unreleased]: https://github.com/elwan-l1/portfolio/compare/v4.0.5...HEAD
[4.0.5]: https://github.com/elwan-l1/portfolio/compare/v4.0.4...v4.0.5
[4.0.4]: https://github.com/elwan-l1/portfolio/compare/v4.0.3...v4.0.4
[4.0.3]: https://github.com/elwan-l1/portfolio/compare/v4.0.2...v4.0.3
[4.0.2]: https://github.com/elwan-l1/portfolio/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/elwan-l1/portfolio/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/elwan-l1/portfolio/compare/v3.0.0...v4.0.0
