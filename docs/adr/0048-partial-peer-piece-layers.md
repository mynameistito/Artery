# 48. Resolve piece layers across explicit TCP peers

Retain the magnet-verified public info dictionary and individually authenticated
piece-layer windows during one TCP resolution. Ask the supplied peers in order
for outstanding windows. A matching reject leaves a window outstanding. A
malformed reply or interrupted connection ends that peer's attempt. Reuse the
existing root verification and final metainfo parser. Keep one request in flight
and bound reconstructed metainfo to 8 MiB and the peer list to eight addresses.
The explicit uTP command continues to resolve on a single connection.
