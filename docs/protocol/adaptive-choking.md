# Adaptive choking for public TCP seeds

```powershell
./arteryd.exe queue jobs 2 51381 2000 524288 --adaptive-choking
```

Use an explicit public seed bind. Place the switch before any API flags. It can run with `--announce-seeds`. The daemon rejects combinations with `--private-seed` or `--utp-seeds`. A bare port binds to IPv4 loopback.

The listener supports v1 torrents and the v1 identity of hybrid torrents. The handshake advertises [BEP 6 Fast](https://www.bittorrent.org/beps/bep_0006.html). For complete jobs where both peers advertise Fast, the listener sends Have All as its initial availability message. Base [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) peers receive a bitfield. Pure v2 hashes are outside this mode. Pure v2 jobs omit this listener from tracker announcements and take no publication slots when combined with [`--dht-seeds`](dht.md).

A receiver can also start with a v1 magnet. A complete public job negotiates [metadata exchange](../adr/0130-adaptive-metadata.md) with peers offering BEP 10. It sends availability first, then the metadata size and local `ut_metadata` ID. Replies use the peer's current ID even while choked. The sender permits two requests per metadata block in total, including invalid indices. It accepts at most 64 additional extension frames. A new upload turn or handshake cannot reset these limits. Metadata gives no payload credit and requires no payload slot. Partial sharing still requires the original torrent.

Run `interop adaptive-metadata BT DAEMON NEW_DIRECTORY` with absolute executable paths. The fixture verifies a short final block, remapping, the request ceiling, rejection of choked payload requests and byte-for-byte CLI magnet resolution and download. These checks passed on Windows x64 and isolated Linux x86-64 with Blood 0.0.22.

The daemon accepts up to [sixteen TCP candidates](../adr/0145-adaptive-swarm-capacity.md) across public jobs and requests an operating-system listen backlog of four. Peers start choked and become eligible when they send Interested. The listener offers no Allowed Fast pieces because a choked connection has no upload permit. It answers valid choked Fast requests with Reject Request and discards valid choked requests from base peers. Each accepted request is completed synchronously, so a Cancel read after a Piece or Reject Request generates no additional response.

Up to three regular permits favor peers that delivered the most bytes on their previous turn, with longer-waiting peers winning ties. The fourth permit favors the longest-waiting eligible candidate. Once an eligible candidate has waited ten seconds, the oldest eligible waiter takes priority on any free permit. Waiting starts on a transition to Interested or release of the previous permit. Repeated Interested messages leave this timestamp unchanged. A peer that withdraws interest loses its queue position and remains subject to the five-second idle check until it rejoins. Under contention the regular and optimistic turns are eligible for rotation after six and four seconds respectively. A response being paced or written can finish before the choke is sent. The daemon closes a peer that makes no progress during a turn instead of leaving it in the rotation.

Candidates that are draining queued requests or waiting for the rest of a partial frame stay out of permit selection. A worker rejoins selection only after observing an idle socket at a frame boundary.

Handshake input and individual writes have two-second deadlines. The usual idle allowance is five seconds. A Fast peer that sends a valid Have None within that window has up to twelve seconds from admission to send its first interest decision. Neither keepalives nor repeated Have None frames extend it. The first Interested or Not Interested consumes the allowance. An interested candidate can wait up to 30 seconds for another turn. See [ADR 0154](../adr/0154-adaptive-first-interest.md). Started frames keep the existing ten-second frame deadline. Each upload uses verified pieces and the existing queue and job rate controls, durable ratio reservations and cooperative stop checks. Completed TCP writes count toward the selection score and upload counters. TCP writes alone cannot establish that a receiver saved the bytes.

## Share verified pieces during a download

```powershell
./arteryd.exe queue jobs 2 51381 2000 524288 --adaptive-choking --share-verified
```

The default listener serves complete jobs only. The extra switch allows
a public v1 or hybrid queue download with explicit TCP peers to share
pieces from its current attempt. Peers learn which pieces this listener
already has. The switch does not add discovery sources or announce the
incomplete job as a seed. Private, tracker, proxy, DHT, PEX, local
discovery and uTP download routes are excluded.

The worker hashes existing data again at startup even if a fast-resume
checkpoint is available. It publishes up to four in-memory inventories,
one for each eligible worker. Each takes at most 50,000 bytes for 400,000
pieces. The inventory includes only wanted, verified pieces. Pieces span
file boundaries, so a selected piece can include bytes from adjacent
files.

The first message after the handshake is a Bitfield, including on Fast
connections. A connection keeps that subset until it closes. Reconnect
to see newly verified pieces. A Fast request outside the advertised
subset receives Reject Request. A base peer making that request loses
the connection. The sender checks the whole piece before serving from
its one-piece cache.

Pause, removal, shutdown and the end of the download attempt revoke
access. A stalled write rechecks access before each retry. A short
write retains the block's full quota charge. The delivered counter
advances only for complete block frames. Bytes already accepted by the
socket can still reach a receiver. See [ADR 0106](../adr/0106-verified-partial-uploads.md).

Use a fresh directory for each trial.

```powershell
$partial = Join-Path ([System.IO.Path]::GetTempPath()) ("artery-partial-" + [guid]::NewGuid())
./interop.exe partial-upload ./bt.exe ./arteryd.exe $partial
```

The process fixture checks default denial, opt-in delivery of an
8,192-byte block, unavailable requests and revocation. Separate Fast and
base peer trials compare a valid preload with one changed outside the
requested range after the Bitfield was sent. A corrupt piece must
produce no block and no charge while the download attempt remains live.

## Contention fixture

Use the [README builds](../../README.md#build) for `bt`, `arteryd` and `interop`. The fixture creates an isolated queue, a synthetic payload and an ephemeral loopback listener. It runs the daemon in a separate process.

```powershell
blood test -k 'adaptive choking' --timeout 30
$fixture = Join-Path ([System.IO.Path]::GetTempPath()) ("artery-choking-" + [guid]::NewGuid())
./interop.exe adaptive-choking ./bt.exe ./arteryd.exe $fixture
```

Six interested peers check received payload against the source and record choke and unchoke messages. The fixture also connects a silent socket and a peer that pipelines a complete request and a partial request immediately after Interested. Another peer verifies a block while the partial request waits. The fixture checks that both stalled sockets close, samples the four-slot ceiling and compares observed payload against the daemon's accounting after graceful shutdown.

Once a peer has received verified bytes and is choked again, it waits for further activity only through the eight-second observation window. A quiet socket at that point has no response outstanding. Each peer must still receive a first block before the 15-second deadline. An incomplete frame, an unexpected opcode or a wrong offset fails the fixture. A failed read reports the peer, elapsed time, state and verified bytes.

The fixture starts a separate daemon for the Fast and active shutdown checks. The synthetic Fast peer checks the reserved bits, initial Have All, the echoed choked request tuple and the absence of duplicate responses to Cancel. It then stops the daemon while the peer holds an upload permit after receiving one verified block, verifies connection closure and accounts for the 4,096-byte block separately from the contention run.

Run `interop adaptive-shutdown BT DAEMON NEW_DIRECTORY` to exercise
shutdown under the minimum shared rate of 32,768 bytes per second.
Sixteen connections include eight Fast peers. Each of the four unchoked
peers must verify a 4,096-byte block before asking for 16,384 bytes.
A single fresh sample must show all sixteen interested, four granted
and four waiting for credit. The fixture checks that even a bucket
started at the first Interested could not earn the next block before
the stop marker was written. It allows two seconds total for socket
closure and a successful process exit. Received, settled and charged
bytes must still match the total observed before stop.

Use the opt-in full-capacity run with a fresh fixture directory to fill all sixteen candidate positions with eight Fast and eight base peers.

```powershell
$fullFixture = Join-Path ([System.IO.Path]::GetTempPath()) ("artery-choking-full-" + [guid]::NewGuid())
./interop.exe adaptive-choking ./bt.exe ./arteryd.exe $fullFixture --full-capacity
```

The fixture first makes just one peer interested. Its Unchoke and
the daemon's optimistic grant must agree before the others join. Within
four seconds of observing the first wire grant, a fresh sample must show
sixteen active and interested peers and four permits. Before six seconds
elapse, the first peer must yield and a fifth peer must verify a block
while the three regular holders keep their grants. The full exchange has a
30-second budget. A productive peer at the end of the queue can receive
its first permit at 24 seconds, leaving time for a block and the final
300 ms quiet interval.

The fixture counts outstanding grants from Choke and Unchoke messages, checks the four-grant ceiling immediately during the first four seconds and samples the daemon's upload activity. After the first rotation can occur, it allows under 300 ms for both sides of a cross-socket handoff to arrive. The peak counts reconciled grants. This detects sustained overlap but cannot rule out briefer overlap during rotation. The initial rejection probe and the post-choke probe have separate offsets that no regular request uses. It verifies a block on every socket and requires a peer to receive another verified block after a wire choke and unchoke.

The startup probes check matched Fast rejections and silent drops for base peers. After a Fast peer receives a rotation choke, it briefly withdraws interest to exclude a regrant, sends a separate request, checks its matching rejection and re-enters contention. The fixture services partial frames incrementally under a monotonic deadline, drains pending replies, and watches for extra responses before stopping the daemon. The persisted total must equal the verified Piece payload. The existing hybrid quota checks separately exercise finite ratio and connection limits.

Two runs on Windows 11 x64 with Blood 0.0.22 (`#bf91a928`, store `#97d9c993`) and the bundled synthetic `-AC0001-` peers each verified and settled 569,344 bytes across six receivers. Each run observed nine unchokes, three chokes and a peak of four upload slots. The last receiver got its first block at 8,145 ms and 8,221 ms respectively. Both stalled sockets closed. After each restart with a lower ratio cap, the daemon refused a new seed handshake and preserved the settled total.

On the same platform, a separate `bt get` process fetched the full 524,288-byte source from the adaptive listener. The two files had the same SHA-256 digest.

### Verification at `0847c7d`

The same source passed three runs of each fixture on Windows 11 x64
and three on Debian 13 x86-64. Each trial used fresh synthetic files
and a separate daemon. Linux ran in a loopback-only namespace on a
shared ssh.gift KVM guest with six online CPUs and 9,950 MiB RAM.

| Trial | Windows | Linux |
| --- | --- | --- |
| Full capacity | All twelve peers received verified blocks in each run | All twelve peers received verified blocks in each run |
| Shutdown with four pending requests | 505, 534, 506 ms | 995, 516, 1,000 ms |
| Partial upload, both peer modes | 4,096 bytes from each unchanged piece and zero after corruption | 4,096 bytes from each unchanged piece and zero after corruption |

All six shutdowns closed twelve connections and settled exactly 16,384
bytes with no extra blocks. All six capacity runs observed the optimistic
handoff while the three regular grants remained in place. These are
functional checks on loopback. They do not measure WAN throughput.

## Admission across jobs

Run `interop adaptive-admission BT DAEMON NEW_DIRECTORY` with the
same builds. The fixture opens one socket per completed public job.
It waits for a common activity sample showing every candidate, sends a
seventeenth handshake and checks for 500 ms of silence. After one held
socket closes, the queued connection must complete its handshake and
deliver a matching 4,096-byte block. The fixture requests cooperative
shutdown, checks socket closure, settled bytes per job and removal of
live activity.

The optional count must match the daemon under test. The current daemon
admits sixteen candidates. Use `8` or `12` only when reproducing the
historical comparisons below with their corresponding daemon builds.

### Observations on 26 December 2026

At tree `ba948601b720a8486853d39b542a102da7213408` the single-job
full-capacity run timed out once on Windows and twice on Linux. All three
runs observed twelve interested candidates and four permits. With only
the optimistic lane serving newcomers, eight waiters could need 32 seconds.
The [ten-second priority rule](../adr/0104-adaptive-candidate-limit.md#long-waits)
keeps the same 24-second fixture deadline and 30-second inactivity limit.

At `0374264`, the same fixture passed twice on Windows 11 x64
(372,736 bytes each) and three times on Linux x86-64 (372,736,
372,736 and 286,720 bytes). Every run checked all twelve recipients,
recovered at least one choked peer and settled all verified bytes.
Both systems also passed the six-peer run. On Windows the distinct-job
trial stopped in 348 ms with the expected 4,096 bytes settled.

The Linux measurements used separate [ssh.gift](../compatibility/ssh-gift.md)
Debian 13 KVM guests on shared hardware, kernel 6.12.96+deb13-amd64,
AMD EPYC 9254, four available CPUs and 7,946 MiB RAM. Blood 0.0.22
built the CLI, daemon and fixture with `--dev`. Each row uses the first
daemon sample after the fixture printed its PID at saturation. The high
water column is the maximum observed `VmHWM` through shutdown. Sample
`/proc/PID/status` and count links in `/proc/PID/fd` at roughly 70 ms
intervals while the executable matches the test daemon.

| Candidates | Threads | Open descriptors | RSS KiB | High water KiB | Stop ms |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 8 | 14 | 54 | 11,516 | 11,608 | 870 |
| 8 | 14 | 54 | 11,360 | 11,516 | 888 |
| 8 | 14 | 54 | 11,488 | 11,712 | 882 |
| 12 | 18 | 78 | 12,228 | 12,324 | 890 |
| 12 | 18 | 78 | 11,788 | 14,116 | 889 |
| 12 | 18 | 78 | 11,912 | 12,072 | 890 |

The eight-candidate comparison used the admission fixture from `8da88bd`
on `51e9568`, tree `2248966dfa69e7ca83361515be9ddc6840d1c7b2`.
The sampler failed to open the second output log after the first
successful run. Precreating each log on a replacement guest completed
the two remaining trials. Every completed trial settled 4,096 bytes.
These small, idle jobs exercise socket admission and shutdown. The
measurements exclude large metainfo and four active piece caches.

## Sixteen candidates

On 27 December 2026 UTC, two more Debian 13 x86-64 KVM guests had
the same CPU model, kernel, RAM and four available CPUs as the earlier
Linux runs. Blood 0.0.22 built development binaries. The first guest
ran tree `2f3bf5f3cf1b2fd7f7789fad4b22310465c5ed75` with sixteen
separate jobs. Each trial admitted the queued seventeenth handshake
after a connection closed and settled exactly 4,096 bytes. With four
paced writers instead, each shutdown closed all sixteen sockets and
settled 16,384 bytes without sending another block.

| Run | Idle RSS KiB | Idle high water KiB | Idle stop ms | Paced stop ms |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 19,380 | 19,600 | 894 | 998 |
| 2 | 13,140 | 13,424 | 887 | 981 |
| 3 | 13,312 | 13,532 | 867 | 982 |

The first guest also passed three full-capacity transfers, but the
sampler missed the daemon at startup. On the second guest, tree
`5ad1902b8bd6d88363b20c4c47a724f13280a1c2` printed the daemon PID
when all sixteen peers were interested and four grants were active.
Use that PID to sample the same process counters as above until exit.
Each trial used a single job with eight Fast and eight ordinary peers.

| Run | First RSS KiB | High water KiB | Samples | Verified and settled bytes | Recovered peers |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 14,680 | 24,748 | 266 | 544,768 | 3 |
| 2 | 14,636 | 22,180 | 199 | 421,888 | 1 |
| 3 | 14,488 | 22,276 | 211 | 454,656 | 2 |

Idle and active samples peaked at 22 threads and 102 file descriptors.
Every full-capacity test observed the optimistic handoff while three
regular grants stayed active. All sixteen peers verified blocks and
the wire count peaked at four grants. These shared-guest measurements
describe the fixture's footprint. They exclude large torrents and WAN
delays.

On Windows 11 x64 the first tree passed all three modes. Two more
runs used the PID-reporting fixture with the first tree's daemon and
CLI. They settled 454,656 and 544,768 bytes under contention. Paced
shutdown took 517 and 1,006 ms and admission shutdown took 332 and
317 ms.
