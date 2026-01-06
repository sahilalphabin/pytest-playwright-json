# Changelog

All notable changes to pytest-playwright-json will be documented in this file.

## [0.1.3] - 2026-01-06

### Enhanced
- **Help Documentation**: Added comprehensive help text with detailed examples and usage instructions
- **Stats Debugging**: Added verbose output to show stats from each report file during merge
- **Documentation**: Added complete sharding examples and configuration files

## [0.1.3] - 2026-01-06

### Added
- **Merge Command**: Added `pytest-playwright-json-merge` CLI command to merge multiple Playwright JSON reports from sharded test runs
- **Shard Support**: Merge command automatically finds and merges `report*.json` files (report.json, report-1.json, report-2.json, etc.)
- **Verbose Output**: Added `-v/--verbose` flag to show detailed stats from each report file during merge
- **Version Flag**: Added `--version` flag to display package version

### Enhanced
- **Stats Merging**: Improved stats aggregation to correctly handle Playwright format (expected/unexpected instead of passed/failed)
- **Help Documentation**: Enhanced help text with detailed examples and usage instructions
- **Error Handling**: Better handling of missing or malformed stats in reports

### Fixed
- **Stats Calculation**: Fixed total test count calculation to use `expected + unexpected + skipped`
- **Report Discovery**: Improved recursive search to find all shard reports in subdirectories

## [0.1.2] - Previous Release
- Base functionality with JSON report generation
- Automatic attachment discovery
- Playwright-compatible report format

## [0.1.0] - Initial Release
- Initial release with basic JSON report generation

