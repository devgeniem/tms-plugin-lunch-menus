# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][keep-changelog]
and this project adheres to [Semantic Versioning][semver].

# Unreleased

- TMS-962-2: Register layout to frontpage components.

## [1.1.2] - 2026-12-18

### Fixed

- Allow composer/installers ^2.4. Versions below 2.4.0 are affected by a security advisory (GHSA-cq4x-wmwc-7frq), so Composer refuses to install them.

## [1.1.1] - 2024-02-19

- TMS-1012: Change lunch menus main title

## [1.1.0] - 2023-11-07

- TMS-987:
    - Change start_datetime & end_datetime fields to DateTimePicker & add functionalities for time
    - Fix lunch-block & component not working if start_datetime was before the first lunch date

# Released

## [1.0.0] - 2023-09-15

- TMS-962: First stable version.

## [0.0.1] - 2021-01-01

### Added

- The first release version.


[keep-changelog]: http://keepachangelog.com/en/1.0.0/
[semver]: http://semver.org/spec/v2.0.0.html
