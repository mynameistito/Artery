# Measurements

The [queue scheduler comparison](docs/performance/dispatch.md) covers 30 isolated samples from one through 10,000 paused jobs. At 10,000 jobs median process CPU time in three idle seconds fell from 7.05 to 0.02 seconds. The short sample excludes the recovery scan.

Windows CLI profiling with `blood profile bt.main --runs 3 --warmup 1 -- inspect sample.torrent` at b4a17f0 reported median wall time 33.02 ms for the three-piece fixture. RSS and hardware counters were unavailable. The profiler flagged bounds checks in dependencies. This includes process startup and inspection.

At 7ffea3a, separate 700,013-byte Windows loopback queue transfers with 262,144 B/s download and upload limits respectively took 2.97 and 2.98 seconds from daemon launch until observed completion. Status was polled every 100 ms. The payload-only lower bound is 2.67 seconds. Both copies matched. This is a pacing check, not a throughput baseline.

Windows 11 Pro x64 on AMD Ryzen 7 7700, Blood 0.0.22. One local run of `blood bench -k parse_v1 --samples 5` at O3 reported median 496.4 ns/iteration, p95 498.7 ns and 9.7 MiB peak RSS. The input is the fixed one-piece dictionary in packages/artery/bench.blood. This measures parsing and hashing in memory. It excludes disk, networking and application startup.

After v2 and hybrid support at 289606e the same command reported median 716.7 ns, p95 718.6 ns and peak RSS 9.7 MiB. This is a 44% median regression in these two samples. No cause has been isolated. Repeat under controlled CPU and cache conditions before attributing the difference.

At ae53086, stopping ordered lookups early and avoiding a second pieces lookup yielded median 590.6 ns, p95 593.4 ns and 9.7 MiB peak RSS on the same benchmark. This still exceeds the original median by 19%.

Default builds at cad6593 produced bt.exe (2,263,552 bytes), arteryd.exe (852,992), Artery.exe (1,687,552), management.exe (620,032) and interop.exe (573,952). These are unsigned local builds. The [isolated WSL2 comparison](docs/performance/wsl2-x86_64.md) records separate startup, memory, CPU, metadata, upload and download measurements for Artery, qBittorrent and the libtorrent example. It includes six seeder errors after successful byte comparisons. Use the [native benchmark harness](benchmarks/README.md) to reproduce the study.

For comparative runs use identical hardware, data, peer counts and cache state. Record startup, CPU, idle memory, network and disk throughput, hash rate, lookup latency, restoration and frame time for 1, 10, 100, 1,000 and 10,000 torrents. Include mixed uploads and downloads and multi-gigabyte data. The Linux listing benchmark reached 10,000 jobs on tmpfs. Active transfer scaling, sustained disk and network throughput, and the desktop frame-time matrix remain unmeasured.
