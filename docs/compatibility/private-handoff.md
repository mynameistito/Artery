# Live private queue handoff

The `private-interop` benchmark includes `daemon-handoff` cases for synthetic v1, v2 and hybrid torrents. Each case uses two independent qBittorrent processes. The queue starts with an empty image and one exact UDP tracker approval. The daemon enables its dedicated TCP listener before downloading, then keeps the tracker registration through verification and seeding. The source sends `stopped` and exits before the benchmark launches the receiver with a fresh profile and empty destination.

A verified image can be complete before the daemon is permitted to serve it. The daemon reports `seeding` for a private job only after installing the matching upload authorization. While registration is pending, the job remains in discovery and ignores peer hints in zero-left replies.

The tracker requires a single daemon `started`, then one `completed` with the original wire hash, port, peer ID and UDP key. Before returning the daemon to the receiver, it checks that a TCP handshake carries the peer ID from the original registration and the private listener's reserved flags. The probe requests no payload. qBittorrent receives the referral from the tracker and performs the upload test as a separate process. The benchmark compares both downloaded files byte for byte with the source, runs `bt recheck` on both, checks the receiver's completion, and requires a final daemon `stopped` after receiver completion and shutdown. It compares the tracker-uploaded bytes with the durable queue counter under the 2× budget.

The benchmark waits for the completed queue image and the daemon's `seeding` phase before retiring the source. It sends SIGTERM to qBittorrent and checks for a clean exit. After the receiver stops, the daemon has up to 15 seconds to settle upload accounting. A separate 30-second deadline starts at the shutdown request to allow an in-flight UDP refresh, upload drain and terminal announce. Both deadlines are enforced even when the files already match.

