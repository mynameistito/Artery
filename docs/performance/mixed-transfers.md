# Mixed TCP transfers on Linux

Each sample runs one public v1 download and one public v1 upload through a single Artery daemon or qBittorrent-nox session. The same reference Artery daemon starts with the download payload and an empty queue job for the upload payload. Each torrent has one explicit IPv4 TCP peer on loopback. There are no trackers, DHT, PEX or local discovery. The reference daemon caps its download and upload at 2 MiB/s per direction so the run can observe overlapping progress with bounded payloads.

Build the three native binaries using the [benchmark build commands](../../benchmarks/README.md). Set `qbit` to the absolute path to qBittorrent-nox 5.1.4. Use the libtorrent 2.0.12 runtime described in the [WSL2 environment](wsl2-x86_64.md). If using extracted packages, set `LD_LIBRARY_PATH` and `QT_PLUGIN_PATH` as for the single-direction harness.

```sh
set -o pipefail
cpus=12,14  # Substitute two allowed logical CPUs on separate physical cores.
TMPDIR=/dev/shm taskset -c "$cpus" timeout -k 5 260s \
  unshare --user --map-root-user --mount --net --pid --fork --mount-proc --kill-child \
  bash -euc 'umask 077; mount -t tmpfs -o size=128m,mode=1777 tmpfs /dev/shm
    ip link set lo up; exec "$@"' bash \
  "$out/performance" mixed "$out/bt" "$out/arteryd" "$qbit" 3 \
  | tee "$out/mixed.csv"
```

The runner accepts one to five samples per client and alternates which client goes first. It checks namespace isolation and requires `/dev/shm` to be tmpfs. The mount namespace discards the private tmpfs on exit. Each client process receives a fresh HOME and XDG configuration, data, cache and runtime paths. The payloads are distinct deterministic 8,388,621-byte files, written before the samples. Seeds are checked before timing and each destination starts empty. This is a warmed tmpfs workload. Kernel caches are left in their normal state.

The qBittorrent session settles for two seconds after both torrents are loaded. The clock starts just before the reference receiver is resumed, followed immediately by the timed client's download activation. The clock records completion of each direction separately. On a 50 ms polling loop the reference queue reports upload completion, and the timed client reports download completion through its queue or WebUI. The runner requires two observations in which both jobs are partially complete and both byte counts increase between observations. After timing, both destination images must match every source byte. Missing evidence of joint partial progress, timeouts, shutdown failures and byte mismatches fail the run.

The `fixture` rows give the v1 info hash, SHA-256 and byte count in upload then download order. Each `mixed` row contains sample, timed client, verified bytes per direction, upload elapsed ns, download elapsed ns, timed client user plus system CPU ticks, and one timed-client resident memory sample in KiB after completion. CPU ticks cover activation of both jobs through observed completion of both directions. RSS is a single sample taken after the CPU end reading. Both completion observations use the same polling loop with a 50 ms sleep plus status-query time. Sequential counter reads and status publication delays leave simultaneous TCP payload activity unverified. CPU time excludes the reference process and polling commands. Divide ticks by the reported `CLK_TCK` to get CPU seconds. Elapsed time includes scheduling, connection setup and status polling. The test measures a paced loopback workload with two jobs and two connections. It cannot establish peak throughput or performance with internet peers or disk-backed payloads.

## Local binaries

