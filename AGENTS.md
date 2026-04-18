# Repository Guidelines

## Project Structure & Module Organization
`main/` contains the ESP-IDF application and board integrations. Core entry points live in `main.cc`, `application.cc`, and `mcp_server.cc`; board-specific code is under `main/boards/`, and shared feature areas such as `audio/`, `display/`, `led/`, and `protocols/` are split into subdirectories. `docs/` holds protocol and board authoring guides, `partitions/` stores versioned partition tables, and `scripts/` contains release, asset, and utility tooling. Treat `build/` as generated output.

## Build, Test, and Development Commands
Use ESP-IDF `>= 5.5.2` as declared in `main/idf_component.yml`.

- `idf.py set-target esp32s3 build` builds the current configuration locally.
- `idf.py flash monitor` flashes firmware and opens the serial monitor.
- `python scripts/release.py --list-boards --json` lists supported board variants.
- `python scripts/release.py <board> --name <variant>` reproduces the CI board build flow and emits `build/merged-binary.bin`.

Prefer the release script when validating board-specific changes because `.github/workflows/build.yml` uses that path in CI.

## Coding Style & Naming Conventions
This project follows Google-style C++ with the repository `.clang-format`: 4-space indentation, 100-column limit, left-aligned pointers, and sorted includes. Run `clang-format` on touched C/C++ headers and sources before submitting. Match the existing naming pattern: files use lowercase with underscores or short module names (`device_state_machine.cc`), types use PascalCase, and functions/variables follow the prevailing local style in the edited file.

## Testing Guidelines
There is no separate unit-test directory in this repository. Minimum validation is a successful board build for the affected target plus focused runtime checks on hardware when audio, display, networking, OTA, or board support changes. For board additions, test the exact board variant you touched and note the command used in the PR.

## Commit & Pull Request Guidelines
Recent history favors short imperative subjects, often with Conventional Commit prefixes, for example `feat(cardputer-adv): ...` or `fix: ...`. Keep commits scoped to one change. PRs should include a concise description, impacted boards or modules, linked issues, and photos or logs when the change affects UI, display, audio, or device behavior. Mention any required `sdkconfig` or partition implications explicitly.
