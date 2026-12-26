# Measurements

The [storage benchmark](docs/performance/storage-method.md#memory-backed-linux-run) measured 15 verified 32 MiB samples on a shared Linux guest at `f26c0fb`. Median v1 verification took 29.79 ms. Writes with 128 sync calls took 8.42 ms and immediate reads took 5.31 ms at the median. The filesystem was memory-backed. Physical disk timings remain open.

The [active queue trials](docs/performance/active-queue.md) verified all 333 downloads across three shared Linux guests at `a2375c7`. With four slots and a 512 KiB/s receiver cap, 100 jobs of 256 KiB each finished in a median 50.774 seconds. Both release binaries matched across the three builds.

The [queue scheduler comparison](docs/performance/dispatch.md) covers 30 isolated samples from one through 10,000 paused jobs. At 10,000 jobs median process CPU time in three idle seconds fell from 7.05 to 0.02 seconds. The short sample excludes the recovery scan.

Windows CLI profiling with `blood profile bt.main --runs 3 --warmup 1 -- inspect sample.torrent` at b4a17f0 reported median wall time 33.02 ms for the three-piece fixture. RSS and hardware counters were unavailable. The profiler flagged bounds checks in dependencies. This includes process startup and inspection.

At 7ffea3a, separate 700,013-byte Windows loopback queue transfers with 262,144 B/s download and upload limits respectively took 2.97 and 2.98 seconds from daemon launch until observed completion. Status was polled every 100 ms. The payload-only lower bound is 2.67 seconds. Both copies matched. This is a pacing check, not a throughput baseline.

Windows 11 Pro x64 on AMD Ryzen 7 7700, Blood 0.0.22. One local run of `blood bench -k parse_v1 --samples 5` at O3 reported median 496.4 ns/iteration, p95 498.7 ns and 9.7 MiB peak RSS. The input is the fixed one-piece dictionary in packages/artery/bench.blood. This measures parsing and hashing in memory. It excludes disk, networking and application startup.

After v2 and hybrid support at 289606e the same command reported median 716.7 ns, p95 718.6 ns and peak RSS 9.7 MiB. This is a 44% median regression in these two samples. No cause has been isolated. Repeat under controlled CPU and cache conditions before attributing the difference.

At ae53086, stopping ordered lookups early and avoiding a second pieces lookup yielded median 590.6 ns, p95 593.4 ns and 9.7 MiB peak RSS on the same benchmark. This still exceeds the original median by 19%.

Default builds at cad6593 produced bt.exe (2,263,552 bytes), arteryd.exe (852,992), Artery.exe (1,687,552), management.exe (620,032) and interop.exe (573,952). These are unsigned local builds. The [isolated WSL2 comparison](docs/performance/wsl2-x86_64.md) records separate startup, memory, CPU, metadata, upload and download measurements for Artery, qBittorrent and the libtorrent example. It preserves six original seeder errors after successful byte comparisons and records the subsequent disconnect checks. Use the [native benchmark harness](benchmarks/README.md) to reproduce the study.

Use the [CI parser gate](docs/compatibility/quality-gates.md) to compare a revision with the pinned reference under the same CPU affinity. The comparison covers one parser workload. It does not establish transfer throughput.

At 1f9949c on Ubuntu x86-64 under WSL2 the `quality_parse_v1` gate passed against 8df1be7. The candidate/reference wall time ratio was 1.0043 over 15 samples, with a 95% interval of 1.0015 to 1.0070. Both processes used the same CPU affinity. The host was running other work, so this run only checks the 20% regression threshold.

The [mixed TCP benchmark](docs/performance/mixed-transfers.md) compared Artery and qBittorrent-nox 5.1.4 on warmed tmpfs. The same reference peer capped each direction at 2 MiB/s. In twelve samples, both receivers advanced while both transfers were incomplete. All 24 outputs matched their 8,388,621-byte inputs. Individual TCP payload timings were not measured.

The [native transfer list benchmark](docs/performance/transfer-frames.md) measures offscreen drawing and pixel readback for one through 10,000 rows. It includes per-frame verification and timings for three Windows runs. Queue loading, sorting and display presentation are outside the measurement.

The [two-hop DHT benchmark](docs/performance/dht-lookup.md) records three 50-sample runs on one shared Linux guest. Every lookup used fresh client state and an isolated IPv4 responder. It includes the raw timings and the variation between runs.

For comparative runs use identical hardware, data, peer counts and cache state. Record startup, CPU, idle memory, network and disk throughput, hash rate, lookup latency, restoration and frame time for 1, 10, 100, 1,000 and 10,000 torrents. Include multi-gigabyte data. The Linux listing benchmark reached 10,000 jobs on tmpfs. Active transfer scaling, sustained disk and network throughput, and the desktop frame-time matrix remain unmeasured.
