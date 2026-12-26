# 0108. Receive a torrent through an isolated Artery DHT node

Extend [ADR 0107](0107-external-dht-storage.md) in the reverse direction.
Run `performance dht-receiver /absolute/bt /absolute/qbittorrent-nox ipv4|ipv6`
separately for each family in a disposable Linux PID and network namespace
with only loopback and no external routes. The target peer is qBittorrent
5.1.4 with libtorrent 2.0.12. Consult the pinned source snapshots in
[the reference manifest](../UPSTREAM.md) for the client behavior.

Start a fresh `bt dht-node` without upstream bootstrap and probe it with
`bt dht-test`. Publish a synthetic trackerless public v1 torrent from a
separate `bt dht-seed` TCP endpoint. Start qBittorrent with a fresh profile,
a numeric bind and the Artery node as its sole numeric bootstrap.
Supply the torrent and an empty save directory on the command line.
Disable WebUI, PEX, LSD, tracker injection, UPnP and NAT-PMP. Provide no
peer list, resume data, web seed or metainfo bootstrap nodes. Use fixed,
separate node, seed and receiver ports. Bound all child lifetimes and
compare the entire received payload with the synthetic source.

Libtorrent excludes configured routers from ordinary routing-table
insertion but uses them to start traversals with fewer than three
candidates. A direct numeric listen address avoids the loopback exclusion
applied to listen addresses expanded from a network device name.

Keep the request-sized response ceiling. In the inspected libtorrent
source, a same-family `get_peers` from a leecher carries a two-byte
transaction ID and four-byte version, with no `want` list or `noseed`
argument. This gives a 104-byte query. The Artery IPv4 reply with one
compact peer fits. The IPv6 reply needs 114 bytes even with an empty
`nodes6` list because it carries a 16-byte token and an 18-byte compact
peer. The trial exposes this expected IPv6 lookup limit without padding
client requests or changing either implementation. Require live evidence
for either family's outcome.
