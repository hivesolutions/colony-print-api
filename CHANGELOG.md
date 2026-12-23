# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Python 3.15 in the continuous integration pipeline
* Releases built on Python 3.15
* Titles in the steps of the CI workflows
* Line endings of the files normalized to LF

### Fixed

*

## [0.2.2] - 2026-10-30

### Fixed

* Default base URL of Colony Print answering 404 to every request

## [0.2.1] - 2026-10-08

### Added

* Testing under Python 3.13 and 3.14

### Changed

* Updated the CI workflows to the latest version of the actions

### Fixed

* Source distribution missing from the PyPI releases

## [0.2.0] - 2026-10-08

### Added

* Fonts sent with the print jobs, installed on demand by the nodes - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Listing and installation of the fonts of the nodes - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Building of the fonts to be sent from font files - [#29](https://github.com/hivesolutions/colony-print/issues/29)
* Restart and update of the nodes, and their auto-update enabled and disabled - [#34](https://github.com/hivesolutions/colony-print/issues/34)

## [0.1.2] - 2025-01-19

### Changed

* Re-simplified parameter handling

## [0.1.1] - 2025-01-19

### Changed

* Improved params passing removing the None ones

### Fixed

* Allow printer param to be None in `print` method

## [0.1.0] - 2025-01-19

### Added

* Initial API client release
