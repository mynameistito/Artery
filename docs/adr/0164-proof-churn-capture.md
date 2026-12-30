# 164. Verify the final partial proof exchange from an offline capture

Extend [ADR 0161](0161-partial-proof-churn.md) with a bounded witness for
the final direct TCP connection. Accept classic little-endian microsecond
pcap 2.4 with Ethernet link type and snaplen 262144. The capture must
contain a single connection between IPv4 localhost endpoints with
qBittorrent listening on port 49371. Require connection setup and closure,
complete records, and contiguous streams. Reassemble by sequence number
and accept identical retransmissions and overlapping segments.
Accept a bare reset after an acknowledged FIN when at most the last
observed peer data segment remains unacknowledged. Require the resolver
to acknowledge every byte through the proof response after it appears,
even when a later ancillary message prompts a reset.

Check both handshakes against the truncated v2 info hash of the 513-piece
synthetic fixture. Parse every peer frame in both directions. Require one
tail request and its exact fixture response, including the echoed root,
base layer, index 512, length 2, proof depth 9, and all proof hashes.
Require the complete request to appear before any byte of the response.
Reject any other hash message. Allow bounded ancillary peer messages.

Cap the input at 256 packets, each at most 65549 bytes, and each
reassembled stream at 128 KiB. Use only an operator-supplied regular
file and existing filesystem capabilities. The witness checks the bytes
and packet order present in the artifact. The controlled trial supplies
process identity, capture provenance and the before and after piece maps.
