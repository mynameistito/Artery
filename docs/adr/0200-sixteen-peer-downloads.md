# 0200. Sixteen explicit TCP download peers

BEP 3 peers may advertise disjoint sets of pieces. An eight-peer limit can
leave a local torrent incomplete even when its operator knows all sources.

Allow up to 16 distinct numeric endpoints on `bt get TORRENT` and
`bt resume TORRENT`. Validate the entire list before filtering or opening
the destination. Lists with more than eight peers require at most 100,000
pieces and a piece length of at most 8 MiB. This keeps the nominal in-flight
piece budget at 128 MiB and bounds the larger per-lane availability index.
Each connection keeps its own 32-request ledger and 16 KiB block limit.
Keep the eight-peer limits for discovery, magnets, queue jobs and proxies.
Private metadata remains ineligible.

Use a shared picker with distinct bits for every lane. Rank actual advertised
counts ahead of unknown inventory. Retain the two-copy endgame limit and
cancel stale requests when the first verified response wins. Exercise the
high lanes with disjoint loopback inventories and compare the whole image
after an independent download.
