# 0189. Offer verified pieces on the daemon uTP listener

Combine `--utp-seeds` with `--share-verified` to serve verified pieces
through the existing public UDP listener. Plain TCP remains complete-only
in this mode. [Adaptive TCP partial sharing](0106-verified-partial-uploads.md)
keeps its existing opt-in and explicit TCP download eligibility.

Explicit TCP and uTP downloads in this mode publish through the same
verified progress monitor after committing pieces to disk. Publication
requires an active public resume attempt, a v1 wire identity and local
piece hashes. Tracker, discovery, proxy, private and timed jobs are
ineligible. Keep the four-publication and 400,000-piece ceilings and the
selection mask. Bind each publication to job, revision and attempt.

Use a base v1 handshake and send an immutable, nonempty, incomplete
[BEP 3 bitfield](https://www.bittorrent.org/beps/bep_0003.html) as the
first peer message. Each request must be covered by that snapshot.
Read and verify the piece anew for every block request. A request for
an unavailable piece closes the session. Partial sessions expose only
the v1 handshake, the bitfield and verified payload through this path.

Use the existing [BEP 29 listener](0032-queue-utp-seeding.md) and its
shared upload budget, rate limits and attempted versus acknowledged byte
accounting. Recheck policy and the active publication before datagram
sends, including retransmissions. Pause, stop and attempt exit withdraw
the session. Once completed, the next connection goes through normal
complete-share admission.
