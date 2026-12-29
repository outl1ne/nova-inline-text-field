# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.2] - 29-12-2026

### Security

- The inline update endpoint now requires a logged-in user with access to Nova. Previously it accepted requests from guests.

## [2.0.5] - 09-09-2024

### Changed

- Fixed field lookup in Stacks/Panels (huge thanks to [@buttjer](https://github.com/buttjer))

## [2.0.4] - 24-05-2023

### Changed

- Fixed field handling in Lenses (thanks to [@ndrez-outl1ne](https://github.com/ndrez-outl1ne))

## [2.0.3] - 23-10-2022

### Changed

- `maxWidth()` fixes

## [2.0.2] - 05-09-2022

### Added

- `maxWidth()` function to field to allow constraining width on index view

### Changed

- Removed custom form text field, replaced with Nova's own
- Updated packages

## [2.0.1] - 29-08-2022

### Added

- Nova 4.12 support

### Changed

- Updated packages

## [2.0.0] - 20-07-2022

### Added

- Nova 4 support

### Changed

- Namespace changed from OptimistDigital to Outl1ne
- Updated packages

## [1.0.4] - 07-02-2022

### Changed

- Fixed numeric value causing a JS exception (thanks to [@jeffersonsimaogoncalves](https://github.com/jeffersonsimaogoncalves))
- Updated packages

## [1.0.3] - 14-01-2022

### Changed

- Fixed fields with no value (null) not showing the edit button
- Updated packages

## [1.0.2] - 21-10-2021

### Changed

- UX improvements (double-click / single-click separation)
- Fixed issue with double styles

## [1.0.1] - 21-10-2021

### Changed

- UI improvements
- Fixed validation error

## [1.0.0] - 21-10-2021

Initial release.
