# Live private queue handoff

The `private-interop` benchmark includes a `daemon-handoff` case for a synthetic v1 torrent and two independent qBittorrent processes. The queue starts with an empty image and one exact UDP tracker approval. The daemon enables its dedicated TCP listener before downloading, then keeps the tracker registration through verification and seeding. The source sends `stopped` and exits before the benchmark launches the receiver with a fresh profile and empty destination.

The tracker requires a single daemon `started`, then one `completed` with the original wire hash, port, peer ID and UDP key. Before returning the daemon to the receiver, it checks that a TCP handshake carries the peer ID from the original registration and the private listener's reserved flags. The probe requests no payload. qBittorrent receives the referral from the tracker and performs the upload test as a separate process. The benchmark compares both downloaded files byte for byte with the source, runs `bt recheck` on both, checks the receiver's completion, and requires a final daemon `stopped` after receiver completion and shutdown. It compares the tracker-uploaded bytes with the durable queue counter under the 2× budget.

Build and run as described in [Private tracker transfers](../../benchmarks/README.md#private-tracker-transfers). Use the disposable Linux PID and network namespace with only loopback and fresh client profiles. The successful `private,daemon-handoff,qbittorrent,v1` row contains payload bytes, settled upload bytes and the destination SHA-256. The same invocation retains the existing cold daemon cases and standalone uploads.

On Ubuntu 26.04.1 x86-64 under WSL2, Blood 0.0.22 and qBittorrent-nox 5.1.4 verified both 1,680,021-byte copies. The tracker and queue each recorded 1,680,021 uploaded bytes. The recipient SHA-256 was `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`.

This case covers one v1 torrent, a UDP tracker and TCP payload transfer in an isolated namespace. See [ADR 0062](../adr/0062-private-handoff-interop.md).
