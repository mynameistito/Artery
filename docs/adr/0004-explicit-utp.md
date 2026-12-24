# 0004. Explicit uTP transfers

Add a BEP 29 version 1 UDP transport for the standalone `utp-get` and `utp-seed` commands. Use one operator-supplied numeric peer for downloads and one explicitly bound address for a single upload session. Pin the UDP endpoint and connection IDs after the handshake. A bare port binds or connects on IPv4 loopback. Reject private metainfo before opening sockets or output images.

Carry the existing BitTorrent handshake and block messages over the ordered stream. Reuse metainfo validation, piece assembly, verification and durable image writes. Leave queue, discovery and TCP behavior in their existing paths.

Use Blood's native UDP, poll, monotonic clock and random services. Bound packet size, read and retransmission deadlines, out-of-order packets, in-flight bytes and peer-wire frame lengths. Exercise the transport with synthetic loopback data before claiming interoperability.
