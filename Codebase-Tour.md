# Codebase Tour

Use this as a quick map of where to look for common logic.

## Top-Level Layout

- `ui/`: Qt UI and UI-specific helpers.
- `core/`: Pure denoise logic and configs.
- `discovery/`: Bundled OptiX runtime discovery and EXR/AOV inspection.
- `utils/`: File and process helpers.
- `tests/`: Unit and UI smoke tests.
- `tools/`: Release/package helper scripts.
- `packaging/`: PyInstaller packaging configuration.

## Key Files By Responsibility

### UI

- `ui/main_window.py`: Main window wiring and high-level workflow.
- `ui/sections.py`: Widget construction for each UI section.
- `ui/state.py`: Lightweight UI state containers.
- `ui/aov_scan_manager.py`: AOV scan worker and timeout control.
- `ui/worker.py`: Denoise worker thread.
- `ui/tooltips.py`: Centralized UI tooltip text.

### Core

- `core/denoiser.py`: Orchestrates denoise runs: prepare, denoise, cleanup.
- `core/config.py`: Config dataclasses and validation rules.
- `core/command_builder.py`: Builds bundled OptiX `Denoiser.exe` command
  lines.

### Discovery And Utilities

- `discovery/bundled_denoiser.py`: Finds bundled OptiX runtimes and reads
  runtime override environment variables.
- `discovery/exr_inspector.py`: EXR part/channel inspection.
- `discovery/aov_validator.py`: Validates selected AOV names against input EXR
  contents.
- `utils/file_utils.py`: File scanning and output paths.
- `utils/process_utils.py`: Subprocess execution.

### Release Tooling

- `tools/fetch_optix_denoiser.ps1`: Fetches pinned bundled OptiX denoiser
  release assets.
- `tools/build_windows_package.ps1`: Builds Windows package variants.
- `tools/github_release_metadata.ps1`: Produces release metadata used by the
  dual-variant release workflow.
- `packaging/h-denoise.spec`: PyInstaller spec.

## Suggested Reading Order

1. `ui/main_window.py` for entry points and flow.
2. `ui/sections.py` for UI structure.
3. `ui/aov_scan_manager.py` and `ui/services/aov_inspector.py` for AOV scan.
4. `ui/worker.py` and `core/denoiser.py` for the denoise pipeline.
5. `discovery/bundled_denoiser.py` and `core/command_builder.py` for bundled
   runtime selection and command construction.
