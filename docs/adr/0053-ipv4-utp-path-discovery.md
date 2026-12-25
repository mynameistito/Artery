# 0053. Bounded IPv4 uTP path discovery

BEP 29 allows receivers to skip unknown extensions and requires a sequence to retain its stream bytes on retransmission. On Linux and Windows, try one 1,226-byte UDP datagram carrying 1,024 stream bytes on an established IPv4 session. Use a skip-compatible extension for the remaining bytes and restore the socket's fragmentation setting immediately after the send. The socket owner serializes sends, including on the queue's shared listener, which serves one session at a time.

Keep the existing packet and queue ceilings. Charge the full probe against congestion credit and charge its stream bytes against receive credit. Promote to 1,200 stream bytes only on an ACK of the confirmed DF send. A rejected or lost candidate keeps the smaller ceiling and retries the same stream bytes without the extension. The decision is per session. Unsupported platforms and callers without a native probe implementation use ordinary uTP.
