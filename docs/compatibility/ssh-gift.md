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
   [full DHT expiry check](dht-seed-lifetime.md) cannot fit into one lease.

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

The guests exposed eight KVM virtual CPUs on an AMD EPYC 9254, Debian 13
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

The first peer batch saw a qBittorrent shutdown failure, a WebUI timeout
and a missing TCP delivery. The completed single-client and private cases
above used the isolated resolver configuration. The observations do not
establish which environmental difference caused the earlier failures.
