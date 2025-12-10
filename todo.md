# pytest-playwright-json Plugin Development

## Overview
A pytest plugin that generates Playwright-compatible JSON reports from pytest-playwright test runs.

## Tasks

### Setup
- [x] Create directory structure
- [x] Create pyproject.toml with entry points
- [x] Create __init__.py

### Implementation
- [x] models.py - Playwright JSON schema (Pydantic models)
- [x] collector.py - Collect and transform pytest results
- [x] attachments.py - Handle screenshots, videos, traces
- [x] plugin.py - Main pytest hooks

### Documentation
- [x] README.md with usage instructions

### Testing
- [ ] Test with Playwright-Python-Example
- [ ] Verify JSON output matches Playwright format
- [ ] Test with testdino-py-cli upload

## File Structure
```
plugin/
├── pyproject.toml
├── README.md
├── todo.md
├── src/
│   └── pytest_playwright_json/
│       ├── __init__.py
│       ├── models.py       # Playwright JSON schema
│       ├── collector.py    # Test result collection
│       ├── attachments.py  # Attachment handling
│       └── plugin.py       # Main plugin
└── tests/
    └── test_plugin.py
```

## Usage
```bash
# Install the plugin
pip install -e /path/to/plugin

# Run tests with Playwright JSON output
pytest --playwright-json=report.json
```
