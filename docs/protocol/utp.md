# uTP transfers

Use a non-private torrent and a verified source image. Start the seed in one terminal and run the download in a second terminal.

```powershell
bt utp-seed sample.torrent payload.bin 51378
bt utp-get sample.torrent copy.bin 51378
bt recheck sample.torrent copy.bin
```

A bare port uses IPv4 loopback. Numeric addresses such as `[::1]:51378` are also accepted. The seed binds the supplied UDP address and serves one peer. Its listener waits up to 30 seconds for a SYN. After sending data, the seed closes when the peer reports all pieces or withdraws interest. `utp-get` requires a new output path and accepts one to eight distinct comma-separated endpoints for a torrent or magnet. Both commands refuse private torrents. The seed checks the source before listening and verifies each cached piece before sending it. The downloader verifies and syncs each complete piece, then rechecks the image. An interrupted or failed download may leave a partial image.

The BEP 29 version 1 transport carries BitTorrent handshakes, bitfields and block messages. It uses cumulative and selective acknowledgements, a bounded reorder buffer, retransmission with backoff, advertised receive windows and delay-based congestion control. Datagram input is capped at 1,500 bytes, the receive buffer at 64 KiB and outstanding sends at 32 packets. The transport allows ten seconds per handshake phase, peer-wire frame or write. The downloader holds its socket briefly after closing to acknowledge retransmitted FIN packets.

Some magnet receivers close the connection after fetching the info dictionary. Run
`bt utp-seed sample.torrent payload.bin 51378 --metadata-reconnect` to
allow [one follow-up connection](../adr/0098-utp-metadata-reconnect.md).
After a clean close with a metadata block sent and no payload sent, the
seed waits up to 12 seconds for a new connection ID from that same IP
address and port. It checks the filter and handshake again. The original
command still exits when the first session ends.

## Download from both transports

```powershell
bt dual-get sample.torrent new.bin 51378 51379
bt dual-resume sample.torrent partial.bin 51378 51379
bt queue jobs add-dual sample.torrent 51378 51379
```

Supply a public torrent file, then a comma-separated TCP list and a
comma-separated uTP list. Each list needs at least one endpoint. The two
lists can contain at most eight entries together. [Both transports](../adr/0229-concurrent-tcp-utp.md)
share one piece picker, so a peer on either transport can supply missing
pieces. A peer is contacted only over its listed transport. A standalone
IP filter can exclude an entire list if another destination is allowed.

[Queued transfers](../adr/0230-queued-dual-transfers.md) require distinct
endpoints across both lists and reject blocked destinations at admission.
Pause, recheck and restart keep the same lists. Transport switching and
single-list peer edits are unavailable for these jobs.

## Verified coverage

- Blood 0.0.22 on Windows 11 Pro x64. Separate Artery processes transferred 700,013 bytes in three pieces for v1, v2 and hybrid torrents. v1 and hybrid used IPv4 loopback, and v2 used IPv6 loopback. Both processes exited successfully for each transfer. Direct byte comparisons and `bt recheck` passed.
- Blood 0.0.22 on Ubuntu 26.04.1 WSL2. Artery and Transmission 4.1.1 (56442e2929) transferred a 700,013-byte v1 torrent in both directions. The test used an isolated network namespace with only the loopback interface and a local tracker fixture for the Transmission download. Both Artery commands exited successfully. The originals and downloaded files matched by `cmp`, SHA-256 and `bt recheck`.
- Native Blood tests cover sequence wrap, reordered and duplicate packets, stale and future ACKs, selective ACK accounting, receive-window bounds, congestion response, malformed datagrams and corrupt piece rejection. The IPv4 loopback proxy injects a wrong source and connection ID, drops the first handshake reply, drops and duplicates data, and drops the first acknowledgement of the seeder's FIN.

## Limits

With one peer, `utp-get` requests one block at a time. [Multiple peers](../adr/0206-standalone-utp-swarm.md) share one picker and can supply different pieces. Run `bt utp-resume sample.torrent copy.bin 51378,51379` to rehash the existing image, keep valid pieces and fetch missing or corrupt ones. See [metadata exchange](utp-metadata.md) and [daemon support](utp-queue.md) for magnets, resume and seeding. The transport caps the outgoing payload at 1,200 bytes and supports [zero-window recovery, size reduction and bounded native IPv4 path discovery](utp-flow.md). WAN fairness, long-haul behavior and route changes after discovery remain unverified.
