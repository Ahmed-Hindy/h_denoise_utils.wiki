# Common Tasks

## Add A UI Control

1. Add the widget in `ui/sections.py` in the appropriate section builder.
2. Store it on `window` so `main_window.py` can access it.
3. Wire signals in `BaseWindow._connect_signals` in `ui/main_window.py`.
4. Update state in the relevant setter method.
5. Add or update a small test if behavior changes.

## Add A New Preset

1. Update `PRESETS` in `core/config.py`.
2. Confirm UI default logic in `ui/main_window.py`.
3. Add or update a unit test in `tests/test_config.py`.

## Add A New AOV Detection Rule

1. Update `ui/services/aov_inspector.py` if the rule is part of the UI scan
   service.
2. Update `discovery/exr_inspector.py` if the low-level EXR part/channel
   extraction needs to change.
3. Keep `ui/aov_scan_manager.py` focused on thread/timeout orchestration.
4. Add a unit test in `tests/test_aov_inspector.py` or
   `tests/test_exr_inspector.py`.

## Add A Bundled OptiX Command Option

1. Extend `DenoiseConfig` or `AOVConfig` in `core/config.py`.
2. Reject unsupported combinations in `core/denoiser.py` until the option is
   validated against the bundled runtime.
3. Update `core/command_builder.py` to pass the option to `Denoiser.exe`.
4. Update `ui/sections.py` and `ui/main_window.py` to expose and collect the
   value.
5. Add tests in `tests/test_command_builder.py`, `tests/test_config.py`, and a
   focused UI test when the setting is user-facing.

## Add A Bundled OptiX Runtime

1. Update the runtime list and defaults in `discovery/bundled_denoiser.py`.
2. Update `tools/fetch_optix_denoiser.ps1` with the expected release asset,
   source commit, and OptiX SDK commit.
3. Confirm `packaging/h-denoise.spec` includes the vendor runtime directory.
4. Update release documentation and local validation notes.
5. Add or update tests in `tests/test_bundled_denoiser.py`.

## Run A Headless Smoke Test

Use the scripting API directly:

```python
from h_denoise_utils.core.config import AOVConfig, DenoiseConfig
from h_denoise_utils.core.denoiser import Denoiser

denoiser = Denoiser(
    input_path="/path/to/images",
    denoise_config=DenoiseConfig(backend="optix", prefix="den_"),
    aov_config=AOVConfig(
        beauty_plane="C",
        normal_plane="N",
        albedo_plane="albedo",
    ),
)

prep = denoiser.prepare()
if prep["status"] == "ready":
    denoiser.denoise_one(0)
    denoiser.cleanup()
```

For source checkouts, make sure the bundled denoiser files exist or set
`HDU_DENOISER_EXE` before running the smoke test.
