# Native performance harness

Use Linux x86_64 with Blood 0.0.22 and its matching store, Clang 16 or later, and a local filesystem. The network run also needs unprivileged user, PID and network namespaces, `ip`, `curl`, qBittorrent-nox and libtorrent's upstream `client_test`. See the [WSL2 run](../docs/performance/wsl2-x86_64.md) for the exact peer builds used.

From the repository root, create a private output directory and build the native entry points.

```sh
export BLOOD_JOBS=1 BLOOD_THREADS=1
out=$(mktemp -d)
blood pkg fetch
blood build bt.main -o "$out/bt"
blood build daemon.main -o "$out/arteryd"
blood build performance.main -o "$out/performance"
```

Set `qbit` and `client_test` to the absolute paths to the two peer executables. For local package extracts, export any required `LD_LIBRARY_PATH` and `QT_PLUGIN_PATH` before running. The harness gives each peer a fresh working directory, HOME and XDG directories. Only the library and Qt plugin paths pass through to those environments.

```sh
set -o pipefail
timeout 180s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" network "$out/bt" "$out/arteryd" "$qbit" "$client_test" 3 \
  | tee "$out/network.csv"
```

The runner requires PID 1, one interface named `lo` in the UP state and empty IPv4 and IPv6 main routing tables before launching any peer executable. The namespace has no external interface. Its PID namespace reaps remaining children if the run is interrupted. Use the invocation above with unprivileged namespaces. The harness uses ports 49370–49372 inside that namespace, one peer per TCP transfer and no tracker. It builds one trackerless synthetic v1 torrent and checks bytes and metainfo outside the timed windows. It rotates peer order and accepts one to five samples. A failed case ends the run with a diagnostic and a nonzero exit code. Each listener or transfer phase has a deadline.

## Daemon scheduling

Use the same network isolation for the daemon workload. It creates 1, 10, 100, 1,000 and 10,000 one-byte jobs with the engine, pauses them all, then launches a new daemon for each count. Queue setup uses the same platform filesystem capability as the daemon. No handwritten FFI symbols are added. Allow enough space for 10,000 job directories.

```sh
getconf CLK_TCK
TMPDIR=/dev/shm timeout 220s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" scheduler "$out/arteryd" 4 | tee "$out/scheduler.csv"
```

Columns give the workload name, slots, jobs, startup to first pause acknowledgement in ns, idle observation in ns, process CPU ticks, resident KiB, second pause acknowledgement in ns and shutdown in ns. Each pause must change the visible revision. Acknowledgement includes polling in 10 ms intervals. Idle measurement starts 1.5 seconds after the first acknowledgement and lasts about 3 seconds. The last job in ID order receives the commands. Each measured process must exit cleanly.

## Queue listing and native microbenchmarks

Run the queue workload and native Blood benchmarks separately. The queue workload uses the production enqueue and list functions. `TMPDIR=/dev/shm` measures warmed tmpfs and keeps the writes off the host disk. Omit it to measure your normal temporary filesystem instead. The harness removes its temporary paths on success and reported failures.

```sh
TMPDIR=/dev/shm timeout 180s "$out/performance" queue | tee "$out/queue.csv"
blood test -k 'proc parser' --timeout 30
blood test -k 'queue fixture inputs' --timeout 30
blood bench -k sha1_256k --samples 5
blood bench -k parse_v1 --samples 5 --save "$out/parse.ref"
blood bench -k parse_v1 --samples 5 --compare "$out/parse.ref"
```

CSV records have different columns for each workload. Time fields use nanoseconds.

| Record | Fields after record type |
| --- | --- |
| `fixture` | v1 info hash, payload SHA-256, payload bytes |
| `idle` | sample, peer, startup time, idle observation time, idle CPU ticks, resident KiB |
| `transfer` | sample, peer, direction from that peer's perspective, elapsed time, verified payload bytes |
| `seed_shutdown` | sample, downloading peer, Artery seeder exit code, `clean` or `reset` |
| `metadata` | sample, seeder, elapsed time, verified info-dictionary bytes |
| `recheck` | sample, peer, elapsed time, verified payload bytes |
| `queue_add` | resulting job count, jobs added since previous checkpoint, elapsed time |
| `queue_list` | job count, sample, elapsed time |

Startup ends at the first observed IPv4 TCP listener in `/proc/net/tcp` with 10 ms sleeps between probes. Idle CPU is the difference in process user plus system ticks over the following two seconds. The runner reports `CLK_TCK` and reads `VmRSS` at the end of the window. The Artery daemon serves an empty queue, qBittorrent runs with its WebUI and libtorrent's example refreshes its console at 1 Hz. These are per-process readings. For CPU as a percentage of one core, multiply ticks by 100 and divide by `CLK_TCK × elapsed seconds`.

Every upload uses the same Artery CLI receiver. Every download uses a fresh Artery CLI seeder. The upload interval starts before the receiver launches. qBittorrent's download interval starts before the WebUI peer-add request after the torrent is loaded, and ends when WebUI reports seeding. The Artery and libtorrent download intervals run from CLI launch to successful exit, including libtorrent's completion alert and shutdown. libtorrent's upload uses the example's seed mode, with on-demand checks. Artery and qBittorrent check the seed before timing. Before measuring a third-party seeder, the harness waits two seconds after qBittorrent reports seeding or libtorrent writes its initial resume metadata. All transfers use plaintext TCP on loopback. These are end-to-end elapsed rates, with client-specific start and completion costs. Convert to MiB/s as `bytes × 10^9 / (elapsed_ns × 2^20)`.

For download cases, the `transfer` row records receiver completion and byte equality. The harness then collects the one-shot Artery seeder's exit status outside the measured interval and reports `seed_shutdown`. A nonzero exit, signal, missing shutdown report or timeout fails the run. The `reset` value records the seeder's explicit peer-reset outcome. [WSL2 shutdown follow-up](../docs/performance/wsl2-seeder-shutdown.md)

The metadata interval measures an Artery CLI magnet resolution against a new instance of each seeder. Its check compares the entire returned info dictionary with the original. `recheck` measures Artery reading the warm fixture and verifying its existing piece digests, including CLI startup. The separate `bench_sha1_256k` case measures the native in-memory primitive on one piece. Queue list measures five complete reads at each count, including enumeration, status reads and sorting. Queue addition measures unique single-file jobs with one byte of metainfo payload and empty on-disk outputs. It does not start a daemon or schedule traffic.
