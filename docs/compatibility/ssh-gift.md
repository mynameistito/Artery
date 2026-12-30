# Disposable Linux verification

These are controlled compatibility tests. The virtual CPUs share a host.
Elapsed time includes scheduler contention and is unsuitable for comparing
dedicated machines.

## Reproduce a batch

1. Request a fresh standard Linux guest on [ssh.gift](https://ssh.gift/).
   Use an authenticated host key and disable agent, port and credential
   forwarding. Keep the same SSH connection open for the job and stream its
   output to a log outside the guest. The guests used here last at most 900
   seconds and can disappear earlier. Budget 720 seconds for work, including
   setup. Record completed commands separately from the SSH exit status.
2. Check the architecture with `uname -m`, the distribution, `lscpu`,
   `free -m`, `df -h /`, cgroup limits where present, and the ability to create
   private network, mount and PID namespaces. In a test namespace bring up
   only `lo`. Require one interface and empty IPv4 and IPv6 main route tables.
   Stop before starting any fixture if isolation fails.
3. On Debian 13 amd64 install Git, Clang 19, libLLVM 19, libc6-dev, LLD 19,
   iproute2, ca-certificates and util-linux from signed repositories. Check
   the [Blood 0.0.22 archive](../UPSTREAM.md) with SHA-256 before extracting
   it. Use `BLOOD_STD_STORE` pointing at the extracted `std-store`,
   `BLOOD_CC=/usr/bin/clang-19`, and
   `BLOOD_LIBLLVM=/usr/lib/x86_64-linux-gnu/libLLVM.so.19.1`.
   Disable automatic toolchain selection and the compiler daemon with
   `BLOOD_TOOLCHAIN_AUTO=0` and `BLOOD_DAEMON=0`. Require compiler
   `#22a8a91f` and store `#97d9c993`.
4. Fetch the exact public revision over anonymous HTTPS and check
   `git rev-parse HEAD`. For local changes, start at the verified public
   base, review the changed paths and transfer only the relevant patch.
   Verify its SHA-256, apply it with `git apply --index`, then compare
   `git write-tree` with the intended local tree. Exclude credentials,
   unrelated files, package caches, user profiles and the local Git directory.
5. Use a dedicated home, temporary folder and XDG config, data, runtime,
   cache and state directories owned by the unprivileged test account.
   Verify `package.lock` before and after `blood pkg fetch`. The December
   runs resolved 15 locked dependencies. Set `BLOOD_OFFLINE=1` and use
   separate loopback-only namespaces for each process group. Drop privileges
   and supplementary groups with `setpriv` before compiling or running the
   programs. Keep compiler calls serial in each checkout.
6. Split checks and builds into separate jobs if needed. Run `blood check`,
   `blood lint`, `blood test --timeout 30` and
   `blood test -k "binary strings retain" --engine vm --fuzz 256`.
   Build the needed programs from the [README](../../README.md) and the
   [benchmark guide](../../benchmarks/README.md). For the process fixtures
   use `blood build ENTRY.main --dev -o OUTPUT` with absolute output paths.
   Clear compiler-specific thread overrides before running process tests.
7. Keep the command status, revision or tree hash, fixture rows, file digests
   and failure logs. A guest disconnect, a timeout or a missing verdict leaves
   the affected check incomplete. Repeat that check on a fresh guest. The
   [full DHT expiry check](dht-seed-lifetime.md) exceeds a single lease in
   real time. The [simulated clock run](dht-seed-lifetime.md#full-expiry-under-a-simulated-clock)
   covers the same sequence with a different timing model.

## Independent peers

Use the [private and public peer recipes](../../benchmarks/README.md#independent-queue-seeding)
with a new namespace for each mode. The local table directs the two
documentation addresses back to loopback. Keep the main tables empty.
Bind private copies of `/etc/hosts`, `/etc/nsswitch.conf` and
`/etc/resolv.conf` inside the mount namespace. Map localhost and the guest
hostname to loopback, use `hosts: files` and a loopback-only resolver.
Run the Blood benchmark as PID 1. It creates independent disposable profiles.

The Debian guest used the signed Ubuntu 26.04 amd64 archive for peer
packages. Use an isolated APT list and package cache with the Ubuntu archive
keyring. Download the pinned builds and dependencies, check their hashes
and extract to a separate directory. Retain Debian's libc6 and
libglib2.0-0t64. Set `LD_LIBRARY_PATH` to the extracted architecture-specific
library and libproxy directories and `QT_PLUGIN_PATH` to the Qt 6 plugins
directory for the peer run. Do not replace the system's libraries.

| Package | SHA-256 of the downloaded Debian package |
| --- | --- |
| qbittorrent-nox 5.1.4-dmo1 | `2fabda27ab42ad61c8064c923c59d702a4178165973e384a789ffe59ea0a8541` |
| libtorrent-rasterbar2.0t64 2.0.12-1 | `652765efc969fa318189e5b1f95ad3ba9eeb64d0e633e9c0faa7e35650cddf21` |
| transmission-cli 4.1.1+dfsg-1ubuntu1 | `a357edf04c77cf828fbb6dda20d44f22ac9602d806e5a4b68f62c3f1d8ad2682` |

## Observations on 26 December 2026 UTC

Most guests exposed eight KVM virtual CPUs on an AMD EPYC 9254, Debian 13
amd64, Linux `6.12.96+deb13-amd64` and Clang 19.1.7. The 8 GiB guests
reported 7,946 MiB of RAM and a 5.9 GiB root filesystem. The 10 and
12 GiB guests reported 9,950 and 11,966 MiB of RAM with 7.3 and 8.8 GiB
root filesystems respectively. The 16 GiB
independent-client guest reported 15,998 MiB and a 12 GiB root filesystem.

| Source | Completed checks | Other outcomes in the same batch |
| --- | --- | --- |
| `a5de879` | Check, lint, 394 tests executed, 256 parser cases | SSH exit 0 |
| Git tree `1c98e55b524ca07c6cd031d5468babc7288c78a3` | Check, lint, 403 tests executed, 256 parser cases and 520 tracked files scanned | SSH exit 0 for the suite. A separate queue-sharing and peer batch failed. |
| `36ddee0` | Search, queue sharing, four matching 710,019-byte copies and DHT seed discovery | Disconnected during the timed refresh |
| `3bd5895` | Four public uTP transfers, two adaptive TCP transfers and all 13 private cases | The five-client experiment observed progress from only four receivers, so the overall job exited 1 |
| `311dc6a` | Dual DHT restart, both family transfers and the stricter simultaneous TCP and uTP checks | Disconnected during the timed refresh |
| `f6735bf` | Check, lint, 419 tests executed, 256 parser cases, 529 tracked files scanned, [DHT refresh and pause](dht-seed-lifetime.md#revised-refresh-and-pause-checks) | SSH exit 0 on the 10 GiB guest |
| `f6735bf` | Tracked and private queues, adaptive TCP, five public seed registrations across four slots, simulated uTP path reduction | Five independent receivers exceeded the original combined setup and transfer deadline |
| `095e0b9` | RSS and Atom lifecycle and payload checks, reduced receive credit and [live IPv4 MTU reduction](../protocol/utp-flow.md#native-linux-mtu-reduction) | SSH exit 0 on the 8 GiB guest |
| Git tree `d8ef0cfe4498dc76dde02e8d70b09be1832f82bd` | Nine focused tests, [independent five-client contention](adaptive-clients.md#independent-contention-result) and the separate qBittorrent case | The separate Transmission case failed at daemon shutdown on the 12 GiB guest |
| Git tree `9964b4b162735b5f1e4aafa506f95523933fe895` | Public PEX rotation, delayed dispatch, queue recovery and live v1 private handoff | The v2 receiver announced the piece-aligned length and the tracker rejected it |
| Git tree `2609bb7fd2fdee763bfe1e895954597751b57349` | Six private tracker tests, [live v1, v2 and hybrid handoffs](private-handoff.md), standalone adaptive TCP with qBittorrent and Transmission | SSH exit 0 on the 10 GiB guest |
| `6c5ad5b` | Check, lint, 445 uncached tests, 256 parser cases and 543 tracked files scanned. Dual DHT, PEX, peer pools, tracked and private queues and adaptive TCP passed. | The ordinary storage test expected a supported checkpoint on tmpfs. It stopped on refusal. |
| `562155b` | On tmpfs, `queue-storage-rehash` verified refusal and recovered all 33,554,439 bytes. Management verified 1,048,595 bytes. The reduced-credit uTP trial passed. | SSH exit 0 |
| `8e98192` | `queue-storage` passed on an ext4 image inside a loopback-only User-Mode Linux 6.12.113 guest. | The reserve variant timed out. The nested guest supplied filesystem semantics only. |
| `c90f065` | TCP and uTP startup, established connection loss and recovery, tracked and private queues and the rehash fallback passed. | The management fixture still expected the old set of default limits. |
| `de41d96` | [Live Transmission 4.1.1 handoff](private-handoff.md), cold transfers and live qBittorrent v1 handoff passed. | qBittorrent v2 announced the rounded block count and the original fixture rejected it. |
| `4b0525c` | Check, lint and 256 parser cases | The watchdog interrupted the full test suite. |
| `795692f` | A fresh suite passed all 478 tests with no cache hits, skips or refusals. The reviewed input scan covered 558 files and checked the Artery manifest hash. Separate IPv6 uTP relay and direct interface trials passed. | The suite and scan exited 0. A separate TCP address restoration timed out. A nested ext4 reserve run after restart timed out at 73 of 129 verified pieces. |
| `e81fa7d` | A second guest fetched the signed peer packages after the first failed to resolve the package list. | qBittorrent's WebUI timed out. The Transmission receiver completed but the final daemon stop was absent from the tracker report. |
| `65c5448` | Management remained authenticated during IPv4 address loss. TCP startup, outage and established traffic passed. | The IPv6 silence or port-release check failed. A separate uTP receiver verified all three pieces but did not report completion before timeout. |
| `f2ad557` | IPv6 sharing recovery, uTP startup and established connection recovery, mixed sharing, management, RSS, Atom and search passed together with SSH exit 0. A separate client run passed 12 transfers, including qBittorrent v1, v2 and hybrid handoffs and the Transmission download and daemon upload. | The standalone hybrid upload to qBittorrent timed out. The remaining standalone cases did not run. |
| `6704f69` | An ext4 guest with 1,536 MiB and two Blood threads passed `queue-storage-reserve` and recovered 33,554,439 matching bytes. Another guest passed IPv6 stream revocation, restoration and shutdown during address loss, five migration tests, nine queued uTP tests, three interface loss tests and the migration build. | Both SSH sessions exited 0. The ext4 result verifies recovery on a mounted image, without simulating a power cut. |
| `ff72015` | All 505 tests ran uncached with no failures, skips or refusals. The input scan passed for 565 tracked files. A second guest with four online CPUs, 6,938 MiB of RAM and a 5.1 GiB root filesystem passed check, lint and 256 VM parser cases. Both sessions exited 0. | Two other sessions lost the SSH connection while building the process fixtures. A private-client build exceeded the session budget. None of these three attempts produced a passing client result. |

The first peer batch saw a qBittorrent shutdown failure, a WebUI timeout
and a missing TCP delivery. The completed single-client and private cases
above used the isolated resolver configuration. The observations do not
establish which environmental difference caused the earlier failures.

## Queue and management checks on 26 December 2026 UTC

These batches used the pinned Blood 0.0.22 x86-64 toolchain, Debian 13
and a namespace with loopback as its only network interface. Each row
identifies the source under test. The guests did not share build output.

| Revision | Completed checks | Limits and failures |
| --- | --- | --- |
| `243b392` | All 708 tests executed uncached, with no failures, skips or refusals. Check, lint, the 693-file input scan and 256 VM parser cases passed. A separate [two-boot service test](../cli.md#install-a-linux-user-service) used User-Mode Linux. | The service test covered a lingering user account. |
| `eb82a95` | Two [migration trials](qbittorrent-migration.md#first-and-last-piece-priority) with qBittorrent 5.1.4 verified legacy and SQLite backups and the user's local priority change. | An earlier guest at `25fb0ad` lost its WebUI connection. |
| `b122cf3` | Both 32-endpoint PEX variants, three endgame runs, three private queue runs and the first tracked queue run passed. | The next two tracked runs missed the five-second shutdown deadline during private seed handoff. One still had a stop marker. The other had a stopped event and no marker, with the child still running. |
| Tree `9353a92b4e9355c84844b14ddf7089d4ca575636` | Both 32-endpoint variants, all three private queues and the last of three tracked queue runs passed. | The first two tracked runs missed timing checks. Progress samples had gaps of 29.10 s and 8.82 s. These gaps do not identify the cause. |
| `7946c52` | All 17 focused tests, the tracked queue, private queue, sharing and both [choked peer replacements](../protocol/peer-pool.md#rotation-and-shutdown-checks) passed. The private daemon uploaded 540,013 byte-checked bytes, rejected early peers and revoked access after a refresh failure and file replacement. | With three incomplete handshakes, cooperative stops took 435 ms and 996 ms. Separate Windows x64 trials took 460 ms and 521 ms. |
| `fb80d0a` | All 20 focused tests, independent management and file-edge trials passed. TCP and uTP each transferred 1,048,595 bytes and exposed positive download rates. | The schedule trial failed. The second observation saw the entire download and all four uploads complete. Progress samples around the boundary were 23 seconds apart. The earlier setup attempts lost their guest or received no shell. |
| `30b5122` | All 13 focused tests, management, private and tracked queues and the UTC schedule passed. TCP reported 16,334 B/s and then zero before the first verified piece. All 32,768 bytes matched. The final schedule observation came 14,776 ms after the boundary. | These are samples on a shared guest. They cannot establish sustained throughput. |
| `a2375c7` | All 751 tests executed without skips, refusals or failures. Check, lint, 256 VM parser fuzz cases and the reviewed-input scan passed. The process run passed the 32-peer PEX queue, TCP and uTP sharing, private queue and UTC schedule. A fresh guest passed management, tracked queue and queued replacement after 60,038 ms. | The first process guest missed the five-second exit deadline in management and tracked queue. Its independent clock sample gaps were 54.88 s and 5.62 s. The 720-second watchdog then interrupted the ninth-peer test. These observations do not rule out a blocked handshake. |
| `d1625c4` | All 71 selected uTP tests, flow control, metadata, sharing and three new-port reconnects passed. Each transfer matched 700,013 source bytes. | The relay discarded whole datagrams. See [the scope of the path simulation](../protocol/utp-flow.md#reconnect-after-a-path-failure). |
| `80c01ee` | The stricter uTP relay passed three runs. The v2 proof churn, feed controls, private and tracked queues and management passed in independent processes. A paused WebUI add survived deletion of its status record. Both RSS and Atom stayed quiet until resume, then verified 540,013 bytes each. | Management here did not yet force a silent outgoing greeting. |
| `b9f6d4a` | All seven selected cancellation tests passed. Management left the approved peer silent after receiving its 68-byte greeting. The daemon consumed the stop marker and exited within five seconds in both runs. The tracked queue, private queue, 32-peer PEX and SOCKS5 fixtures also passed. | The earlier Windows daemon at `80c01ee` exceeded the same exit deadline. The new guard covers payload connections. A slow tracker request has its own timeout. |
| `05a5fa3` | Fresh Linux builds passed check, lint, all 774 tests with no skips or refusals, 256 VM parser cases and the input inventory scan. Separate processes passed metadata remapping on TCP and uTP, adaptive metadata, uTP magnets, new-port reconnects, proof churn, partial piece layers, mixed sharing and the bandwidth schedule. | An earlier remapping probe expected EOF before the final not-interested message and failed on Windows and Linux. The corrected fixture checks that message first. |
| `6ab0aef` | All 54 tracker and 56 private tests passed. Fresh builds passed the tracked and private queue fixtures and [three shutdown cases](../protocol/queue-trackers.md). Both [adaptive TCP receivers](adaptive-clients.md#fast-negotiation-by-receiver) negotiated Fast and received matching files. | The two external clients ran separately in a fresh loopback namespace. Shutdown measurements cover the synthetic trackers only. |
| `720606d` | All 25 bandwidth and nine upload cache tests passed. [Cache trials](../adr/0136-upload-read-cache.md), adaptive choking, sharing and queue bandwidth passed between processes. | The cache trials use a synthetic adopted payload. They measure settled bytes and distinguish cached and current reads. |
| `1d61c0f` | Seven desktop schedule tests passed. The accessibility and offscreen checks passed. An X11 window opened, resized to 760 × 580 and closed cleanly. | Xvfb and llvmpipe exercised software rendering. Hardware and assistive technology checks remain open. |
| `e910291` | All 41 rate tests passed. CLI, authenticated RPC, MCP and WebUI agreed on the saved mode across a restart. Three authorized writes appeared in the speed mode audit. Schedule recovery, both cache trials, adaptive choking, sharing and bandwidth passed. | An earlier run at tree `f376456` failed the no-sleep assertion for a stopped upload. `eb96e12` moved the stop check before the wait and covered the case with available credit. |
| `9543a99` | Nine selected tests, schedule recovery, tracker shutdown, tracked and private queues and the five-job tracker trial passed. The tracked download entered retry after 710 ms with no payload requests. Repair restored all six bytes on revision 1. | A second peer requested data during the stalled greeting. This run does not cover a single silent peer. |
| `0227cf6` | Two fresh [IPv4 DHT receiver trials](dht-external.md#ipv4-receiver-with-the-default-connection-setting) each matched 8,388,621 bytes with qBittorrent-nox 5.1.4. Passive captures linked the announced peer and the receiver's TCP connection. | The first launch failed the PID 1 check before network activity. The capture and benchmark then used separate PID namespaces inside the same loopback-only network. |
| `b633dcd` | Ten DHT receiver tests and ten tracker wait tests passed. Both schedule trials, tracker shutdown, tracked and private queues and five-job saturation passed. The lone greeting and stalled renewal entered retry after 515 ms and 525 ms. Each recovered all six bytes on revision 1. | The fixture checked the time from schedule damage. The stricter interval and expiry checks were added at `07c89b7`. |

The failed batches exited nonzero. A passing rerun does not change
those outcomes. Queue shutdown and rate limits retained their original
deadlines and byte bounds.

## Relocation and tracker retries on 26 December 2026 UTC

A disposable x86-64 guest ran the relocation fixture on an ext4 volume
under User-Mode Linux 6.12.113. Git tree `73279ef` passed the collision
and live-queue refusals, same-inode move, repeated command, cold restart,
recheck and byte comparison after reseeding. Removing the job retained the
530,009-byte charge. A one-byte job could proceed only after the storage
budget increased to 530,010 bytes.

Tree `28d8bb0` (commit `e1c5f82`) includes the later interrupted-recheck
and UDP retry fixes. The fresh Linux 6.12.96 x86-64 run executed and passed
all 865 tests with no skips or refusals, check, lint, 256 VM fuzz cases
and builds of the CLI, daemon and interop driver. Relocation ran on tmpfs
in this batch. Tracked, private and five-job tracked queues passed. A
second guest checked HTTP tiers, recovery and abort, a delayed UDP reply
across a real retry, both queue tracker transports, shutdown, schedule
recovery and sharing. Each process trial used only loopback. These runs
do not establish power-loss safety or coverage of XFS and Btrfs.

## Sharing and queue checks on 27 December 2026 UTC

On tree `d3e15d90415724e5cb65687e272d54397a449312` (`b529a7b`),
a fresh Debian 13 x86-64 guest passed 900 tests, check, lint, 256 VM
parser cases and development builds of the CLI, daemon and interop
driver. Separate processes verified the public ratio cap across restart,
tracker withdrawal and resumption, and the TCP and uTP read caches.
Partial upload, adaptive choking, dual-stack DHT, DHT queue seeds and
relocation of a 530,009-byte payload also passed.

Tree `5ad1902b8bd6d88363b20c4c47a724f13280a1c2` passed all 903 tests
on a fresh guest with no skips or refusals. Check, lint, 256 VM parser
cases, the same three builds and the 802-file inventory scan passed.
See the [sixteen-candidate measurements](../protocol/adaptive-choking.md#sixteen-candidates)
and [independent client trials](adaptive-clients.md#independent-contention-result)
for separate runs and the source trees used.

## Shutdown during the last tracker reply on 27 December 2026 UTC

A private v2 download from qBittorrent 5.1.4 on tree `5ad1902` matched
the source and passed recheck. After shutdown the queue still reported
a download in progress. A six-byte loopback case reproduced this on
Windows with two verified pieces. The [shutdown change](../adr/0134-bound-queue-tracker-shutdown.md#completion-during-shutdown)
checks the payload and current command before recording completion.

On tree `02760555e9a588871b9e2687195dde0a2bd3ea31`,
`performance private-daemon BT DAEMON INTEROP QBIT TRANSMISSION RECEIVER`
ran once for each of `qbittorrent-v2`, `transmission-v1`,
`qbittorrent-hybrid` and `qbittorrent-v1`.
Artery first fetched the image, stopped and then seeded it from a new
daemon session. Each leg matched all 1,680,021 bytes with SHA-256
`531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`
and passed recheck. The tracker and queue agreed on the upload count,
which exceeded the image length by 7,531 bytes for the v2 trial.

| Client | Format | Bytes charged on daemon upload |
| --- | --- | ---: |
| qBittorrent 5.1.4 | v2 | 1,687,552 |
| qBittorrent 5.1.4 | hybrid | 1,680,021 |
| qBittorrent 5.1.4 | v1 | 1,680,021 |
| Transmission 4.1.1 | v1 | 1,680,021 |

Both HTTP and private completion fixtures passed twice. The UDP
control passed once. These external client runs use cold registration.
The independent Artery fixture exercises the live handoff separately.

Tree `581f8ef36c2b1d7a7e3482d5e497d5065a990471` (`eedbdd7`)
adds a silent tracker and checks cancellation just before export.
On a fresh guest all 906 tests ran and passed with no skips or refusals.
Check, lint, 256 parser VM cases, the CLI, daemon and interop builds,
`private-queue`, `tracker-shutdown`, `tracked-queue` and the HTTP and
UDP queue tracker fixtures passed. The private daemon handed off its
registered peer identity and served 540,013 verified bytes. Windows
x64 also passed the same gates with 540 tests executed and 366 cached.

Both Linux guests used Debian 13 x86-64, kernel 6.12.96+deb13-amd64,
eight virtual CPUs on a shared AMD EPYC 9254 host, 12 GB requested RAM
and the pinned Blood 0.0.22 toolchain. All peer and tracker activity
stayed inside a disposable loopback namespace.

## Rate limits and uTP on 27 December 2026 UTC

Tree `6606d501deb260b1a85a3d717f208799dbbcf203` (`60901ed`) passed all
915 Linux tests without skips or refusals. Check, lint, 256 parser VM
cases, CLI, daemon, management and interop builds passed. Independent
processes passed `management`, `adaptive-choking`, `queue-sharing`,
`private-queue`, `share-limit`, `share-tracker` and `tracked-queue-scale`.
Windows x64 passed the same gates on the same code before documentation
edits, with 547 tests executed and 368 cached.

Tree `fd9e46b03f1cb74ed14f9c6b41819390927f0d25` (`ca9875a`) passed
six focused tests and the normal three-format `utp-flow` fixture on
Windows and Linux. The first Linux guest lacked netfilter modules for
the additional loss trial. In a fresh KVM guest we verified the matching
Debian kernel package against its signed archive metadata and loaded
its stock modules in the guest. With nftables 1.1.3 and tcpdump 4.99.5,
[two independent v1 transfers](../protocol/utp-flow.md#loss-of-one-ipv4-fragment)
each recovered from one lost tail fragment. Capture and trace SHA-256
digests matched after retrieval.

Both batches used Blood 0.0.22 and Debian 13 x86-64 with kernel
6.12.96+deb13-amd64, eight shared AMD EPYC 9254 virtual CPUs and a
loopback-only namespace. The suite used 12 GB requested RAM and the
fragment trials used 8 GB.
