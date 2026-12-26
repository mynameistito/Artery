# 0063. Serve two concurrent queue uTP uploads

Keep the explicit `--utp-seeds` bind and the four-slot aggregate limit. Reserve two slots for TCP and two for UDP when enabled. Each worker retains its own slot in the common queue and per-job upload budget from handshake to teardown. TCP-only and adaptive listeners retain their existing allocation.

One reader owns the UDP endpoint. It routes packets by full remote address and the BEP 29 connection ID, including the original ID and sequence for SYN retransmissions. Two sessions from the same remote endpoint may coexist when their send and receive ID pairs are disjoint, including across 16-bit wrap. Each UDP worker has a separate FIFO capped at 32 datagrams. Excess packets and SYNs arriving when both slots are busy are dropped. The reader never waits for a worker, and workers keep separate deadlines, congestion state and piece verification.

Apply the existing peer filter before slot allocation and keep public job eligibility, ratio charging and acknowledged-byte accounting on the existing sharing path. Serialize all UDP sends with the IPv4 path probe and its DF restore. A failed restore poisons the endpoint before releasing the send lock. Workers stop sending, the reader requests shutdown and the listener closes the socket after the workers exit.
