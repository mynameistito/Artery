# 161. Recover a v2 proof after a disconnect with an incomplete client

Combine the 513-piece fixture from [ADR 0101](0101-partial-v2-clients.md)
with the disconnect from [ADR 0126](0126-proof-churn.md). The fixture
provides metadata and the first 512 hashes with a valid proof, then closes
after the header and one hash of the requested tail response. A second
fixture connection checks that the resolver's first frame after the
handshake requests the tail, then returns a BEP 52 hash rejection and
closes. It supplies no hashes.
The output must be absent at both wire checkpoints. First run the same two
fixture connections without the last peer in a separate directory. Require
the resolver to exit with its invalid-input status and leave no metainfo.

Start a pinned qBittorrent client with only the final payload piece verified.
After the two fixture connections, its direct TCP endpoint is the sole
remaining source of a complete tail response. Require a successful resolver
exit and byte-for-byte equality with the original metainfo. Require the
same incomplete WebUI piece map before and after. The witness observes
retention across the disconnect. The exact output and restricted peer list
establish recovery from the independent client. For evidence of end-to-end retention,
capture both directions of the final peer's TCP stream on loopback. Require
a request for the tail and a matching response with no head request.
An incomplete piece map alone cannot establish which proofs the client
can serve from its metainfo.

Use `partial-v2 BT INTEROP QBIT churn` in the same disposable Linux PID and
loopback-only network namespaces as ADR 0101. Use a fresh profile and no
trackers or discovery. The benchmark creates the synthetic inputs, and
`interop partial-proof-churn BT NEW_DIRECTORY LOOPBACK_PORT` runs the wire
trial. Bound each fixture connection and resolver exit, cap all frame reads,
and reap children. Leave application capabilities unchanged.
