# Architecture

The CLI, daemon and desktop are separate entry points. Each links the Blood engine directly. Closing the inspector cannot interrupt a daemon transfer. No RPC connection exists between them.

## Data flow

1. The operator supplies filesystem paths. The reader checks the open descriptor size before allocating. The scanner checks dictionary ordering, depth, node budget, decimal encoding and bounds. Span offsets retain exact encoded bytes.
2. The v1 decoder rejects mixed layouts and derives the swarm identifier from the original info slice. Torrent owns its hashes. The name never becomes a filesystem path.
3. The receiver connects to one loopback port, validates the handshake and requests one block at a time. The piece buffer becomes eligible for disk only after digest verification. Each completed piece is synced. A second read verifies the destination.
4. Recovery treats the previous file as read-only. Reuse stops at the first missing or corrupt piece. Exclusive creation keeps prior data intact. Recovery costs another file and a linear read.
5. The headless service reads a trusted JSON Session and rechecks before listening. Its poll loop owns the listener. Each accepted connection owns one cached verified piece, and failure ends that peer session. The desktop runs local inspection and rechecking synchronously.

## Boundaries

Bencode, metainfo decoding and magnet parsing use no host services. Disk functions request Fs. Peer and tracker I/O request Net, Poll and Random. The entry points supply host services and map expected failures to exit codes or UI messages. The first-party UI dependency is isolated to desktop. See [ADR 1](docs/adr/0001-blood.md).
