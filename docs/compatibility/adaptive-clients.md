# Adaptive TCP seeding with independent clients

On Linux, run `performance adaptive-interop BT DAEMON INTEROP QBIT TRANSMISSION` with absolute executable paths using the [benchmark build and namespace commands](../../benchmarks/README.md#independent-queue-seeding). The runner checks PID 1, the single active loopback interface, empty IPv4 and IPv6 main routing tables and the expected local route before launching clients. Each receiver gets fresh HOME and XDG paths. Use Transmission CLI 4.1.1 and qBittorrent-nox with WebUI support.

The fixture creates a deterministic 1,680,021-byte public v1 torrent for each receiver. It adopts the source into a paused queue job, resumes it, waits for it to complete and shuts down the preparation daemon. The adaptive daemon reopens the completed queue and serves one receiver. qBittorrent confirms TCP-only mode through its WebUI and uses `torrents/addPeers` after the info hash is verified. Transmission's `preferred_transports` contains only `tcp`. The UDP tracker fixture advertises the TCP endpoint at `192.0.2.20` on loopback. The local route selects `192.0.2.19` as the source.

A pass requires positive TCP upload activity, exact byte equality, an independent `bt recheck`, and clean receiver and daemon exits. After stopping the daemon, the durable upload count must equal 1,680,021 bytes and the active upload list must be empty. The `client` rows record executable versions. Each `adaptive` row records transport, receiver, creation mode, payload length, durable upload bytes and source SHA-256.

Each successful receiver also emits `adaptive-negotiation,tcp,RECEIVER,CREATION_MODE,MODE`. A positive write on a matching TCP v1 sender in a fresh snapshot proves `fast` or `legacy`. The current daemon's retained first Fast write for the exact fixture job also proves `fast`, including after that sender disconnects. Fast evidence takes precedence across reconnects. Missing evidence is `unknown` and fails the run. The pinned qBittorrent-nox 5.1.4 build with libtorrent 2.0.12.0 and Transmission CLI 4.1.1 (`56442e2929`) require Fast evidence. The recorded contention run on tree `9e904566a32b52544b92a30255059bd3c9bf1eea` showed early Fast writes for all five jobs. Other supported builds can pass with confirmed legacy writes.

Before launching any receiver, the harness opens two short-lived synthetic connections to the same listener under a shared deadline. One offers no extensions and the other offers only BEP 6 Fast. Both replies must carry the exact protocol header and v1 info hash, with only the Fast bit set in the eight reserved bytes. The legacy offer must receive a complete BEP 3 bitfield of the expected length, with every piece present and zero padding. The Fast offer must receive a BEP 6 Have All message. The probes close without expressing interest or requesting payload, leaving the receiver runs to prove upload activity and accounting.

The `adaptive-interop` mode covers one receiver per daemon. See the [synthetic contention fixture](../protocol/adaptive-choking.md#contention-fixture) for frame-level choke and unchoke checks.

## Independent contention

Transmission discovers the seed through the tracker. The harness waits for
its first payload sample before introducing the four direct qBittorrent
peers. The initial bytes count against both the aggregate rate and the
early handoff threshold. A missing referral fails the run.

Use the same [build and namespace command](../../benchmarks/README.md#independent-queue-seeding), substituting `adaptive-contention` for `seed-interop` and `timeout -k 8 270` for `timeout -k 8 150`. Supply absolute paths to the Blood 0.0.22 builds of `performance`, `bt`, `arteryd` and `interop`, plus qBittorrent-nox 5.1.4 with WebUI support and Transmission CLI 4.1.1. The Linux runner also needs Bash, GNU timeout, util-linux unshare, iproute2, curl and `/usr/bin/kill`. Allow at least 128 MiB of private temporary disk space.

Four qBittorrent processes use separate profiles, WebUI ports 49380–49383 and peer ports 49390–49393. Transmission keeps the original peer and controlled UDP tracker ports. All five receive different public v1 torrents containing the same synthetic 8,388,621-byte source. They share one adaptive daemon bound to 192.0.2.20:49370 with a 524,288-byte/s queue upload limit and a 2× per-job upload ratio. The same legacy and Fast probes run within the setup deadline before starting any receiver.

The scheduler records an interested waiting candidate when a turn sends a contention-driven choke with all four permits held. The candidate must claim that lane and send its job's first payload before the daemon writes one full payload in aggregate. The daemon retains first-write, handoff and first negotiated Fast payload positions in its bounded private queue snapshot. A later snapshot can prove an early Fast write after its sender has yielded the permit. The fixture also requires early writes for all five jobs and a sample showing concurrent writes to qBittorrent and Transmission. It checks aggregate sent bytes against monotonic elapsed time and the saved queue ceiling, allowing one bucket of burst credit, four prepaid payload blocks and timestamp rounding.

Each final file must match the source, pass a fresh `bt recheck` and have a settled upload counter within its job budget. Each receiver and the daemon must exit cleanly. The `contention` row reports sampled peak permits, cross-client overlap, the handoff result, the number of jobs that made early progress, jobs with early Fast writes and jobs with sampled early legacy writes. A job can contribute to both writer counts if it sends through both kinds of connection. Each `contention-copy` row reports the job ID, output name, payload size and settled upload bytes.

At least one receiver must negotiate BEP 6 and make a payload write before aggregate uploads reach the size of one payload. The harness accepts a positive Fast writer sample below that threshold or the retained position of a job's first Fast write below it, even if the next sample arrives after rotation. Legacy evidence requires a positive live rate and sent bytes below the threshold. The `fast-writers` and `legacy-writers` fields count distinct jobs for each mode. A reconnecting job can contribute to both. The probes check the legacy availability exchange separately.

At 524,288 bytes per second the five payloads need at least 80 seconds. A 45-second setup deadline covers isolation checks, queue preparation, WebUI imports, the tracker referral and the first Transmission payload sample. That sample starts a single 110-second window for the four direct introductions and all five copies. Individual commands and waits use the smaller of their own timeout and the remaining phase budget. Receiver shutdown and rechecks must finish within 255 seconds of fixture start. Transmission can spend up to 75 seconds stopping because the one-shot tracker has already exited. The outer namespace command allows 270 seconds plus an eight-second kill grace for cleanup.

## Independent contention result

On 26 December 2026, the [disposable Debian guest](ssh-gift.md) ran
`adaptive-contention` on tree `d8ef0cfe4498dc76dde02e8d70b09be1832f82bd`.
Transmission's first positive sample showed 229,376 bytes after 20,961 ms.
All five jobs wrote before the first 8,388,621 aggregate bytes. The peak
sample showed four permits. The runner observed concurrent writes to both
client implementations and a new job's first write on a handed-off permit.
All five copies matched, passed recheck and settled at 8,388,621 bytes each.
The trial including setup and shutdown ran for 124 seconds on shared KVM.
This is a rate-limited correctness trial.

An earlier trial ran out of time when the 110-second transfer window also
covered fixture setup. The subsequent one-receiver regression in the
successful contention batch reported a daemon shutdown failure in the
Transmission case. The repeat on tree
`2609bb7fd2fdee763bfe1e895954597751b57349` passed both single-receiver
runs with clean shutdown and 1,680,021 bytes each. The shutdown deadline
remained five seconds. The earlier failure lacked an exit code or a timeout
diagnostic, so its cause remains unresolved.

On 27 December 2026 UTC tree `d416e1665d3dc0f759cbb72546970ae96b2db7cf`
passed both modes on a fresh Debian 13 x86-64 guest with eight available
CPUs and 11,966 MiB RAM (shared KVM, AMD EPYC 9254, kernel 6.12.96).
The daemon admitted up to sixteen candidates under the
[revised limit](../adr/0145-adaptive-swarm-capacity.md). Four qBittorrent
5.1.4 processes and one Transmission 4.1.1 process competed for four
permits. Transmission's first sample had 81,920 bytes at 20,686 ms.
All five writers negotiated Fast. The fixture observed writes from both
clients concurrently and a permit handoff. All five 8,388,621-byte files
matched, passed recheck and settled exactly. The trial took 125 seconds.

The two single-receiver runs each settled 1,680,021 bytes and matched
the [earlier digest](#wsl2-results). These trials used synthetic files
and loopback alone. They cover five external clients. The
[sixteen-peer trials](../protocol/adaptive-choking.md#sixteen-candidates)
use Blood peers to check the individual grants.

## Eight qBittorrent receivers

The [eight-receiver trial](../adr/0162-adaptive-eight-receivers.md)
starts eight independent qBittorrent 5.1.4 processes with libtorrent
2.0.12.0, one distinct public v1 job per process. Four upload permits and
a shared 524,288-byte/s ceiling force the jobs to wait for service.

On 27 December 2026 UTC, a Debian 13 x86-64 guest ran tree
`a9ab85a954d9d1fada81f05a8862df1b106ab2fa` with Blood 0.0.22.
All eight jobs were interested and four held permits at 442,368 bytes
sent. A job previously waiting wrote through a reassigned slot by
2,162,688 bytes. All eight jobs had written by the 12,649 ms sample.
Each receiver's 8,388,621 bytes matched its source and passed a fresh
recheck. The settled total of 67,108,968 bytes matched the final live
sample and each job's charge matched its completed sends.

This checks contention across jobs on a shared virtual machine. It does
not measure uncapped throughput or the capacity of a single swarm.

## Sixteen qBittorrent receivers

With [sixteen receivers](../adr/0176-adaptive-sixteen.md), the same four
upload slots share a 1,048,576-byte/s queue limit. The pacing check uses
the measured byte count at that rate. Its 32 KiB bucket and four prepaid
16 KiB blocks stay fixed. A single millisecond of clock rounding adds
1,049 bytes to the allowance.

On 27 December 2026 UTC, Blood 0.0.22 built tree
`80f898b3e502fa183ce7e4a826881151cd6baef9` on a shared Debian 13 x86-64
KVM guest with eight vCPUs, AMD EPYC 9254 and 16 GiB of RAM. Sixteen
qBittorrent-nox 5.1.4 processes with libtorrent 2.0.12.0 used ports
49380–49395 in a loopback-only namespace.

At 720,896 aggregate bytes, sixteen jobs were interested and four held
permits. One of the waiting jobs had written through a reused slot by
4,390,912 bytes. The 21,231 ms sample confirmed all sixteen writers and
all twelve handoffs. Each 8,388,621-byte file matched its source and
passed a fresh `bt recheck`. Each job's charge matched its sends. The
settled sum and the last accepted live sample both reported 134,217,936
bytes. This trial covers sixteen distinct torrents on one daemon.

## Fast negotiation by receiver

At `6ab0aef`, [a disposable Debian 13 x86-64 guest](ssh-gift.md) ran
`adaptive-interop` with Blood 0.0.22. qBittorrent-nox 5.1.4 with libtorrent
2.0.12.0 and Transmission CLI 4.1.1 (`56442e2929`) each produced a
`fast` negotiation row for the `create` case. The probe requires a payload
write from the actual receiver connection. A synthetic handshake alone
cannot satisfy it.

Each run settled 1,680,021 uploaded bytes. Both files matched the source
byte for byte, passed `bt recheck` and had SHA-256
`531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`.
These single-receiver trials did not force a cancellation during a choke.

## Recovery after an adaptive choke

The [recovery relay](../adr/0155-adaptive-receiver-recovery.md) held one
Request from each receiver and released it after Choke. In both runs the
daemon rejected the exact tuple. Four contenders held the four permits.
After Unchoke the relay waited for a newer sample showing the receiver
and three contenders had grants, then forwarded the retry. The returned
block matched the fixture on the same TCP connection.

On a shared Debian 13 x86-64 KVM guest (Linux 6.12.96, AMD EPYC 9254,
8 vCPUs, 12 GiB), Blood 0.0.22 ran each receiver in isolation. Each
received 8,388,621 bytes, matched the source and passed `bt recheck`.
All four contenders transferred data before withdrawing.

| Receiver | First Interested | Retried piece, offset and length | Contender bytes |
| --- | ---: | --- | ---: |
| qBittorrent 5.1.4 / libtorrent 2.0.12 | 2 ms | 28, 65536, 16384 | 204,800 |
| Transmission CLI 4.1.1 (`56442e2929`) | 9,094 ms | 10, 0, 16384 | 208,896 |

With the former five-second cutoff, the daemon disconnected Transmission
after Have None and before the first Interested. Its [interest update loop](https://github.com/transmission/transmission/blob/4.1.1/libtransmission/peer-mgr.cc#L2199-L2220)
can take ten seconds. The bounded admission grace lets this receiver
compete for a permit. Neither trial observed a receiver Cancel. The
relay establishes rejection and retry of a request delivered after
Choke. It cannot establish how the daemon treats requests already queued
at the time of Choke.

## Matching Cancel after Choke

Run `performance adaptive-cancel BT DAEMON INTEROP QBIT TRANSMISSION qbit`
inside the same isolated PID and loopback network namespaces as the
recovery trial. Use absolute paths. Select `transmission` in place of
`qbit` for the second client. [ADR 0166](../adr/0166-adaptive-cancel.md)
specifies the retained Request, Reject and first Piece, plus the two
nonblocking reads that check the order observed by the relay.

On a shared Debian 13 x86-64 KVM guest (Linux 6.12.96, 8 vCPUs, 16 GiB,
AMD EPYC 9254), the qBittorrent-nox 5.1.4 executable with an unmodified
[libtorrent RC_2_0 snapshot](https://github.com/arvidn/libtorrent/tree/8502ff4e33b15268e406deebac381c5be0ba9dc3)
sent a matching Cancel for piece 1, offset 0, length 13. The backup
sent its Piece 4,397 ms after the original Request. The relay forwarded
the Cancel to the daemon, returned the matching Reject, then delivered
the buffered first Piece. The primary sent 16,384 bytes, the backup
sent 13 and the contenders received 102,400. The file matched and
passed a fresh recheck. This measures the order at the relay. It cannot
determine when the receiver processed the Reject.

The snapshot includes the upstream [endgame Cancel fix](https://github.com/arvidn/libtorrent/commit/6637a69859e0afcf50f5b045fb0cf35d6cf95632).
Its API reported 2.0.16.0. To reproduce, check out the pinned commit
with `deps/try_signal` at `105cce59972f925a33aa6b1c3109e4cd3caf583d`.
Build the shared library with Clang 19 and Ninja before entering the
namespace. The unoptimized build tested wire behavior only.

```sh
CC=clang-19 CXX=clang++-19 cmake -G Ninja -S . -B "$ltlib" \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_STANDARD=17 \
  -DCMAKE_CXX_FLAGS_RELEASE="-DNDEBUG -O0 -g0" -DBUILD_SHARED_LIBS=ON
cmake --build "$ltlib" -j 8
```

Prepend that build directory to the isolated child's library path.
Verify with `ldd` that qBittorrent resolves `libtorrent-rasterbar.so.2.0`
there. The trial used Blood 0.0.22 and Artery source tree
`3bcb7ac069a0ac356f52b7f18795ad0ccff4099c`.

Neither packaged client passed the earlier wire trial. With libtorrent
2.0.12.0, qBittorrent requested a duplicate and received the backup
Piece after 4,340 ms. The daemon regranted the slot before the relay
observed a matching Cancel. Transmission CLI 4.1.1 did not request a
duplicate before the regrant. Both failures preceded the additional
daemon-side ordering check. The same-stream recovery results above
are separate.

## WSL2 results

Ubuntu 26.04.1 LTS x86_64 under WSL2 kernel `6.18.58.1-microsoft-standard-WSL2` ran the fixture with Blood 0.0.22 (compiler `#22a8a91f`, store `#97d9c993`). qBittorrent-nox 5.1.4 with libtorrent 2.0.12.0 and Transmission CLI 4.1.1 (`56442e2929`) each received all 1,680,021 bytes over TCP. Both files compared byte for byte, passed `bt recheck` and had SHA-256 `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`. Both daemon runs exited cleanly and settled at exactly 1,680,021 uploaded bytes with no active upload entries.

Transmission handled SIGINT and exited successfully. The one-shot tracker exits after the referral, so the harness allows a longer shutdown window while Transmission tries to send its final announce.

The separate `seed-interop` regression run passed all four uTP cases. qBittorrent received v1, hybrid and v2 torrents, and Transmission received v1.

The harness refused both a host-side invocation and an isolated invocation with a blackhole route in the main IPv4 table. In both cases it exited with code 2 before launching any client.
