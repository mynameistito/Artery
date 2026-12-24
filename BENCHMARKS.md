# Measurements

Windows 11 Pro x64 on AMD Ryzen 7 7700, Blood 0.0.22. One local run of `blood bench -k parse_v1 --samples 5` at O3 reported median 496.4 ns/iteration, p95 498.7 ns and 9.7 MiB peak RSS. The input is the fixed one-piece dictionary in packages/artery/bench.blood. This measures parsing and hashing in memory. It excludes disk, networking and application startup.

Local default builds at b205cd1 produced bt.exe (569,344 bytes), arteryd.exe (472,064 bytes) and Artery.exe (1,312,256 bytes). These are unsigned local builds. No qBittorrent or libtorrent baseline was measured.

For comparative runs use identical hardware, data, peer counts and cache state. Record startup, CPU, idle memory, network and disk throughput, hash rate, lookup latency, restoration and frame time for 1, 10, 100, 1,000 and 10,000 torrents. Include mixed uploads and downloads and multi-gigabyte data. These workloads remain unmeasured.
