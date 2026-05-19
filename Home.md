# h_denoise_utils Documentation

Welcome to the h_denoise_utils documentation.

**h_denoise_utils** is a Python GUI and scripting library for denoising
multipart EXR sequences. The bundled OptiX package runs without Houdini by
shipping NVIDIA OptiX `Denoiser.exe` runtimes with the Windows release.

## Features

- Batch denoise EXR image sequences from a file or folder.
- Auto-detect AOVs from multipart EXR files and choose sensible defaults.
- Preserve source OpenEXR metadata while writing denoised multipart output.
- Use the dark themed Qt GUI or the headless scripting API.
- Select bundled OptiX 8.1, 9.0, or 9.1 runtimes in the OptiX package.
- Run the GUI with PySide6, PySide2, PyQt6, or PyQt5.

## Read This First

- [Getting Started](Getting-Started)
- [Release Variants](Release-Variants)
- [Architecture Guide](Architecture)
- [Codebase Tour](Codebase-Tour)
- [Common Tasks](Common-Tasks)
- [Troubleshooting](Troubleshooting)

## Quick Start

### GUI Usage

From a development checkout:

```powershell
uv run h-denoise
```

The installed Windows package launches the same GUI from the packaged
executable. In the bundled OptiX package, Settings -> Bundled Runtime selects
OptiX 8.1, 9.0, or 9.1. OptiX 9.0 is the default.

### Headless Usage

```python
from h_denoise_utils.core.denoiser import Denoiser
from h_denoise_utils.core.config import DenoiseConfig, AOVConfig

denoiser = Denoiser(
    input_path="/path/to/renders",
    denoise_config=DenoiseConfig(backend="optix", prefix="den_"),
    aov_config=AOVConfig(
        beauty_plane="C",
        normal_plane="N",
        albedo_plane="albedo",
    ),
)

prep = denoiser.prepare()
if prep["status"] == "ready":
    for i in range(len(denoiser.files)):
        denoiser.denoise_one(i)
    denoiser.cleanup()
```

For development runs outside the packaged app, either fetch the bundled OptiX
denoiser files or set `HDU_DENOISER_EXE` to a compatible `Denoiser.exe`.

## Contents

- [Getting Started](Getting-Started)
- [Release Variants](Release-Variants)
- [Architecture Guide](Architecture)
- [Codebase Tour](Codebase-Tour)
- [Common Tasks](Common-Tasks)
- [Troubleshooting](Troubleshooting)
- [Glossary](Glossary)
- [API Reference](API-Reference)
