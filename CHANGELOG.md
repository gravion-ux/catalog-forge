# Changelog

All notable changes to catalog-forge are documented here.

## [Unreleased]

## [1.0.1] - 2026-12-21

### Fixed

- Crawler HTTP client no longer trusts ambient proxy environment variables
  (`trust_env=False`), so `HTTP(S)_PROXY`/`NO_PROXY` cannot reroute crawl
  traffic around the private-address checks, and a malformed `NO_PROXY`
  entry no longer crashes crawl jobs at client construction.

### Maintenance

- Changelog added for release tracking.
