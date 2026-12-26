# 0106. Offer verified pieces during a public download

Add `--share-verified` to explicit public TCP sharing with
[`--adaptive-choking`](0104-adaptive-candidate-limit.md). Keep completed-only
sharing as the default. Initially restrict partial uploads to active
public downloads with explicit TCP peers, a v1 wire identity (v1 or
hybrid) and a valid attempt. Keep private, proxy, tracker, DHT, local
discovery, PEX and uTP download routes out of this path. The option
neither announces an incomplete job as a seed nor authorizes new
discovery sources. A selected, unavailable or paused job is ineligible.

The download worker publishes an in-memory snapshot of pieces already
verified in this attempt, including pieces validated at startup. Bind
the snapshot to job ID, revision and attempt. Intersect it with the
requested piece order. Pieces crossing file boundaries remain indivisible.
Allow at most four active publications. At 400,000 pieces a packed
inventory takes at most 50,000 bytes. Refresh only when the verified
count changes. Revoke on every worker exit, including error, pause and
cancellation. Acquire progress and scheduler locks separately. Never
derive upload authority from a status file, a display sample or a
peer's claims.

For [BEP 3](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst#L311-L323)
send a high-bit-first Bitfield as the first peer message. Use that
same inventory for [Fast peers](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0006.rst).
Keep an immutable per-connection subset. A new connection can observe
newly verified pieces. Reject requests outside the advertised inventory
on Fast connections, and never serve such a request to a base peer.
Deny malformed requests through the existing checks.

Read only a regular, single-link payload opened without following the
final component. Sparse images may end before the final piece. Check
the requested piece against the torrent hashes before sending bytes.
Keep the existing permit, rate, IP, stop, revision and ratio checks.
Check the active publication again after pacing and before writing.
Close partial sessions when the attempt ends. A completed job must
pass the existing complete-share checks on the next connection.

Require isolated independent processes to demonstrate the default
denial, partial Bitfield, a matching block, an unavailable request,
revocation and correct byte settlement. Exercise corrupt and stale
state, no file selection, excluded routes and capped inventories.
