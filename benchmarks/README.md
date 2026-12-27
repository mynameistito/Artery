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

## DHT lookup latency

Build the controlled responder and run 1 to 50 samples in the same isolated
Linux namespace configuration. The harness checks for PID 1, loopback as the
only interface and empty IPv4 and IPv6 main route tables before launch.

```sh
blood pkg fetch --offline
blood build performance.main -o "$out/performance"
blood build interop.main -o "$out/interop"
set -o pipefail
timeout 40s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" dht-lookup "$out/interop" 50 | tee "$out/dht-lookup.csv"
```

The native runner times `artery.find_dht_peers` with a monotonic clock. It
includes client socket and poller setup, a read-only `get_peers` exchange
with an ephemeral IPv4 bootstrap socket, and a second exchange with the
referred node. The responder uses the existing interop fixture's wire format
and checks the synthetic torrent's info hash on both hops. It publishes a
two-byte readiness record after binding both sockets. The runner checks
for exactly the expected IPv4 peer without connecting to it. Fixture startup,
torrent parsing, peer verification and output are outside the timed interval.

Every sample has a fresh client socket and routing walk. The fixture process
and its two sockets are reused across samples. This API has no warm routing
cache to measure. After all lookups are verified and the responder exits
cleanly, the runner emits `dht_lookup,sample,elapsed_ns` rows in execution
order, with a one-based sample index. Use the middle value (or average the
two middle values) in the sorted timings for the median and the value at
one-based rank `ceil(0.95 * samples)` for nearest-rank p95.

For an executable smoke check, repeat the isolated invocation with `2` in
place of `50`. Require a successful exit and exactly two rows, starting with
`dht_lookup,1,` and `dht_lookup,2,`. Each row ends with an integer duration
in nanoseconds.

## IPv6 DHT refresh

