# Compatibility

| Platform | Compiler | Engine and networking | Native UI | Packaging and tests |
| --- | --- | --- | --- | --- |
| Windows 11 Pro x64, Ryzen 7 7700 | 0.0.22 executed | TCP and UDP tracker v4/v6, HTTP tracker, SHA-1/256, local queue | D3D12 host opened and closed, queue actions tested | Five development executables, 105 passing tests at f7eee21, no installer |
| Ubuntu 26.04 x64 under WSL2 | 0.0.22 executed with Clang 21.1.8 | TCP transfer with Transmission, local hybrid transfer, offset I/O | Headerless build exits 2, GPU unverified | Headless binaries, 105 passing tests at f7eee21 |
| macOS ARM64 | Release available | Unverified | Unverified | Unverified |
| Linux ARM64 | Release available | Unverified | Unverified | Unverified |
| Windows ARM64 | Experimental cross target | Unverified | Unverified | Unverified |

Scoped tasks, VM property tests, MemFs, temporary files, offset I/O, exclusive creation, sync and polling ran. A 4,294,967,301-byte boundary probe verified separate writes at zero and 4 GiB minus three bytes on both hosts. The Linux file used 12 KiB on disk. This does not measure sustained large-file throughput. The upstream C callback example passed on Windows. The CLI uses first-party directory handles and the UI uses Blood's native platform bindings.

## Linux desktop limitation

At 4279ebc with Blood 0.0.22, a checkout without Wayland, XCB and xkbcommon headers can compile desktop.main but running it reports an unavailable window host. The same host is selected by an app using ui.WindowHost. The [upstream Linux instructions](https://github.com/anomalyco/blood/blob/0d07ddcf89721ce27cff19f8a346029fc0f28937/pkg/ui/README.md) require Vulkan, wgpu-native v29 and development headers for the display and font stack. The documented BLOOD_CC wrapper with locally unpacked headers was refused by external package validation for fontconfig outside the package root. An isolated environment attempt also failed at launcher validation. Verify system-installed headers and a real GPU frame before declaring support. The Linux CI job targets headless tools.

## Tooling

The parser owns its query string before splitting a borrowed slice. Tape properties take a leading seed. No compiler defect was established for those diagnostics. Check, lint, build, test, VM fuzz, bench and package fetch ran. The Windows CLI profiler reported wall time. First-party verify proved ownership and completion checks over 16 states and 128 transitions for two workers and two pieces. This bounded model uses the real claim and selection predicates and abstracts disk writes and failure handling. No standalone formatting command was established. UI accessibility, high DPI, long-run stability and large-queue response time are unmeasured.
