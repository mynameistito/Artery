# 0136. Retain one additional verified upload piece per sender

Completed public queue senders can retain their previous verified piece
in addition to the current piece. The byte limit defaults to zero and
accepts values up to 4,194,304. An eligible previous piece must fit in
full. A hit on the previous piece swaps the entries by ownership.

Bind the cache to one open payload and one upload turn. TCP and uTP
session workers own their cache. Adaptive TCP allocates it inside
`choke_turn`, after claiming one of four lanes, and drops it before
returning that lane. Choked candidates cannot retain extra pieces.
The additional retained payload is bounded at 16,777,216 bytes across
four active senders. Private, partial and standalone uploads keep their
single current piece.

Admit pieces after an exact read and the existing torrent hash checks.
Preallocate pieces that fit by their actual length, including a short
tail, and check backing capacity before retaining a piece. The
existing BEP 3 request checks and BEP 52 verification and synthetic
wire padding still apply. Keep authorization, rate pacing, byte
reservation and settlement in the send path. See the pinned protocol
references in [UPSTREAM](../UPSTREAM.md) and the partial-upload
lifecycle in [ADR 0106](0106-verified-partial-uploads.md).
