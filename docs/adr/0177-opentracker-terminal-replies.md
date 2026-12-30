# 0177. Accept HTTP tracker acknowledgements without peer lists

BEP 3 describes a successful announce reply with an interval and a peer
list. BEP 23 adds compact IPv4 peers and BEP 7 adds compact IPv6 peers.
See [BEP 3](https://www.bittorrent.org/beps/bep_0003.html),
[BEP 23](https://www.bittorrent.org/beps/bep_0023.html) and
[BEP 7](https://www.bittorrent.org/beps/bep_0007.html).

Debian trixie opentracker `0.0~git20240622.c854b3d-2` passes zero
through to peer selection for a completed HTTP announce with
`numwant=0`. At revision `c854b3d`, the reply writes `complete`,
`downloaded`, `incomplete`, `interval` and `min interval` in
byte-sorted order and writes each peer field only if that family
has selected peers. Its separate stopped handler returns a compact
empty peer string. See
[ot_http.c](https://sources.debian.org/src/opentracker/0.0~git20240622.c854b3d-2/ot_http.c/)
and [trackerlogic.c](https://erdgeist.org/gitweb/opentracker/tree/trackerlogic.c?id=c854b3d).

Accept a canonical, successful HTTP reply with a positive interval and
neither peer field only when Artery sent a completed or stopped announce
with `numwant=0`. Return an empty peer list and retain minimum interval
handling. Validate any advertised counts on these terminal replies,
and apply the usual peer validation when either peer field is present.
Started and regular announces still require a peer field. Unsorted
and duplicate keys, failure replies and invalid intervals remain errors.
The 64 KiB response cap, peer and address limits, deadlines and
registration lifecycle retain their current behavior.
