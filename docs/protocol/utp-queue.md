# Queued uTP downloads and seeding

Use a private queue directory, a non-private torrent and an explicit numeric peer running a uTP seed. In the first terminal, start the seed with its verified image.

```powershell
bt utp-seed sample.torrent source.bin 51378
```

In a second terminal, add the torrent, select uTP and start the daemon.

```powershell
bt queue jobs init
$id = bt queue jobs add sample.torrent 51378
bt queue jobs transport $id utp
arteryd queue jobs
```

Run `bt queue jobs transport $id` to see the saved mode. New jobs and older records without a transport field use TCP. `bt queue jobs transport $id tcp` switches back. A change saves the mode and a new revision in one update. A paused job stays paused. An active job stops its current transfer and runs the new revision when scheduled.

The job uses its saved protocol for all configured peers and retries. It does not try TCP if uTP fails or try uTP if TCP fails. A bare port means IPv4 loopback. IPv6 loopback takes the form `[::1]:51378`. A direct job contacts only its saved numeric peer addresses. A [DHT job](dht.md#persistent-queue-jobs) repeats the approved loopback lookup and uses uTP for the returned peers. Magnet admission still needs TCP metadata. Incoming uTP connections require the separate sharing option below.

Use `bt queue jobs pause $id` and `bt queue jobs resume $id` to pause and resume. Use `bt queue jobs stop` for daemon shutdown. Resume verifies existing pieces or uses the queue's authenticated checkpoint when enabled. The normal storage policy, selection, priorities, download limit and `live` sampling apply. Each uTP peer owns at most one piece and requests one block at a time. When the peer disconnects, an incomplete piece is fetched again from an eligible peer or on retry.

Import a queue deny list with `bt queue jobs filter-import RULES` while the daemon is stopped. The daemon applies the filter to uTP and TCP peer candidates before opening download sockets. Standalone transfers accept the same rules with `bt --ip-filter RULES utp-get TORRENT NEW_IMAGE PEER` and `bt --ip-filter RULES utp-seed TORRENT IMAGE BIND_ADDRESS`. The seed ignores blocked numeric IPv4 and IPv6 sources before replying to their SYN. These uTP modes exclude private torrents.

See [uTP transfers](utp.md) for the BEP 29 transport limits.

## Serving completed jobs

Run `arteryd queue jobs 2 51378 2000 524288 --utp-seeds` to share completed public jobs on TCP and UDP at 127.0.0.1 port 51378. Use `[::1]:51378` to serve IPv6 loopback. Both binds must succeed. The daemon keeps two TCP slots and two uTP slots with a common 512 KiB/s upload limit and a per-job ratio cap of 2.000 in this example. Omit `--utp-seeds` for four TCP slots. You can combine it with `--announce-seeds` before the API flags.

One reader routes packets to two independent uTP workers by source address, port and connection ID. Each worker has room for 32 incoming datagrams. A new peer may need to retry when both slots are busy. The daemon checks the source against the IP filter before allocating a slot. It then uses the same public job and file checks as for TCP. A known info hash grants access to an eligible image. Use an address and network you trust.

An IPv4 worker that detects a smaller path after promotion lowers its own payload ceiling. Its fragmentation retry shares the socket send lock with both workers. A failed socket option restore closes the shared endpoint to further I/O. [uTP flow control](utp-flow.md#ipv4-path-size-discovery)

The upload sample includes `transport` as `tcp` or `utp`. uTP records a payload frame when it is acknowledged. Rate and ratio limits count padding sent on the wire, including implicit zeros requested for a final v2 block. A ratio of exactly 1.000 can therefore be too small for one full copy. The daemon retains charges for a send that might have been partially delivered.

## Verified coverage

- The `queue-sharing` fixture exercises a failed bind, concurrent TCP and uTP copies with a 4 MiB [verified read cache](../adr/0136-upload-read-cache.md) per active sender, live transport samples, a shared rate cap, persistent ratio accounting, shutdown during an incomplete handshake, IPv6 hybrid magnet download and rejection of filtered SYN packets. The restart and IPv6 cases use the default single piece.
- On Ubuntu 26.04 under WSL2, qBittorrent-nox 5.1.4 received v1, hybrid and v2 torrents over uTP. Transmission 4.1.1 received v1. Every 1,680,021-byte file matched with `cmp`, SHA-256 and `bt recheck`. The v2-only qBittorrent transfer requested 1,687,552 bytes including implicit padding. All clients ran in disposable Linux namespaces with a single loopback interface. Transmission initially stalled at zero peers with 127.0.0.1. Two documentation addresses and a local-only route on that same interface allowed it to select a source.

- On Windows 11 Pro x64 with Blood 0.0.22, separate Artery CLI and daemon processes transferred a 1,048,589-byte v1 image over IPv6 loopback. The daemon paused after verifying 262,144 bytes, stopped, and rebuilt the missing status snapshot on restart. The resumed seed supplied the remaining 786,445 bytes. `bt recheck` and a direct byte comparison passed. The source and destination SHA-256 was `d264589da51ba56480c425581dcb137647bac2fb60dc922f046cb3b324876a51`.
- On IPv4 loopback, the daemon reached the configured storage ceiling before dialing, then downloaded the two selected v2 files after that ceiling was cleared. It fetched the high-priority piece first. Both exported files matched the fixture, and the seed reported 524,288 bytes sent.
- A TCP-only loopback endpoint led to a uTP retry without a TCP connection. The daemon stopped during the next UDP handshake. A filtered standalone download was refused before creating an output file. Native tests also cover a blocked IPv6 SYN, a corrupt piece, and old job records.

The queued path was tested with Artery peers on loopback. The existing standalone guide records separate Transmission coverage.

## Hybrid magnet regression

Run `interop routed-magnet ABSOLUTE_BT_PATH NEW_ABSOLUTE_DIRECTORY 4` and repeat with an unused directory and `6`. The fixture starts two local [BEP 5 nodes](https://www.bittorrent.org/beps/bep_0005.html), restarts the entry node with only its saved routing table and adds a [mixed magnet](https://www.bittorrent.org/beps/bep_0009.html) through that node. A separate process serves the hybrid metadata. After those three processes exit, the test pauses the job, switches it to uTP, resumes against a UDP seed at the saved peer address, and stops the queue gracefully. It compares the entire image, runs a second metainfo recheck and checks that the configured 256 KiB/s cap delays completion.

Both address families passed on Windows 11 x64 with 870,015 synthetic bytes and Blood 0.0.22. This case uses TCP to resolve metadata and uTP to fetch the payload.
