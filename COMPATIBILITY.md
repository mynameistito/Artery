# Compatibility

| Platform | Compiler | Engine and networking | Native UI | Packaging and tests |
| --- | --- | --- | --- | --- |
| Windows 11 Pro x64, Ryzen 7 7700 | 0.0.22 executed | TCP, uTP, IPv4/IPv6 discovery, HTTP and UDP trackers, SHA-1/256, local queue | D3D12 host, queue controls and offscreen readback. See [Windows picker evidence](docs/compatibility/native-windows.md) | 337 workspace tests and the private and tracked queue process fixtures passed for ADR 0041. Portable test package, no installer |
| Ubuntu 26.04 x64 under WSL2 | 0.0.22 executed with Clang 21.1.8 | TCP and uTP with Transmission, DHT, IPv6 tracking, local hybrid transfers | X11 and offscreen views verified with Mesa software Vulkan | Headless builds and [migration fixture](docs/compatibility/qbittorrent-migration.md). 337 workspace tests and the private and tracked queue process fixtures passed for ADR 0041 |
| [Debian 13 x64 on ssh.gift](docs/compatibility/ssh-gift.md) | 0.0.22 with Clang 19.1.7 | Loopback IPv4 and IPv6, TCP, uTP, dual DHT, tracker handoff | Untested on this guest | Blood tests and independent clients in isolated namespaces |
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