Follow the [namespace and capture procedure](../docs/adr/0156-ipv6-dht-refresh.md).
Run `performance dht-refresh BT DAEMON INTEROP QBIT TRANSMISSION` and then
`performance dht-capture FILE HASH NODE_ID` using the printed fixture hash
and restored node ID. Keep the complete classic little-endian Ethernet
pcap and the live report. The checker requires two matched announcements,
a receiver lookup yielding the seed and a subsequent connection attempt.
See the [observed interval](../docs/compatibility/dht-external.md#ipv6-refresh-after-a-node-restart).

## Independent queue seeding

Use the same pinned qBittorrent-nox executable and an absolute path to Transmission CLI 4.1.1. Set `transmission` to that path. Use the freshly built binaries above. Build the controlled tracker fixture before entering a disposable user, PID and network namespace. The two documentation addresses belong only to its loopback device. The local routing table directs every IPv4 address back to that device. Both main route tables must remain empty.

```sh
blood build interop.main -o "$out/interop"
timeout -k 8 150 unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -euc '
    umask 077
    ip link set dev lo up
    ip address add 192.0.2.19/32 dev lo
    ip address add 192.0.2.20/32 dev lo
    ip route replace local 192.0.2.20/32 dev lo src 192.0.2.19 table local
    ip route add local 0.0.0.0/0 dev lo src 192.0.2.19 table local
    exec "$@"
  ' bash "$out/performance" seed-interop "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission"
```

The Blood runner checks PID 1, loopback isolation and the local route before starting an external client. Each run uses disposable profiles, ports 49370 through 49374 and a fresh 1,680,021-byte source. It sets qBittorrent to uTP only, verifies the imported info hashes, discovers the API ID, and adds the daemon peer explicitly. Transmission uses the fixture's `udp-alias` mode, which advertises 192.0.2.20 only when it is a local address. Using 127.0.0.1 alone left Transmission without a usable source address in this environment.

Each successful row contains the transport, receiving client, creation mode, source size, settled upload counter and SHA-256 of the source. Each destination must compare byte for byte and pass an independent `bt recheck`. The harness also requires a positive uTP sample and rejects TCP fallback. The v2 wire count can include padding. These checks establish interoperability and do not measure throughput.

## Incomplete v2 peers

Run the [partial v2 trials](../docs/protocol/bep52.md#incomplete-qbittorrent-peers)
in separate loopback namespaces. The proof trial obtains a missing hash
batch from qBittorrent. The payload trial reconstructs a file from two
complementary piece maps. Both require the interop executable as well as
the CLI and qBittorrent.

## Adaptive TCP seeding

Use the same namespace command and binaries, with `adaptive-interop` in place of `seed-interop`. This mode adopts the synthetic public v1 image and waits for queue completion before starting a fresh daemon with `--adaptive-choking`. qBittorrent uses the verified TCP-only WebUI setting and an explicitly added peer. Transmission CLI 4.1.1 uses TCP with a controlled UDP tracker referral. See the [adaptive client fixture](../docs/compatibility/adaptive-clients.md) for the pass conditions and run evidence.

For [eight competing qBittorrent receivers](../docs/compatibility/adaptive-clients.md#eight-qbittorrent-receivers),
substitute `adaptive-eight` in the same command. Reserve 192 MiB of
temporary storage and use `timeout -k 8 320`. The fixture checks an early
permit handoff and compares every received image and settled charge.
For [sixteen receivers](../docs/compatibility/adaptive-clients.md#sixteen-qbittorrent-receivers),
set `ARTERY_ADAPTIVE_RECEIVERS=16` in the final process environment of the
same `adaptive-eight` invocation. Reserve 512 MiB, ports 49380–49395 and
use `timeout -k 8 352`. Require sixteen `adaptive-sixteen-copy` rows and a
settled total of 134217936.
For a separate proof transfer with an incomplete peer, follow the
[partial v2 and capture instructions](../docs/protocol/bep52.md#incomplete-qbittorrent-peers).

## Independent adaptive receiver recovery

Use the [independent queue seeding namespace](#independent-queue-seeding) with
`timeout -k 8 235`. Replace the invocation after the namespace setup with
the following, and run each receiver in a fresh namespace.

```sh
"$out/performance" adaptive-recovery "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission" qbit
"$out/performance" adaptive-recovery "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission" transmission
```

The real receiver uses a TCP relay at 192.0.2.20:49375. Four Blood peers
request verified blocks from a separate completed queue job under the
shared 524,288-byte/s upload ceiling. The relay retains one real Request
after verifying initial payload, releases its exact bytes after observing
the daemon's Choke, and requires a matching Reject Request, a later
Unchoke, and verified delivery of the retried block on that stream.
The daemon must show all four contenders holding permits during the choke
and three holding permits alongside the recovered receiver. All four
stay interested and request distinct blocks until recovery is verified.
The pass row includes the tuple and settled byte counts. Genuine receiver
Cancel observations appear separately and are optional. The receiver's
copy must match and pass a fresh `bt recheck` after clean process exits.
See the [relay decision](../docs/adr/0155-adaptive-receiver-recovery.md).

## Private tracker transfers

Use the same namespace command as [independent queue seeding](#independent-queue-seeding), replacing `seed-interop` with `private-interop` and the outer timeout of 150 seconds with 490 seconds. Keep absolute paths and the isolated loopback routes. The suite starts with [live v1, v2 and hybrid handoffs](../docs/compatibility/private-handoff.md) between two qBittorrent processes through a single Artery daemon per trial. Select `private-handoff` with the same arguments to run only these three trials. Twelve additional cases cover daemon intake, dedicated daemon upload and standalone CLI upload for qBittorrent v1, hybrid and v2 and Transmission v1. Each receiver starts with an empty destination and a disposable profile. Transmission 4.1.1 uses [preferred_transports](https://github.com/transmission/transmission/blob/4.1.1/docs/Editing-Configuration-Files.md) to select TCP in this suite and uTP in the public one.

Select `private-transmission-handoff` for the live v1 trial with Transmission
CLI 4.1.1 at both ends. Select `private-transmission` for only the three
Transmission v1 intake and cold upload cases. Both commands use the same
five executable paths and namespace setup with the 150-second outer timeout.
The cold cases require referral, explicit completion, payload accounting and
withdrawal from the same receiver identity on one wire hash. External
receivers use the configured peer port. The Artery intake case uses the
port from its first announce. The fixture observes tracker withdrawal after
the independent client shuts down through its normal stop path.

For a short-lived guest, keep the same namespace wrapper and replace its
command after `bash` with one of these invocations. Run them serially because
they use fixed fixture ports.

| Command after `bash` | Rows | Outer timeout (seconds) |
| --- | --- | --- |
| `"$out/performance" private-upload "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission"` | All four standalone uploads | 330 |
| `"$out/performance" private-upload "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission" qbittorrent-v2` | One standalone upload | 90 |
| `"$out/performance" private-daemon "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission" qbittorrent-v2` | One download and its paired daemon upload | 165 |
| `"$out/performance" private-daemon "$out/bt" "$out/arteryd" "$out/interop" "$qbit" "$transmission"` | All four download and daemon upload pairs | 650 |

Either focused command accepts one of `qbittorrent-v1`,
`qbittorrent-hybrid`, `qbittorrent-v2` or `transmission-v1`. Every run
requires all five absolute paths and passes the same isolation preflight as
the full suite. A successful run covers only the selected rows.

The fixture creates private metadata with a single approved UDP tracker on 127.0.0.1:49373. It advertises the registered complete seed only to requests for the same wire hash. There is no direct peer injection. Up to 32 connection IDs can be live for 120 seconds. The tracker stops after 256 datagrams, 75 seconds or a cooperative stop. It can answer a scrape of one or both known hashes. See [ADR 0036](../docs/adr/0036-private-interop.md).

Each `testing` row identifies the direction from Artery's perspective, client and torrent format. A `private` row adds the source length, Artery's tracker byte counter and the destination SHA-256. A pass requires a referral, receiver completion and byte counters, exact file equality, a fresh `bt recheck`, and the corresponding Artery stop. Queue cases require the private job to be absent from the public queue. For qBittorrent the imported identities must match and the WebUI must report seeding. Final v2 padding can increase the sender's counter.

The `daemon-upload` stage restarts the daemon with `--private-seed` on the queue completed by the preceding `download` stage. It starts a fresh tracker report at the same approved URL, waits for the cookie-validated registration and then launches the receiver. The pass also requires a clean daemon exit, acknowledged start and stop in the queue status, and durable upload bytes equal to the tracker counter within the configured 2× ratio.

## Daemon scheduling

Use the same network isolation for the daemon workload. It creates 1, 10, 100, 1,000 and 10,000 one-byte jobs with the engine, pauses them all, then launches a new daemon for each count. Queue setup uses the same platform filesystem capability as the daemon. No handwritten FFI symbols are added. Allow enough space for 10,000 job directories.

```sh
getconf CLK_TCK
TMPDIR=/dev/shm timeout 220s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" scheduler "$out/arteryd" 4 | tee "$out/scheduler.csv"
```

Columns give the workload name, slots, jobs, startup to first pause acknowledgement in ns, idle observation in ns, process CPU ticks, resident KiB, second pause acknowledgement in ns and shutdown in ns. Each pause must change the visible revision. Acknowledgement includes polling in 10 ms intervals. Idle measurement starts 1.5 seconds after the first acknowledgement and lasts about 3 seconds. The last job in ID order receives the commands. Each measured process must exit cleanly.

## Active TCP download queue

See [nine recorded samples](../docs/performance/active-queue.md) for the guest configuration, release binary digests and raw measurements.

From the repository root, build a fresh results bundle. Run each size in its
own disposable Linux namespace and private temporary directory. The three
watchdogs allow at most 12 minutes and 15 seconds combined, excluding builds.
Use a temporary filesystem with at least 100 MiB free for the largest run.

```sh
(
  set -eu
  umask 077
  export BLOOD_JOBS=1 BLOOD_THREADS=1 BLOOD_DAEMON=0
  bundle=$(mktemp -d /tmp/artery-active-queue.XXXXXXXX)
  trap 'rm -rf -- "$bundle"' EXIT
  trap 'exit 1' HUP INT TERM
  blood pkg fetch --offline
  blood build daemon.main -o "$bundle/arteryd"
  blood build performance.main -o "$bundle/performance"
  getconf CLK_TCK > "$bundle/CLK_TCK"
  (cd "$bundle" && sha256sum arteryd performance > SHA256SUMS)
  mkdir "$bundle/pending"
  for jobs in 1 10 100; do
    trial=$(mktemp -d "$bundle/tmp-$jobs.XXXXXXXX")
    TMPDIR="$trial" timeout -k 5s 240s \
      unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
      bash -euc 'ip link set dev lo up; exec "$@"' bash \
      "$bundle/performance" active-queue "$bundle/arteryd" "$jobs" \
      > "$bundle/pending/active-queue-$jobs.csv"
    rm -rf -- "$trial"
  done
  mv -- "$bundle/pending" "$bundle/results"
  trap - EXIT
  printf '%s\n' "$bundle"
)
```

Each run prepares distinct 256 KiB trackerless v1 jobs. A separate Artery
seed daemon serves the adopted images from a kernel-selected loopback port.
The receiver uses four download slots and a 512 KiB/s queue download limit.
Both daemons use fresh profiles and queue roots. Timing starts before
receiver launch and ends at observed completion or the 180-second transfer
deadline. Seed setup, payload comparison and shutdown fall outside that time.

The `active_queue` row contains job count, configured slots, elapsed ns,
byte-verified payload bytes, failed jobs, peak stable `downloading` jobs,
peak matched TCP count, peak matched TCP count with stable backlog, receiver
CPU ticks, receiver RSS in KiB, receiver clean exit and seed clean exit.
CPU is the receiver process's user plus system ticks since launch from
`/proc/<pid>/stat`. Divide by the captured `CLK_TCK` to obtain CPU seconds.
RSS is the receiver process's `VmRSS` from `/proc/<pid>/status`. Both readings
are taken after observed completion and before requesting shutdown.

Each polling pass reads two queue snapshots around a `/proc/net/tcp` scan
and sleeps up to 10 ms before the next pass. A stable downloading job has
the same ID, nonempty attempt and revision in both snapshots. A TCP count
matches when the number of established receiver-to-seed sockets equals the
number of distinct stable downloading jobs in that pass. Stable backlog
requires the same queued job in both snapshots with the same revision
and attempt. These sequential observations describe overlap at polling
resolution. They do not pair sockets with job IDs, prove simultaneous
payload movement or give an atomic view.

Success requires a matched count of one for one job, or a matched count
of four with stable backlog for ten and one hundred jobs. Every payload
must compare byte for byte within a successful trial, both daemons must
exit zero with their stop markers removed, and CPU and RSS must be numeric.
These results characterize the paced workload. The runner writes a CSV
row only on success. The shell publishes the three rows together after all
trials succeed and removes the bundle on a failed run.

## Storage throughput

Run `performance storage 33554432 3` in a private temporary directory on the
filesystem under test. The [measurement method](../docs/performance/storage-method.md)
separates piece writes with stable sync, readback and in-memory v1 verification.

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
