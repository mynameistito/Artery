# Exercise the IPv4 DHT receiver on a distinct loopback address

[ADR 0135](0135-ipv4-dht-default-profile.md) requires a genuine peer
announcement and a connection to the advertised endpoint. Keep the seed
on `127.0.0.1:49375`. Its existing `bt dht-seed` path sends a real
[BEP 5 announcement](https://www.bittorrent.org/beps/bep_0005.html#announce-peer)
to `127.0.0.1:49374`. Bind a clean qBittorrent profile to
`127.0.0.2:49376` with the default multiple-connections setting. Configure
its sole bootstrap to point to the first address on port 49374.

Only the interop executable hosts this trial node. Run it in a disposable
network namespace containing only loopback. Keep its state in memory.
Reuse Artery's query parser, routing, peer store, tokens and reply byte
budget. The test entry point accepts ordinary IPv4 loopback sources and
one extra endpoint, exactly `127.0.0.2:49376`. Use the kernel-reported
sender for all processing, including token checks and peer storage.
[BEP 42](https://www.bittorrent.org/beps/bep_0042.html) exempts the
loopback range from node ID prefix verification. Check the 20-byte ID
length for both addresses. Never translate the sender or inject a peer.

The trial exposes no bootstrap argument, outbound routing probes, saved
contacts or configurable address exceptions. The standard CLI, daemon,
queue, dual-stack listener and routing scope retain their existing rules.
Test the ordinary listener rejection alongside the extra endpoint, a wrong
port and address, malformed queries, token binding and the reply limit.

Use a bounded ping with a matching transaction and source to confirm
receiver readiness before IPC admission. Record the seed announcement,
receiver lookup, compact peer response and TCP connection in a passive
capture. Verify the submitted torrent and every downloaded byte in the
fresh profile. A failed connection or missing capture is incomplete
evidence even when the peer response was correct.
