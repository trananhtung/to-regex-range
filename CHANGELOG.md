# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-22

### Added

- Initial release.
- `to_regex_range` / `to_regex_range_with_options` — generate a regex source
  matching an integer range.
- `Options` builder: `capture`, `shorthand`, `wrap`.
- Faithful to the `to-regex-range` npm package for integer ranges (range splitting,
  character classes, quantifiers, negative ranges, and the capture/shorthand/wrap
  options). Zero dependencies; `#![no_std]`.

[0.1.0]: https://github.com/trananhtung/to-regex-range/releases/tag/v0.1.0
