# 0069. Recover uTP uploads after IPv4 path shrinkage

After a confirmed path probe, an oversized DATA timeout lowers the ceiling for new stream bytes to 1,024. A synchronous size rejection of unsent data still reduces the ceiling before assigning a sequence. An oversized retransmission rejected for size also lowers the ceiling. Fast retransmit alone can indicate reordering, so it keeps the ceiling when the ordinary send succeeds.

An outstanding sequence can already be buffered at the receiver, even if its ACK is missing. Preserve its entire payload, sequence and flight charge. On Linux and Windows, temporarily allow IPv4 fragmentation when retrying an oversized packet after timeout or size rejection. Share the probe's socket option restore and queue send lock. Failure to restore poisons the socket as before. If fragmentation is unavailable, the original send remains subject to the normal error and retry limits. Recovery requires the path to carry the base datagrams and, for already outstanding large packets, their fragments.

Keep the existing write deadline, congestion response, sequence window and queue inbox limits. A late ACK cannot undo the lowered ceiling. The decision applies to the individual session, including when two uploads share a UDP endpoint.
