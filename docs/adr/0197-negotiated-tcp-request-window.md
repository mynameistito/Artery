# Negotiated TCP request windows

Apply BEP 10 `reqq` to each TCP download that already negotiates the extension protocol through the explicit peer exchange route. The limit belongs to one connection and is discarded on reconnect. Ordinary TCP, private, proxy and uTP routes retain their current handshake policy.

Use the existing eight-block local ceiling and the one-block paced ceiling. After a positive advertisement, use the lower of the local and remote ceilings for each new batch, including endgame duplicates. A reduction lets existing requests drain before issuing more. Omitted, zero, negative and non-integer values preserve the prior limit. Large positive values are capped at eight. Malformed handshakes, including integers beyond the bencode reader's range, retain the existing rejection behavior.

For Fast peers, a cancelled request retains remote window capacity until its piece or reject arrives. Legacy cancellations release capacity while the ledger continues to match late replies. No change to cancellation, choke or response validation is required.

See the pinned [BEP 3](https://raw.githubusercontent.com/bittorrent/bittorrent.org/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst), [BEP 6](https://raw.githubusercontent.com/bittorrent/bittorrent.org/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0006.rst), [BEP 10](https://raw.githubusercontent.com/bittorrent/bittorrent.org/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0010.rst) and [libtorrent's positive-only bounded update](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/bt_peer_connection.cpp#L1997-L2002).
