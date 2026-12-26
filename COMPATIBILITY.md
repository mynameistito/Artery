# Compatibility

| Platform | Compiler | Engine and networking | Native UI | Packaging and tests |
| --- | --- | --- | --- | --- |
| Windows 11 Pro x64, Ryzen 7 7700 | 0.0.22 executed | TCP, uTP, IPv4/IPv6 discovery, HTTP and UDP trackers, SHA-1/256, local queue | D3D12 host, queue controls and offscreen readback. See [Windows picker evidence](docs/compatibility/native-windows.md) | 337 workspace tests and the private and tracked queue process fixtures passed for ADR 0041. Portable test package, no installer |
| Ubuntu 26.04 x64 under WSL2 | 0.0.22 executed with Clang 21.1.8 | TCP and uTP with Transmission, DHT, IPv6 tracking, local hybrid transfers | X11 and offscreen views verified with Mesa software Vulkan | Headless builds and [migration fixture](docs/compatibility/qbittorrent-migration.md). 337 workspace tests and the private and tracked queue process fixtures passed for ADR 0041 |
| macOS ARM64 | Release available | Unverified | Unverified | Unverified |
| [Linux ARM64](docs/compatibility/linux-arm64.md) | 0.0.22 compiled on x86-64 and under QEMU | Emulated TCP CLI transfers and queued hybrid download | Cross-build blocked on a header | 14 focused native tests passed under QEMU. Full suite timed out after 900 seconds. No hardware or installer verification |
| Windows ARM64 | Experimental cross target | Unverified | Unverified | Unverified |

Scoped tasks, VM property tests, MemFs, temporary files, offset I/O, exclusive creation, sync and polling ran. A 4,294,967,301-byte boundary probe verified separate writes at zero and 4 GiB minus three bytes on both hosts. The Linux file used 12 KiB on disk. This does not measure sustained large-file throughput. The upstream C callback example passed on Windows. [Dual-stack multicast discovery](docs/protocol/discovery.md) passed in an isolated Linux namespace. The native Winsock membership adapter builds on Windows x64 and still needs live delivery tests. The CLI uses first-party directory handles and the UI uses Blood's native platform bindings.

[Continued queue seeding](docs/protocol/queue-trackers.md) passed the HTTP loopback process fixture on Windows x64 and Linux x64 under WSL2. Public tracker deployments and continued HTTPS announces remain unverified.

At `b7731c1` both x64 platforms passed 299 workspace tests and 256 VM parser cases. The Windows run built seven development executables, exercised the hidden picker, and passed the independent process suite. The WSL2 run passed the Linux process suite including isolated IPv4 and IPv6 multicast. The Linux source scan covered 409 tracked files.

The dedicated private daemon listener in `13618c1` passed 337 workspace tests with zero skips or refusals on Windows 11 x64 and Ubuntu x64 under WSL2. Both platforms passed 256 VM parser cases and the independent-process `tracked-queue` and `private-queue` fixtures. The tracked fixture checks the 540,013-byte transfer, pause, cold restart and revocation of an established peer. Linux used a loopback-only network namespace. [Private daemon verification](docs/protocol/private-queue.md#dedicated-private-seed).

At `b3cda95`, Windows 11 x64 and isolated Ubuntu 26.04.1 x64 under WSL2 passed all 339 tests, with zero skips or refusals. Separate CLI, daemon and management processes passed `tracked-queue-scale`, `management`, `tracked-queue` and `private-queue` on both. The fifth public seed registered after a slot opened and each of the five served its complete 540,013-byte payload. The management fixture verified a 1,048,595-byte payload across API clients.

The WSL2 run at `f01c818` passed 343 tests, all four focused fast-resume cases and 256 parser fuzz cases. RSS and Atom each recovered a matching 540,013-byte download with the exclusion rule active. Xvfb and Lavapipe rendered four distinct 1120 × 780 frames and verified the focused removal controls at 760 × 580. At `2931279`, Windows passed 345 tests, 256 parser fuzz cases and the same native frame checks. Its PEX fixture completed while a stalled handshake was still open, and a separate resumed transfer matched 1,340,271 bytes.

At `6ead496` both x64 platforms passed 348 tests and 256 parser fuzz cases. Two independent routed-magnet runs per platform checked the BEP 32 routing fields over IPv4 and IPv6. Each recovered 262,144 verified bytes and completed an 870,015-byte hybrid payload.

For PR #1 at `3e46792`, [hosted Windows and Linux verification](https://github.com/mynameistito/Artery/actions/runs/51917851883) passed. Both operating systems ran the private and tracked queue fixtures and compared the 70,007-byte v2 and 180,003-byte hybrid downloads. Only the hybrid was published after the adaptive listener restarted. The Windows job executed all 377 tests without a cached verdict. On local Windows 11 x64, 375 tests ran and two were cached. The native frame checks passed at three scales.

The [hosted package matrix](https://github.com/mynameistito/Artery/actions/runs/51917851913) passed on Windows Server 2022 and Ubuntu 24.04. Each job verified 15 dependencies, ran 11 distribution tests and staged its compiled binaries twice. Each pair of unsigned archives matched by SHA-256 and passed extraction checks. This run used one compilation per platform. For separate clean builds see the [local Windows](docs/compatibility/windows-package.md) and [local Linux](docs/compatibility/linux-package.md) reports.

## Linux desktop

Follow the [native X11 build and verification guide](docs/compatibility/linux-ui.md). A headerless build can exit 2 at launch. The verified build uses system include paths in a private mount and a local Clang wrapper for the pinned UI library. On WSL2 the standalone desktop and the native frame checker compiled at 2aa62ec. Under Xvfb with Lavapipe the checker rendered distinct 1120×780 frames for all three views of a synthetic job. The loader could not open the hardware render nodes. Native Wayland and hardware acceleration remain unverified. Linux CI currently exercises headless tools.

## Tooling

Blood 0.0.22 rejects a local slice passed directly into a returning service call on both x86-64 hosts. The [minimal example and workaround](docs/compatibility/service-view.md) use an owned operation name.

The parser owns its query string before splitting a borrowed slice. Tape properties take a leading seed. No compiler defect was established for those diagnostics. Check, lint, build, test, VM fuzz, bench and package fetch ran. The Windows CLI profiler reported wall time. First-party verify proved ownership and completion checks over 16 states and 128 transitions for two workers and two pieces. This bounded model uses the real claim and selection predicates and abstracts disk writes and failure handling. No standalone formatting command was established. UI accessibility, high DPI, long-run stability and large-queue response time are unmeasured.
