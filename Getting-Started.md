# Getting Started

This page gets a developer from zero to running the UI and tests on the bundled
OptiX branch.

## Prerequisites

- Python 3.7+.
- `uv` installed.
- A Qt binding for GUI development, usually `PySide6-Essentials`.
- For real denoise runs, a bundled OptiX `Denoiser.exe` must be present or
  `HDU_DENOISER_EXE` must point to a compatible executable.

The packaged OptiX release already includes the runtime denoiser files. A local
source checkout usually needs the vendor files fetched separately before it can
run an actual denoise job.

## Install Deps

From the repo root:

```powershell
uv sync --extra dev --extra pyside6
```

Use `--extra pyside2` or `--extra pyqt5` when testing those Qt bindings.

## Run The GUI

```powershell
uv run h-denoise
```

If you need to force the Qt backend:

```powershell
$env:QT_BACKEND="PySide6"
uv run h-denoise
```

## Select An OptiX Runtime

The bundled OptiX package includes OptiX 8.1, 9.0, and 9.1 runtimes. The default
is OptiX 9.0.

In the GUI, use Settings -> Bundled Runtime -> OptiX Runtime.

For development or scripted runs:

```powershell
$env:HDU_OPTIX_VERSION="9.0"
uv run h-denoise
```

Valid values are `8.1`, `9.0`, and `9.1`.

## Run Tests

```powershell
uv run pytest --tb=short -v
```

The unit and UI tests do not require Houdini. Tests that exercise actual
denoising need the bundled denoiser available or `HDU_DENOISER_EXE` set.

## First-Time Sanity Checks

- The UI opens without exceptions.
- A test EXR file or folder scans AOVs without timing out.
- The runtime summary shows the expected OptiX version.
- Clicking Denoise starts a run on a small multipart EXR sample.
