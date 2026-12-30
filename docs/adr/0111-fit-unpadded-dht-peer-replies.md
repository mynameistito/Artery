# 0111. Fit peer replies to unpadded DHT queries

[ADR 0108](0108-external-dht-receiver.md) identifies a 104-byte libtorrent
`get_peers` request with a two-byte transaction ID, a four-byte version and
no `want`. The IPv6 reply needs 114 bytes with the empty `nodes6` field,
or 104 bytes with one compact peer and the existing 16-byte token.

[BEP 5](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0005.rst#get-peers)
defines the `id` and `info_hash` arguments and a token reply with either
peer values or node contacts.
[BEP 32](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0032.rst#find_nodes-and-get_peers)
adds optional `want` flags `n4` and `n6`. It recommends an implicit
same-family node field when `want` is absent, alongside any matching peer values.

For a `get_peers` request without `want`, prefer one live, matching
same-family peer over the implicit empty node field only when dropping
that field makes the peer fit. The reply then follows the BEP 5 peer reply
shape with BEP 32 compact address encoding. Keep explicit node fields,
the full token and the existing packing order when a peer already fits.
The reply remains limited to the smaller of the request size and 1,024
bytes. The isolated node keeps its loopback scope.
