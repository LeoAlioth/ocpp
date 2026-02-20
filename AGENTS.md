# AGENTS.md

## Project Overview
OCPP Integration for Home Assistant - A custom integration for chargers that support the Open Charge Point Protocol (OCPP).

## Setup Commands

- Install deps: `pip install -r requirements.txt`
- Run tests: `pytest --durations=10 --cov-report term-missing --cov=custom_components.ocpp tests`
- Run linting: `pre-commit install` then `pre-commit run --all-files`

## Code Style

- Python with Home Assistant integration standards
- Single quotes for strings
- Type hints required for all function parameters and return types
- Use functional patterns where possible
- Follow ruff linting rules (configured in .ruff.toml)
- Consistent code formatting with black

## Testing Instructions

- Run full test suite: `pytest --durations=10 --cov-report term-missing --cov=custom_components.ocpp tests`
- Run specific test file: `pytest tests/test_charge_point_v16.py`
- Focus on specific test: `pytest tests/test_charge_point_v16.py -k "test_name"`
- All tests must pass before committing
- Run linting before committing: `pre-commit run --all-files`

## Development Environment

- Use the containerized development environment in `.devcontainer/`
- The dev container includes a standalone Home Assistant instance
- Configuration is in `.devcontainer/configuration.yaml`
- Run tests from the root folder of the project

## Current Focus

**Fixing Multiple Charger Support Issue:**
- Problem: When adding a second OCPP charger, the first charger's entities go unavailable and reappears as a newly discovered device
- Root cause: Configuration reload cycle in `chargepoint.py` triggers full integration reload on every charger connection
- Status: **FIXED** - Configuration update logic in `chargepoint.py` has been modified to prevent unnecessary reloads
- Fix applied: Modified `post_connect()` method to detect new vs existing chargers and skip config updates for new chargers
- Files modified:
  - `custom_components/ocpp/chargepoint.py` - Configuration update logic (COMPLETED)
  - `custom_components/ocpp/api.py` - Connection state management (pending)

## PR Instructions

- Title format: Clear description of the change
- Always run `pytest --durations=10 --cov-report term-missing --cov=custom_components.ocpp tests` before committing
- Always run `pre-commit run --all-files` before committing
- Update documentation for user-facing changes
- Add changelog entry for significant changes
- Ensure backward compatibility is maintained