The WSL2 host ran Ubuntu 26.04.1 on Linux `6.18.58.1-microsoft-standard-WSL2` x86_64 with an AMD Ryzen 7 7700. Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`) and Ubuntu Clang 21.1.8 built the native programs with one compiler job and `BLOOD_THREADS=1`. Artery's CLI, daemon and reference used source revision `2931279b3c2942393d55c1bf8eae7038e8d82a31`.

The peer executable came from `qbittorrent-nox_5.1.4-dmo1_amd64.deb` and reported qBittorrent v5.1.4. It used the libtorrent 2.0.12 library from `libtorrent-rasterbar2.0t64_2.0.12-1_amd64.deb`. For these package extracts the run added the main extracted library directory and its `libproxy` subdirectory to `LD_LIBRARY_PATH`. The inspected upstream revisions are recorded in the [reference manifest](../UPSTREAM.md).

| Executable or library | SHA-256 |
| --- | --- |
| `bt` | `0f6524f3d2fc3a73b0858075f5bf81e629af2087d0b47dc4f55881cffe9fab3d` |
| `arteryd` | `587ba875468bfee5e4113b04c6562928428fd081571a3f5549fbf5986db88b44` |
| `performance` | `2c483d369ac37f1b9a03794c89610afa06fba61891d1e03dcf5b6d1efca36716` |
| `qbittorrent-nox` | `fabd0eb025b9aedd8b6cdd76f567416c3e314186fee6fd621ab2fa5982431dfd` |
| `libtorrent-rasterbar.so.2.0.12` | `bbe6713f187140db190cc86e1140de36d006954d9b1ee1c581eeeb5cd98af427` |

The two fixtures each contain 33 pieces, with 32 full 256 KiB pieces and a 13-byte final piece.

| Direction | v1 info hash | Payload SHA-256 |
| --- | --- | --- |
| Upload | `09b62adb3d3c0719757b9ba82c7007ab3a040f60` | `3ad63637dd7ef5c828e04817e1d82c83465fd2f489876180ab23eed2de2df49f` |
| Download | `c83796f0e66334df6d2f1fa0bb8b9e930d41e7d9` | `7feaae087454a15ea21a607fc89a57598ea2e09ddfcb8586be7c2393fc7dc960` |

## Recorded samples

On 25 December 2026 two runs of three samples per client showed that both receivers advanced while both jobs remained incomplete in all twelve samples. All 24 destination files matched their source byte for byte. The table records the second run. The harness, reference daemon and timed client inherited affinity to CPUs 12 and 14 on separate physical cores. Process snapshots before and after the run showed other Blood compilation on the shared WSL2 host, including a Clang process last scheduled on CPU 14 in the snapshot taken after the run. `CLK_TCK` was 100.

| Sample | Timed client | Upload elapsed ns | Download elapsed ns | CPU ticks | End RSS KiB |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | Artery | 4,214,991,568 | 4,214,991,568 | 14 | 7,920 |
| 1 | qBittorrent | 23,544,959,455 | 10,006,251,282 | 52 | 51,988 |
| 2 | qBittorrent | 23,818,685,018 | 8,511,378,192 | 50 | 52,020 |
| 2 | Artery | 4,216,193,373 | 4,216,193,373 | 14 | 7,904 |
| 3 | Artery | 4,215,893,427 | 4,215,893,427 | 20 | 8,184 |
| 3 | qBittorrent | 23,533,560,836 | 10,005,215,509 | 50 | 52,260 |

The Artery queue publishes progress periodically and the qBittorrent path reads progress from WebUI. Completion detection also includes the benchmark's polling interval. No cause was isolated for the timing differences.

A follow-up run checked the deadline again after polling and before accepting either completion. The rebuilt `performance` SHA-256 was `96fe6f5037327dfe2fa4e22d5d119c6f2b06c93540c134c9dd917ba279a8eb0a`. On the same host with the same CPU affinity, both receivers advanced while both jobs remained incomplete in each sample. All four destination files matched their sources byte for byte.

| Timed client | Upload elapsed ns | Download elapsed ns | CPU ticks | End RSS KiB |
| --- | ---: | ---: | ---: | ---: |
| Artery | 4,424,844,708 | 4,224,145,944 | 27 | 8,076 |
| qBittorrent | 23,958,937,169 | 10,006,883,540 | 57 | 52,096 |

## Shared KVM guest, 26 December 2026

At `24d4c7a`, a [disposable ssh.gift VM](../compatibility/ssh-gift.md) ran Debian 13 x86-64 with Linux 6.12.96+deb13-amd64. The guest reported an AMD EPYC 9254, six allowed logical CPUs (0–5), 11,966 MiB RAM, no swap and 100 clock ticks per second. The timed processes inherited affinity to guest CPUs 0 and 1. Guest topology cannot establish physical core isolation. CPU steal ticks did not increase during the run.

The build used Blood 0.0.22, store `97d9c993`, LLVM 19.1.7 and `BLOOD_CPU=generic` without `--dev`. The isolated run used tmpfs, loopback only, qBittorrent-nox 5.1.4, libtorrent 2.0.12 and the same two fixture hashes as above. It alternated five samples per client. All ten samples met the overlap requirement and all twenty destination files matched. The 2 MiB/s reference limits, client startup, polling and shared virtual hardware make these results specific to this workload.

| Sample | Timed client | Upload elapsed ns | Download elapsed ns | CPU ticks | End RSS KiB |
| --- | --- | ---: | ---: | ---: | ---: |
| 1 | Artery | 4,210,894,520 | 4,210,894,520 | 9 | 8,432 |
| 1 | qBittorrent | 23,284,503,165 | 10,051,656,377 | 59 | 52,996 |
| 2 | qBittorrent | 23,247,139,809 | 9,911,998,963 | 71 | 53,656 |
| 2 | Artery | 4,222,447,189 | 4,272,615,258 | 18 | 8,372 |
| 3 | Artery | 4,167,360,352 | 4,217,499,901 | 35 | 8,476 |
| 3 | qBittorrent | 23,310,138,431 | 9,938,422,113 | 66 | 52,552 |
| 4 | qBittorrent | 23,467,392,443 | 8,569,718,379 | 28 | 54,104 |
| 4 | Artery | 4,212,437,941 | 4,212,437,941 | 7 | 8,336 |
| 5 | Artery | 4,211,729,937 | 4,211,729,937 | 8 | 10,204 |
| 5 | qBittorrent | 23,149,168,976 | 10,032,590,131 | 59 | 52,960 |

An earlier run at `f26c0fb` ended during the fifth pair. Its 30-second child lifetime included setup and verification. These results exclude that run. The harness now allows 90 seconds for a child process across all three phases and retains the 30-second deadline for measured transfer.

| Binary | SHA-256 |
| --- | --- |
| bt | `c2de0d410498c60edc5c6db93176a769a14a987f3c27f1c67b10523482f3ac5d` |
| arteryd | `0dab33e7c3faaf8cbde55ccbea39cca8eea97c096217575204ef0d4031dc85c5` |
| performance | `3e4786fb71034f6c89a84b5507f8be2ca73f4070c515393571aab6b1a01b7848` |
| qbittorrent-nox | `fabd0eb025b9aedd8b6cdd76f567416c3e314186fee6fd621ab2fa5982431dfd` |
| libtorrent-rasterbar.so.2.0.12 | `bbe6713f187140db190cc86e1140de36d006954d9b1ee1c581eeeb5cd98af427` |
