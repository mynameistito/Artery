# Adaptive choking for public TCP seeds

```powershell
./arteryd.exe queue jobs 2 51381 2000 524288 --adaptive-choking
```

Use an explicit public seed bind. Place the switch before any API flags. It can run with `--announce-seeds`. The daemon rejects combinations with `--private-seed` or `--utp-seeds`. A bare port binds to IPv4 loopback.

The listener supports v1 torrents and the v1 identity of hybrid torrents. The handshake advertises [BEP 6 Fast](https://www.bittorrent.org/beps/bep_0006.html). When both peers advertise Fast, the listener sends Have All as its initial availability message. Base [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) peers receive a bitfield. Supply a torrent to the receiver. Pure v2 hashes and metadata exchange are outside this mode. Pure v2 jobs omit this listener from tracker announcements and take no publication slots when combined with [`--dht-seeds`](dht.md).

The daemon accepts up to eight TCP candidates across public jobs and requests an operating-system listen backlog of four. Peers start choked and become eligible when they send Interested. The listener offers no Allowed Fast pieces because a choked connection has no upload permit. It answers valid choked Fast requests with Reject Request and discards valid choked requests from base peers. Each accepted request is completed synchronously, so a Cancel read after a Piece or Reject Request generates no additional response.

Up to three regular permits favor peers that delivered the most bytes on their previous turn, with longer-waiting peers winning ties. The fourth permit favors the longest-waiting interested candidate. Under contention the regular and optimistic turns are eligible for rotation after six and four seconds respectively. A response being paced or written can finish before the choke is sent. The daemon closes a peer that makes no progress during a turn instead of leaving it in the rotation.

Candidates that are draining queued requests or waiting for the rest of a partial frame stay out of permit selection. A worker rejoins selection only after observing an idle socket at a frame boundary.

Handshake input and individual writes have two-second deadlines. A peer that remains uninterested or unproductive has a five-second allowance, and an interested candidate can wait up to 30 seconds for another turn. Started frames keep the existing ten-second frame deadline. Each upload uses verified pieces and the existing queue and job rate controls, durable ratio reservations and cooperative stop checks. Completed TCP writes count toward the selection score and upload counters. TCP writes alone cannot establish that a receiver saved the bytes.

## Contention fixture

Use the [README builds](../../README.md#build) for `bt`, `arteryd` and `interop`. The fixture creates an isolated queue, a synthetic payload and an ephemeral loopback listener. It runs the daemon in a separate process.

```powershell
blood test -k 'adaptive choking' --timeout 30
$fixture = Join-Path ([System.IO.Path]::GetTempPath()) ("artery-choking-" + [guid]::NewGuid())
./interop.exe adaptive-choking ./bt.exe ./arteryd.exe $fixture
```

Six interested peers check received payload against the source and record choke and unchoke messages. The fixture also connects a silent socket and a peer that pipelines a complete request and a partial request immediately after Interested. Another peer verifies a block while the partial request waits. The fixture checks that both stalled sockets close, samples the four-slot ceiling and compares observed payload against the daemon's accounting after graceful shutdown.

The fixture starts a separate daemon for the Fast and active shutdown checks. The synthetic Fast peer checks the reserved bits, initial Have All, the echoed choked request tuple and the absence of duplicate responses to Cancel. It then stops the daemon while the peer holds an upload permit after receiving one verified block, verifies connection closure and accounts for the 4,096-byte block separately from the contention run.

Use the opt-in full-capacity run with a fresh fixture directory to fill all eight candidate positions with four Fast and four base peers.

```powershell
$fullFixture = Join-Path ([System.IO.Path]::GetTempPath()) ("artery-choking-full-" + [guid]::NewGuid())
./interop.exe adaptive-choking ./bt.exe ./arteryd.exe $fullFixture --full-capacity
```

All eight peers remain interested during contention. The fixture samples the four-permit ceiling, verifies a block on every socket and requires a peer to receive another verified block after a wire choke and unchoke. Initial choked requests use a separate offset. Fast peers must receive matching Reject Request frames and base peers must receive no response to those requests. A request in flight at a choke can be discarded for a base peer, while a Fast peer must receive its matching response. The fixture drains outstanding requests before stopping the daemon and checks that the persisted upload total equals the verified Piece payload.

Two runs on Windows 11 x64 with Blood 0.0.22 (`#bf91a928`, store `#97d9c993`) and the bundled synthetic `-AC0001-` peers each verified and settled 569,344 bytes across six receivers. Each run observed nine unchokes, three chokes and a peak of four upload slots. The last receiver got its first block at 8,145 ms and 8,221 ms respectively. Both stalled sockets closed. After each restart with a lower ratio cap, the daemon refused a new seed handshake and preserved the settled total.

On the same platform, a separate `bt get` process fetched the full 524,288-byte source from the adaptive listener. The two files had the same SHA-256 digest.
