# 0124. Retain a smaller uTP payload ceiling across seed reconnects

A queue seed can confirm a path probe, then lose a large DATA packet on
a path that no longer delivers fragments. Under [BEP 29](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst)
each sequence number identifies a packet. Preserve the outstanding
packet's bytes and sequence number through the [existing retry and
deadline rules](0069-utp-path-recovery.md). A receiver can reconnect and
request the missing blocks on a new stream.

When the queue sender uses the fragmentation fallback for an oversized
retry after promotion, remember the peer address for 120 seconds of
monotonic time. During that interval start new uploads to the same IP
at 1,024 stream bytes and suppress the 1,226-byte probe. A changed
source port still matches. Preserve address family and scope. Other
active streams keep their own congestion, payload and retry state.
A dropped padded probe, a SYN, ordinary small packet loss and fast
retransmit without fallback leave the table unchanged.

Keep at most 16 addresses in memory under the [shared UDP endpoint
lock](0063-concurrent-queue-utp.md). Refresh a repeated address, reuse
expired entries and evict the oldest entry at capacity. Expiry restores
normal discovery. No entry survives listener shutdown, changes peer
authorization, opens an outbound connection or waives an upload charge.
Peers behind the same NAT can temporarily share the smaller ceiling.
A single loss can trigger this precaution even when the path MTU has
stayed the same.

Exercise this with independent Blood processes and a synthetic IPv4
loopback relay. Deliver the first padded probe, discard promoted packets
larger than the base ceiling including retries, then allow a fresh
connection from a different UDP port. Require evidence of a same-sequence
retry, no large packets on the new stream and a byte-exact download.
This simulates loss at a datagram boundary. Observing actual IP fragments
requires separate network trials.
