# h_denoise_utils Architecture Guide

This guide maps the main modules to responsibilities and shows the core data
flows in the GUI and headless paths. It is intended as a quick orientation for
new contributors working on the bundled OptiX branch.

## Read This First

- `ui/main_window.py`: `BaseWindow` and `show()` are the GUI entry points.
- `ui/sections.py`: UI construction for each screen section.
- `ui/aov_scan_manager.py`: AOV scanning workflow and timeout handling.
- `ui/worker.py`: Background denoise execution and progress/log signals.
- `core/denoiser.py`: File discovery, validation, and denoise orchestration.
- `core/config.py`: Config dataclasses and validation rules.
- `discovery/bundled_denoiser.py`: Bundled OptiX runtime discovery.

## High-Level Flow

```text
User
 |  (path edit / scan)
 v
BaseWindow
 |--> AovScanManager --> aov_inspector / exr_inspector
 |            |                  |
 |            +--> AovState/UI updates
 |
 |  (Denoise)
 v
DenoiseWorker --> core.Denoiser
                   |--> bundled_denoiser
                   |--> command_builder
                   |--> process_utils (Denoiser.exe subprocess)
                   +--> file_utils (scan/copy paths)
```

## Module Map

### UI Layer (`h_denoise_utils.ui`)

- `ui/main_window.py`: Main window shell, high-level orchestration, and signal
  wiring.
- `ui/sections.py`: Builds the major UI blocks, including source,
  destination, AOV settings, bundled runtime settings, action bar, and logs.
- `ui/state.py`: Lightweight state containers for input, AOV, UI, and denoise
  state.
- `ui/aov_scan_manager.py`: Runs AOV inspection in a worker thread, with
  timeout and stale-result protection.
- `ui/worker.py`: `DenoiseWorker` thread that calls `core.Denoiser` and
  reports progress/logs to the UI.
- `ui/logging_handler.py`: Bridges Python logging into Qt signals for the log
  table.
- `ui/services/aov_inspector.py`: Non-UI AOV analysis service.
- `ui/services/recent_paths.py`: Load/save recent paths in settings.
- `ui/services/output_paths.py`: Output preview path helper.

### Core Layer (`h_denoise_utils.core`)

- `core/config.py`: Dataclasses and validation for denoise and AOV configs.
  The bundled branch accepts only the `optix` backend.
- `core/denoiser.py`: Denoise orchestration, including file discovery, temp
  workspace setup, AOV validation, legacy option rejection, command execution,
  and cleanup.
- `core/command_builder.py`: Builds the bundled OptiX multipart command line.

### Discovery Layer (`h_denoise_utils.discovery`)

- `bundled_denoiser.py`: Locates bundled OptiX 8.1, 9.0, and 9.1 runtime
  folders, handles `HDU_OPTIX_VERSION`, and supports `HDU_DENOISER_EXE` for
  development overrides.
- `exr_inspector.py`: Reads EXR part/channel information without Houdini.
- `aov_validator.py`: Filters AOVs based on EXR contents.

### Utilities (`h_denoise_utils.utils`)

- `file_utils.py`: File scanning, sorting, and output path helpers.
- `process_utils.py`: Subprocess execution helpers.

### Scripting Path

- `core/denoiser.py`: Headless API for batch denoise runs without Qt.
- `core/config.py`: `DenoiseConfig` and `AOVConfig` inputs for scripted use.

## Main Data Flows

### AOV Scan Flow

1. User edits Source Path or clicks Scan.
2. `BaseWindow._analyze_input` resolves the effective input path and starts
   `AovScanManager`.
3. `AovScanManager` runs `ui/services/aov_inspector.analyze_aovs` in a worker
   thread and emits `completed` or `timed_out`.
4. `BaseWindow._on_aov_analysis_complete` updates `AovState` and refreshes the
   AOV widgets.

### Denoise Run Flow

1. User clicks Denoise.
2. `BaseWindow._start_denoise` collects UI selections into `DenoiseConfig` and
   `AOVConfig`.
3. `DenoiseWorker` runs in the background and calls `core.Denoiser`.
4. `core.Denoiser` locates the selected bundled runtime, builds a multipart
   command, runs `Denoiser.exe`, and copies/writes outputs.
5. Progress and logs are emitted back to the UI; a summary is shown on finish.

## Reading Order

1. `ui/main_window.py`: Start at `BaseWindow.__init__`, then follow
   `_setup_ui` -> `ui/sections.py` and `_connect_signals`.
2. `ui/aov_scan_manager.py` and `ui/services/aov_inspector.py` for AOV
   detection behavior.
3. `ui/worker.py`, then `core/denoiser.py` for the denoise pipeline.
4. `discovery/bundled_denoiser.py` and `core/command_builder.py` for runtime
   selection and command generation.
