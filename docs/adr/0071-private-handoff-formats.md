# 0071. Exercise private v2 and hybrid queue handoff

Extend [the live handoff trial](0062-private-handoff-interop.md) to independent
v1, v2 and hybrid torrents. Each trial runs a new tracker, publisher, daemon
and receiver in the existing loopback-only namespace. Preserve the time,
ticket and datagram limits. Recheck each copy with the original metainfo.

The private daemon registers and accepts a single 20-byte wire key. For
v2-only metainfo this is the truncated SHA-256 digest. Hybrid metainfo uses
the v1 key for that registration. A hybrid qBittorrent process can also
announce the v2 key. Answer that request with no peers, record a count only,
and leave the primary registration and its accounting unchanged. Reject a
daemon attempting to register the other key. No fallback between keys is
permitted in the tracker or the handshake identity probe.

This changes only the controlled test tracker and benchmark. It grants no
additional discovery or seeding permissions. See [BEP 27](https://www.bittorrent.org/beps/bep_0027.html)
and [BEP 52](https://www.bittorrent.org/beps/bep_0052.html).