Build and run as described in [Private tracker transfers](../../benchmarks/README.md#private-tracker-transfers). Use the disposable Linux PID and network namespace with only loopback and fresh client profiles. Use `performance private-handoff BT DAEMON INTEROP QBIT TRANSMISSION` with the same absolute paths and namespace to run only these cases. Each `private,daemon-handoff,qbittorrent` row contains payload bytes, settled upload bytes and the destination SHA-256. The full `private-interop` invocation retains the existing cold daemon cases and standalone uploads.

The opt-in `performance private-transmission-handoff BT DAEMON INTEROP QBIT TRANSMISSION`
case uses two Transmission CLI 4.1.1 processes and one live Artery registration
on a private v1 torrent.
The UDP tracker and source referral use IPv4 loopback. Its receiver referral
and TCP identity probe use `192.0.2.20` on the same isolated loopback device.
Transmission runs TCP-only with DHT, PEX, local peer discovery and port
forwarding disabled. The benchmark sends SIGINT to each client and requires
both a clean exit and the appropriate stopped announce. A zero-left update
can precede the explicit receiver completed event. The test requires that event
along with both byte comparisons and both metainfo rechecks. A passing run
emits a `private,daemon-handoff,transmission,v1` row with the same fields.
See [ADR 0075](../adr/0075-private-transmission-handoff.md).
On 26 December 2026 the [isolated Debian 13 guest](ssh-gift.md) ran this case at `de41d96`. Both Transmission 4.1.1 processes exited successfully after SIGINT, in 15,243 and 15,345 ms. Both copies matched the 1,680,021-byte source and passed recheck. The tracker and the daemon's durable counter each recorded 1,680,021 bytes uploaded. The receiver SHA-256 was `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`. The separate download, cold upload and standalone upload cases also passed.

On 26 December 2026 the [isolated Debian 13 guest](ssh-gift.md) ran all three trials with qBittorrent-nox 5.1.4 and libtorrent 2.0.12. Each trial compared and rechecked two 1,680,021-byte files. The SHA-256 of every receiver copy was `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`.

### Concurrent private handoffs

On 27 December 2026 UTC, two independent loopback namespaces on one
shared ssh.gift KVM guest ran `private-handoff` twice and
`private-transmission-handoff` four times. qBittorrent 5.1.4 with
libtorrent 2.0.12 completed six v1, v2-only and hybrid cases. Transmission
CLI 4.1.1 completed four v1 cases. All ten recipients verified 1,680,021
bytes with SHA-256 `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`.
Each case used a separate queue and fresh profiles. The clients did
not share a swarm.

The guest ran Debian 13 x86-64 on eight virtual CPUs reporting AMD EPYC
9254 and 11,966 MiB of memory. Blood 0.0.22 built tree
`1d7c4def4973db3992bc2b243b8d7016ab231904` with `--dev`.
The 488-second session included setup and builds.

### Split run on disposable guests

On 26 December 2026 UTC, three separate [isolated Linux guests](ssh-gift.md#independent-peers) verified source tree `54363719b21c9fc6a098376074379e0af01bfdbb` before the case selectors landed in `1a9fc4a`. Each guest had four available CPUs and 8 GiB of configured memory. The fixtures used local routes to two documentation addresses on loopback, a fresh profile per client and no external interfaces. All three sessions exited successfully.

| Commands under `performance` | Verified transfers | Session seconds including setup |
| --- | ---: | ---: |
| `private-upload` | 4 | 120 |
| `private-daemon` | 8 | 624 |
| `private-handoff` and `private-transmission-handoff` | 4 | 218 |

Each group covered qBittorrent-nox 5.1.4 with libtorrent 2.0.12.0 for v1, v2 and hybrid and Transmission CLI 4.1.1 for v1. The middle group paired one queue download with one daemon upload for each client and format. The handoffs required the primary and secondary tracker checks below. All logical copies matched the same 1,680,021-byte source and SHA-256 above. For v2, qBittorrent as receiver counted 1,687,552 bytes including block padding.

Two earlier attempts to run the combined matrix were incomplete. The job at `2e3a9de` reached the useful-work deadline and the connection at `85b3449` ended after four rows. Results printed during timeout cleanup are excluded.

### Earlier handoff observations

| Format | Receiver's first bytes left | Tracker and durable upload count | Secondary announces |
| --- | ---: | ---: | ---: |
| v1 | 1,680,021 | 1,680,021 | 0 |
| v2 | 1,835,008 | 1,687,552 | 0 |
| Hybrid | 1,680,021 | 1,680,021 | 5 |

At `f2ad557` the independent rerun observed the same byte and announcement counts. Two of the five hybrid secondary announces came from the receiver. The v2 receiver reported 1,687,552 downloaded bytes, exactly 103 blocks of 16 KiB. Its rechecked file contained 1,680,021 bytes. A later standalone hybrid upload timed out in that batch.

The original v2 run rejected the receiver's first announce. The pinned libtorrent [aligns v2 files to piece boundaries](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/file_storage.cpp#L945-L972) and [computes bytes left from the total span](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/torrent.cpp#L4639-L4661). The tracker now permits only the original length or, for metainfo with a v2 tree, the exact piece-aligned length on that first receiver announce. On a subsequent run at `de41d96`, the v2 receiver announced 1,687,552 downloaded bytes at completion. This is the exact end of its final 16 KiB block. The tracker previously rejected that value. The test now accepts this specific alignment for the designated external receiver of a single-file v2-only torrent and checks the settled upload covers the completion count. File comparisons always use the original size.

On Ubuntu 26.04.1 x86-64 under WSL2, Blood 0.0.22 and qBittorrent-nox 5.1.4 verified both 1,680,021-byte copies. The tracker and queue each recorded 1,680,021 uploaded bytes. The recipient SHA-256 was `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`.

For v2-only torrents the daemon uses the first 20 bytes of the SHA-256 info hash. The hybrid trial requires the original v1 registration throughout. The pinned trial now requires a secondary announce from the active qBittorrent receiver. Publisher announcements alone cannot satisfy this check. The tracker returns neither peers nor primary swarm counts on that key. A daemon announce using the other key fails the trial. See [ADR 0062](../adr/0062-private-handoff-interop.md) and [ADR 0071](../adr/0071-private-handoff-formats.md).
