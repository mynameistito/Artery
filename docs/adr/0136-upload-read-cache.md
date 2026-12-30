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

## Exercising the cache

Run `interop upload-cache BT DAEMON NEW_DIRECTORY` and
`interop utp-cache BT DAEMON OTHER_NEW_DIRECTORY` with matching builds.
The TCP trial runs with ordinary and adaptive scheduling, each with the
cache disabled and enabled. The peer requests pieces 0, 1 and 0. With
the cache enabled the fixture changes piece 0 in the adopted image after
reading piece 1. The third block must still match the verified bytes.
The peer then pauses with a request outstanding under a 32 KiB/s limit.
The fixture checks socket closure, settlement and the final charge.

On Windows x64 and isolated Debian 13 x64 with Blood 0.0.22, each TCP
case settled exactly 12,288 bytes. The uTP case checked the same access
pattern with an in-place change and settled 1,536 bytes. Both compare
against an unchanged source. These are synthetic loopback checks. They
do not measure storage throughput.
