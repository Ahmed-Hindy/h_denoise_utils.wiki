# Troubleshooting

## Bundled Denoiser Not Found

- Reinstall or rebuild the OptiX package so the bundled runtime folders are
  present.
- For development runs, set `HDU_DENOISER_EXE` to a compatible `Denoiser.exe`.
- If you selected a specific runtime, confirm the matching folder exists under
  the bundled vendor directory.

## Unsupported OptiX Runtime

- Valid `HDU_OPTIX_VERSION` values are `8.1`, `9.0`, and `9.1`.
- The GUI defaults to OptiX 9.0.
- If OptiX 9.1 fails during initialization, update the NVIDIA driver or choose
  OptiX 9.0/8.1 for compatibility.

## No EXR AOVs Detected

- Confirm the input path points to an EXR file or a folder containing EXRs.
- Try a known-good multipart EXR file first.
- Confirm the EXR contains named parts/channels matching the expected beauty,
  albedo, normal, or AOV names.

## AOV Scan Timeout

- Large folders can be slow. Try a single EXR file first.
- Reduce the folder size or test with a representative frame.
- If needed, adjust the timeout in `ui/aov_scan_manager.py`.

## Outputs Are Skipped

- If outputs already exist and Replace Existing is off, files are skipped.
- Enable Replace Existing or change the output prefix.

## Legacy Houdini/OIDN Options Fail

The bundled OptiX branch intentionally rejects Houdini-only settings such as
OIDN backend selection, temporal denoising, SideFX JSON options, SideFX EXR
mode, motion-vector settings, and custom `idenoise` paths. Use the
Houdini-linked package when you need those features.

## UI Starts But Logs Are Empty

- The UI log handler only captures logs sent through `_log`.
- Ensure worker logs emit `log_message`.
