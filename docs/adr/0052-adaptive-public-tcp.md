# 0052. Rotate upload opportunities on the public TCP seed listener

Require an explicit `--adaptive-choking` switch and a public TCP sharing bind. Allow public tracker announcements. Reject combinations with dedicated private seeding or uTP.

Use eight accepted TCP sockets at most and at most four concurrent upload permits across the listener. Follow [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) interest and choke signaling. Three regular permits favor peers that made progress on their last turn. A fourth permit favors the peer that has waited longest for an opportunity. Rotate under contention and retire candidates that fail to deliver payload or wait too long. An owner keeps its permit until it sends the choke or closes its socket. A peer starts choked and requests received while choked consume no upload quota.

Reuse public share admission, the IP filter, piece verification, the upload pacer, and durable ratio accounting. Allocate the piece cache and attach upload activity only while a permit is held. Bound frame reads and writes, and check job revision and stop state while waiting. Use the established public listener for the default mode and keep the dedicated private and uTP paths.

The initial adaptive wire path implements v1 requests for v1 and hybrid torrents. The peer greeting advertises the base protocol. Pure v2 hashes, metadata exchange, and Fast Extension are outside this mode's initial interoperability boundary. Exclude pure v2 jobs from continued registration and its listener port from their download announces.