At `a5de879` the [Windows](https://github.com/mynameistito/Artery/actions/runs/51922139545/job/160531685981) and [Linux](https://github.com/mynameistito/Artery/actions/runs/51922142658/job/160531695056) hosted suites passed 394 tests each. The [clean rebuild jobs](https://github.com/mynameistito/Artery/actions/runs/51922142640) compiled and packaged twice per target using separate caches. Both unsigned archives for a given target matched. The Windows x64 archive had SHA-256 `eecb20e933f576edff951808a104b0228850b0bfaff109360a23fda63d690b76`. The Linux x64 headless archive had SHA-256 `d88999b2cf04ca7f531dbaaaa9c6cfa670c7a9f6873c55a407d83babb3df97af`. Cross-host comparison and signing remain open.

Windows 11 x64 at `36ddee0` passed `blood check`, `blood lint`, all 406 tests without a cached verdict and 256 parser cases. Eight development builds passed, as did the tracked and private queues, five public tracker registrations over four slots, rate changes, peer exchange, adaptive uploads, concurrent TCP and uTP, file progress, storage recovery, DHT publication, partial piece layers, metadata, search and offscreen UI checks. The desktop exercised upload limit editing, save and reopen at three sizes. See the [disposable Linux run log](docs/compatibility/ssh-gift.md) for the separate Linux results and interrupted batches.

Windows x64 at `f6735bf` passed check, lint and all 419 tests (306 executed,
113 cached, no skips or refusals), the 256-case parser run and four
development builds. The tracked and private queue fixtures, adaptive TCP,
simultaneous TCP and uTP, post-promotion packet loss, outbound binding,
dual-family DHT and queue publication passed. The same source tree on
Debian 13 executed all 419 tests and passed the five-minute DHT refresh,
copy and pause trial.

At `923d027`, Windows passed all 429 tests (283 executed and 146 cached),
check, lint, the 256-case parser run and six development builds. The
offscreen suite checked native transfer controls and the Pieces tab at
760 × 580, 1140 × 870 and 1520 × 1160. The RSS and Atom control fixture,
direct peer rotation, delayed peer exchange, queue restart with a native
magnet submission and the reduced-credit uTP relay passed.

At `f2ad557`, Windows 11 x64 passed check, lint, 492 tests (320 executed, 172 cached, no skips or refusals), 256 VM parser cases and seven development builds. The offscreen and accessibility checks passed. Separate processes verified private admission and withdrawal, three tracker formats, adaptive TCP, mixed TCP and uTP, IPv6 path probes, DHT, peer rotation, queued PEX, authenticated management, feed edits and search filters. Both allocation policies recovered 33,554,439 identical bytes after interruption.

At `ff72015`, Windows 11 x64 passed check, lint, 505 tests (318 executed and 187 cached, no skips or refusals), 256 VM parser cases and eight development builds. Independent processes exercised tracked and private queues, adaptive TCP with Fast negotiation, both storage recovery modes, authenticated management, the dual-stack DHT, peer rotation, peer exchange, IPv6 uTP, feed edits and search. The private daemon kept its tracker identity while handing off 540,013 verified bytes.

The [disposable Debian 13 runs](docs/compatibility/ssh-gift.md#observations-on-26-december-2026-utc) include 505 uncached tests and 256 VM parser cases at `ff72015` and separate client trials at `f2ad557`. The qBittorrent hybrid standalone upload timed out after the three live handoffs passed.

## Linux desktop

Follow the [native X11 build and verification guide](docs/compatibility/linux-ui.md). A headerless build can exit 2 at launch. The verified build uses system include paths in a private mount and a local Clang wrapper for the pinned UI library. On WSL2 the standalone desktop and the native frame checker compiled at 2aa62ec. Under Xvfb with Lavapipe the checker rendered distinct 1120×780 frames for all three views of a synthetic job. The loader could not open the hardware render nodes. Native Wayland and hardware acceleration remain unverified. Linux CI currently exercises headless tools.

## Storage and tracker checks

At `e1c5f82` Windows 11 x64 passed 865 tests (511 executed, 354 cached)
and Linux x64 ran all 865 from a fresh checkout. Neither reported failures,
skips or refusals. Both passed check, lint, 256 VM parser fuzz cases, HTTP
and UDP queue tracker sessions, bounded tracker shutdown and schedule
recovery. [The Linux record](docs/compatibility/ssh-gift.md#relocation-and-tracker-retries-on-26-december-2026-utc)
distinguishes the ext4 and tmpfs relocation runs. Windows refuses payload
relocation.

## Public seed limits and adaptive TCP

On 27 December 2026 UTC tree `5ad1902b8bd6d88363b20c4c47a724f13280a1c2`
passed 903 tests on Windows 11 x64 (560 executed, 343 cached) and
[Debian 13 x64](docs/compatibility/ssh-gift.md#sharing-and-queue-checks-on-27-december-2026-utc)
(903 executed). Both passed check, lint and 256 VM parser cases without
test failures, skips or refusals. The [capacity results](docs/protocol/adaptive-choking.md#sixteen-candidates)
cover sixteen interested peers on one job and admission across sixteen
jobs. [Independent receivers](docs/compatibility/adaptive-clients.md#independent-contention-result)
exercised five competing jobs on Linux. Later trials exercised
[eight](docs/compatibility/adaptive-clients.md#eight-qbittorrent-receivers)
and [sixteen](docs/compatibility/adaptive-clients.md#sixteen-qbittorrent-receivers)
qBittorrent jobs with four upload slots.

On 27 December 2026 UTC, shared Debian 13 x86-64 KVM guests ran the
following checks in isolated loopback namespaces. Each used Blood 0.0.22
(`bf91a928`, store `97d9c993`) with all 15 locked dependencies verified.

* Tree `32bba9c3954622a18d9f5e18d2c919297154cf12` passed the five- and
  sixteen-job tracker trials, authenticated management, tracked and
  private queue transfers, timer expiry, live share limits and tracker
  withdrawal. Windows 11 x64 ran the management, tracked and private
  queues, expiry, withdrawal and search fixtures on that tree.
* Tree `ff151bdd86751f3f640a2e44ef3d38ac21af73f7` passed Windows check,
  lint, 1,079 tests (1,032 executed, 47 cached) and 256 VM parser cases.
* Tree `b3212cc5998a6d8517b87f0e5145e122b1506631` added a tracker retry
  regression for guard and descriptor errors. Windows ran all ten focused
  tracker deadline and retry tests, package check and scoped lint.
  Linux ran all 1,080 tests, check, lint and 256 VM parser cases. The
  [private opentracker handoffs](docs/compatibility/external-tracker.md#opentracker-on-linux)
  passed over IPv4 HTTP and UDP. These suites reported no failures,
  skips or refusals.

## Queue and transfer verification on 27 December 2026

On tree `65e4df968ee5f112f656fc68ec0b1a68f14300b0`, Blood 0.0.22 passed check, lint with advice, all 1,300 tests and 256 VM parser cases on Windows x64 and isolated Debian 13 x86-64. Neither suite skipped or refused a test. The management fixture exercised approved multipart adds. Subsequent process runs covered stopped adds with per-file priorities and share limits, HTTP CONNECT without direct fallback, web seed filtering and [partial v2 proof recovery](docs/adr/0228-subdivide-rejected-hash-requests.md) on both platforms. The proof trials on Windows tree `635dd3ee` and Debian tree `7aec2663` recovered the exact metainfo from two peers and left no output for missing or corrupt proofs. Windows offscreen frames on `2228cbda` checked subscription rule editing and saving at 760 × 580.

At `78fd3c1`, Blood 0.0.22 passed check, lint with advice, 1,246 tests and 256 VM fuzz cases on Windows x64 and isolated Debian 13 x86-64. Linux reused six results. Neither suite skipped or refused any tests. The `utp-swarm` fixture on both platforms checked fresh magnet downloads, resume and queued uTP. Windows also passed the offscreen saved-search and accessibility checks.

At `18797d5`, the native peer editor showed all eight endpoints and all three review buttons at 760 × 580 and 1120 × 780 on Windows at 100% and 150%. The Linux management fixture on tree `a0d4323a136a2a43b82de53d907206b0a61dd536` exercised two approved hybrid downloads across WebUI and MCP. It checked the saved peers, pause state and redacted audit counts after adding a peer twice and refusing an unapproved one.

### Subscription controls, proxy failover and queue recovery

With Blood 0.0.22 on tree `5e231e39e9a94b3d3f6f15bd944033299302d330`, Windows x64 and isolated Debian 13 x86-64 passed check, lint with advice, all 1,219 tests (six cached on Linux) and 256 VM fuzz cases. Neither platform skipped or refused a test. A fresh guest ran the Linux process tests after the full suite reached its instance time budget during the build. On both systems, `management`, `feed-controls` and `feed-magnets` exercised subscription edits across restart, paused admission and explicit downloads. The Windows offscreen tests also checked feed controls and keyboard edits to categories and tags on two selected transfers.

The `utp-swarm` fixture compared 524,289 bytes downloaded from complementary partial seeds and verified a 262,145-byte repair on both platforms. The `peer-proxy` trials exercised magnet failover without a direct dial. On isolated Linux, qBittorrent-nox 5.1.4 restored two incomplete paused downloads in priority order. The migration checker preserved the order in the dry run and refused both while the queue lease was held.

### Sixteen-peer transfers and queue controls

At tree `ca5d6ae0f4b83ac272d0b7f9e29a1d6396a1d150`, Blood 0.0.22
with store `97d9c993` passed check, lint, 256 VM parser cases and 1,199
tests on Windows x64 and isolated Debian 13 x86-64 KVM. Linux reused six
cached results. Neither suite failed, skipped or refused a case.

Both platforms passed independent sixteen-peer download and resume, feed
magnet admission and mirror failover. Windows also passed the subscription
and batch-order frames and cross-volume NTFS copies. Linux finished the
queued mirror and packed-copy trials before the guest's time limit.
The management and tracked and private queue trials passed on Windows
and on a fresh Linux guest at tree `dcc93f2df92a8f952ac1f510e37a749b613271de`.

### Earlier transfer and storage checks

Blood 0.0.22 used store `97d9c993` on both platforms. Each run passed
`blood check`, `blood lint`, `blood test --timeout 30` and 256 VM cases of
`binary strings retain`. Neither run had failed, skipped or refused tests.

| Platform and Git tree | Tests | Independent processes |
| --- | --- | --- |
| Windows x64, `97ef26bfe2169f16c41f9c918e5bf91e71968b74` | 1,162 | NTFS move and reseed (530,009 bytes), mirror failover, IPv6 HTTP, category timers, seed time and tracker withdrawal |
| Isolated Debian 13 x86-64 KVM, `eb7966a9aa87dd8417403aea8dcf853532678344` | 1,158 executed and six cached | Packed cross-device copy and paged search |

Both platforms built the CLI, daemon, management and interop binaries and
passed `watch-config`, `request-window`, `partial-utp`, `management`,
`tracked-queue` and `private-queue`. The Windows run preceded the desktop
intake change. Five focused Windows tests and the desktop build and
offscreen frame check covered that change separately.

Additional loopback-only Linux runs used these Git trees.

- `65dd42708e9328ed246ebc9e664da322eab28d97` moved packed images across
  devices. The v1 image held 524,275 bytes. The v2-only and hybrid images
  held 524,288 bytes including 13 bytes of alignment or explicit padding.
  With MTU 1,280, dropping the trailing 16-byte IPv6 fragment on five
  transmissions produced zero reassemblies. A replacement uTP session
  completed the 700,013-byte transfer. The control reassembled on the
  first attempt. Both images passed independent recheck.
- `7bc6a32af58acb02970db42d26407998aefd8339` fetched v1, v2-only and
  hybrid images from nginx over TLS 1.3. Three HTTP 206 ranges per image
  covered all 540,013 bytes. Each image matched the source and passed
  recheck. A mismatched hostname failed before any HTTP request. See
  [the tracker trials](docs/compatibility/external-tracker.md#ipv6-and-https-handoff).
- `16da03e6c9d5c305ca4f424790b4a1a7448650e2` migrated qBittorrent
  5.1.4-dmo1 (libtorrent 2.0.12) backups in legacy and SQLite formats,
  including magnet-only imports and repeat runs. The weekend schedule
  started at 22:30 UTC and ended at 06:15 UTC with alternate rates of
  131,072 and 196,608 bytes/s. The driver checked the live source settings.
  Earlier legacy and SQLite trials on `41f000f5b3ee7534c52f3136130909af1cf3f1b5`
  and `700b9cc3a516f28b1dbf7f32df0314e1db5130d7` covered a 1.5 ratio,
  41-minute seeding and 17-minute inactivity limits, inheritance and
  preservation of a locally edited 2.0 ratio.

## Tooling

Blood 0.0.22 rejects a local slice passed directly into a returning service call on both x86-64 hosts. The [minimal example and workaround](docs/compatibility/service-view.md) use an owned operation name.

The parser owns its query string before splitting a borrowed slice. Tape properties take a leading seed. No compiler defect was established for those diagnostics. Check, lint, build, test, VM fuzz, bench and package fetch ran. The Windows CLI profiler reported wall time. First-party verify proved ownership and completion checks over 16 states and 128 transitions for two workers and two pieces. This bounded model uses the real claim and selection predicates and abstracts disk writes and failure handling. No standalone formatting command was established. [Offscreen checks](docs/desktop.md) cover keyboard navigation and effective scale factors through 200%. Screen-reader narration, physical monitor changes, long-run stability and large-queue interaction latency need further measurement.
