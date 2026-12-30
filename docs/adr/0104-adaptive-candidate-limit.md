# 0104. Accept twelve candidates on the adaptive public listener

Expand [the adaptive listener](0052-adaptive-public-tcp.md) to twelve
accepted public TCP connections across all jobs. The explicit opt-in,
four-entry listen backlog, TCP and IP policy, v1 wire identities, queue
eligibility and stop checks still apply. A completed TCP connect can be
waiting in the kernel before any worker reads its handshake.

Keep four upload permits, including one optimistic opportunity. A candidate
may retain one connection, a payload handle and validated metainfo while
waiting. Only a permit holder can keep a piece buffer, attach a rate slot
or reserve upload quota. Adding four candidates raises the worst-case
cost of metainfo and socket state. Exercise both one shared job and
distinct jobs under contention. Measure memory and stop latency before
proposing further increases.

Keep the 4,096-byte activity file limit, four current senders and up to
eight historical progress records. A sample must fit all twelve live job
and revision pairs even with maximal counters and identifiers. Compact
the internal representation if needed. Continue to read existing files
and preserve public response formats and freshness checks.

Require a full-capacity loopback trial with six
[BEP 3](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst)
and six [Fast](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0006.rst)
connections. Check simultaneous interest, the permit ceiling, rotation,
choked requests, recovery and exact settled bytes. Private, uTP and
nonadaptive listeners keep their existing limits.

## Long waits

The full-capacity trial hit its 24-second deadline on both Windows and
Linux even with four permits in use. If returning peers win every
regular turn, the eighth waiting peer needs eight four-second optimistic
turns. That exceeds the 30-second inactivity limit.

Keep the four-second optimistic turn and six-second regular terms.
When an eligible peer has waited at least ten seconds, give the oldest
eligible waiter priority on any free permit. Otherwise use the previous
turn's delivered bytes on regular permits and waiting order on the
optimistic permit. Measure from new interest or release. Repeating
Interested cannot change queue position. A partial frame still blocks
selection. This is local scheduling policy, with no guaranteed deadline
for a paced or blocked connection.
