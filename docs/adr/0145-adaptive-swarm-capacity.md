# 0145. Admit sixteen adaptive public TCP peers

## Decision

Raise the opt-in [adaptive TCP listener](0104-adaptive-candidate-limit.md)
from twelve to sixteen candidates across the daemon. Keep four upload
permits, one optimistic lane and a listen backlog of four. A seventeenth
connection can wait in the kernel. It must not receive a BitTorrent reply
until a worker is free. Leave ordinary TCP, dedicated private seeding,
uTP and the public job eligibility checks unchanged.

Use the existing four-second optimistic and six-second regular turns.
The oldest ready waiter takes priority on any free lane after ten seconds.
Measure a choked interested peer's thirty-second wait from its transition
to interested or its last release. Duplicate interest never resets that
clock. Keep the five-second idle checks for uninterested peers and
permit holders, and the existing limits on incomplete frames. Preserve
[BEP 3](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst)
choking and [BEP 6](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0006.rst)
request rejection. These scheduling choices do not promise a transfer
deadline for a blocked peer.

Retain the 4,096-byte activity record limit, eight history entries and
four live senders. Preserve the public schema and read both existing
on-disk representations. Use an unambiguous compact form for large
snapshots. It must retain full job IDs, revisions and all counts through
sixteen. Reject malformed encodings, duplicate job revisions, unused
bits and impossible totals.

## Cost and verification

An additional four workers can hold four more accepted sockets, file
handles, pollers and parsed metainfo records. A waiting peer must not
hold a piece cache, rate slot or upload reservation. Measure memory,
threads, descriptors and shutdown on the same workload used for the
twelve-candidate trial. Report guest limits and distinguish idle
admission from transfer load.

Use eight base peers and eight Fast peers on one job. Require a common
sample with sixteen interested candidates, at most four permits, a
verified block at every peer, rotation, Fast rejection and exact byte
settlement. Separately exercise sixteen distinct jobs, overflow admission
and shutdown with four paced writers. Keep the two-second shutdown
test and exercise independent clients in loopback-only network namespaces.
