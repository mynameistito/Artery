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

Require the pinned hybrid handoff trial to observe at least one such
secondary announce from the active receiver before counting it as coverage.
For a single-file
v2-only torrent sent to a designated external receiver, accept a completion
counter equal to the file length or exactly the end of its last 16 KiB
block. The [pinned libtorrent implementation](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/torrent.cpp#L3325-L3358)
reports payload traffic. In the isolated trial qBittorrent received the
whole final block including padding. Require the settled upload to cover
that count. Keep the initial piece-aligned bytes left separate from the
completion counter. Artery's own completed download, all v1 and hybrid
completions, rechecks and byte comparisons still require the exact file size.

This changes only the controlled test tracker and benchmark. It grants no
additional discovery or seeding permissions. See [BEP 27](https://www.bittorrent.org/beps/bep_0027.html)
and [BEP 52](https://www.bittorrent.org/beps/bep_0052.html).
