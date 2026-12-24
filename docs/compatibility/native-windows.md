# Windows 11 file selection and appearance

On Windows x64, **Browse…** in the **Add transfer → Torrent file** form and Inspector opens the Windows file dialog. It selects one `.torrent` file with a drive-letter path and fills the existing field. In Add transfer, enter a peer and choose **Add to queue**. In Inspector, choose **Inspect metadata** or **Verify file**. Escape from the dialog keeps the current path. Manual path entry remains available on other platforms.

**Use system theme** follows the Windows app color mode. It is the initial choice for a new Windows preferences file, and Artery checks for a change once per second while it is selected. Existing Light and Dark preferences keep their explicit mode. An unavailable system value uses the dark palette. [Windows settings reference](https://learn.microsoft.com/en-us/windows/apps/develop/settings/settings-common)

## Compatibility boundary

Blood 0.0.22 resolved `blood pkg add ui.desktop --allow-ffi` to the expected release. Native linking then refused the dependency at `win/desktop_win.c` with `inline assembly keyword __asm__ is not allowed on MSVC x86 targets`. The Windows build uses the documented `GetOpenFileNameW` interface through a Blood extern service. The app waits for the queue worker to become idle before opening the dialog and restores the original working directory before resuming work. Failure to restore it closes the process with exit code `4`. Windows controls the dialog's folder history. [ADR 0023](../adr/0023-windows-desktop-integration.md)

## Verification

- Windows 11 Pro x64 build 26300 used Blood 0.0.22 (`#bf91a928`, store `#97d9c993`) and Windows SDK 10.0.26100.0. The development and release desktop builds produced COFF x86-64 executables. `llvm-readobj --coff-imports` confirmed the dialog, directory and registry imports.
- `blood build frames.main --dev -o frames.exe` and `./frames.exe` passed with synthetic data and offscreen rendering. Injected picker tests exercised keyboard selection and cancellation, Unicode, invalid paths and the wait for the worker. An isolated Blood probe successfully read the live app theme DWORD and verified the dialog buffer allocation and release without opening a dialog.
- Ubuntu x86-64 on WSL2 used Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`) and the existing isolated Linux UI toolchain. `blood pkg fetch --offline` verified 15 packages and `blood build desktop.main --dev` produced an x86-64 ELF executable. The five focused picker and appearance tests passed on both Windows and Linux. [Linux UI toolchain](linux-ui.md)

On Windows, `blood check`, `blood lint` and all 21 desktop tests passed. The workspace-wide `blood test --timeout 30` reported 134 passes and 79 `native test did not start` refusals in `packages/artery`. The loopback TCP test passed when rerun by itself with cohorting disabled.

A subsequent clean Windows checkout at bb86edc passed all 254 workspace tests with Blood 0.0.22. No tests were skipped or refused. The cause of the earlier launch refusals remains unknown.

The [private desktop probe](../adr/0028-windows-picker-probe.md) built with the production adapter on Windows 11 x64. A malformed request to `GetOpenFileNameW` returned `CDERR_STRUCTSIZE` (1). Controlled cancel and selection responses both restored the process working directory. The Unicode file path matched exactly. The probe restored its thread's desktop and closed the disposable desktop. The [Windows CI commands](../../.github/workflows/verify.yml) show how to build and run the probe in a fresh temporary directory.

Actual OS dialog interaction, changing the Windows theme during a running window, and screen-reader narration still require interactive verification.
