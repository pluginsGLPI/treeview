# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [UNRELEASED]

### Fixed

- Use the `/favicon.ico` URL, `/pics/favicon.ico` is deprecated since GLPI 11.0.15

## [1.21.2] - 2026-12-04

### Changed

- Make the plugin compatible with the Content Security Policy

### Fixed

- Performance: remove an unused query, read only the displayed columns, load `treeview.css` on the tree frame only, add an index on the preferences `users_id` column

## [1.21.1] - 2026-11-05

### Added

- Display GLPI 11 Custom Assets in the location tree

### Fixed

- Prevent custom assets from other asset definitions from appearing in the same location
- Add Transifex translations link to README

### Fixed

- Show child entities items in tree when recursive mode is enabled

## [1.21.0] - 2026-09-07

### Added

- GLPI 12 compatibility

### Fixed

- CI: fix Psalm cache directory, drop the stray `glpi-project/tools` composer dependency, declare a unique composer autoloader suffix

## [1.20.3] - 2026-09-04

### Fixed

- Enforce item / pref rights and sanitize inputs in tree loading
- Remove deprecated `/public` prefix from generated plugin URLs

## [1.20.2] - 2026-06-24

### Fixed

- Improve rendering of node name and location

## [1.20.1] - 2026-05-12

### Fixed

- Fix error message "Unknown '_sx' function"

## [1.20.0] - 2025-09-16

### Added

- GLPI 11 compatibility

## [1.10.2]

### Fixed

- Tree not displayed

## [1.10.1]

### Added

- Add Japanese (Japan) locale

## [1.10.0]

### Added

- GLPI 10 compatibility

### Fixed

- Fix file delimiters

## [1.9.1]

### Added

- Add Czech (Czech Republic) locale

## [1.9.0]

### Added
- GLPI 9.5 compatibility
