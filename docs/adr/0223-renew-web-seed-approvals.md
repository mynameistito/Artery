# 0223. Renew web seed approvals without discarding a download

A mirror can move while a download is paused. Support
`bt queue ROOT webseeds-replace ID TORRENT APPROVAL_FILE` for a public
web-only job whose paused snapshot matches its current revision. Keep the
[BEP 19](../UPSTREAM.md) and [admission](0202-queued-web-seeds.md) rules.
Read supplied metadata once and require the same info identity as the queued
job, including the v2 digest on hybrid torrents. The outer `url-list` can
change. Select only exact matches from the trusted approval file, in its
order, with one to eight distinct bases of at most 2,048 bytes each.

Check eligibility and the empty queue IP filter before resolving. Resolve
only approved matches, outside the command lock, through the existing
resolver. Preserve one to sixteen pinned numeric addresses per base. Recheck
the queue, job, settled pause, filter and revision under the command lock
before publishing. Reject stale work, including replacement of the queue or
job directory while resolution was pending. Leave the old policy intact on
refusal. An unchanged policy is a successful no-op.

Save changed mirrors atomically in the job record and advance the revision
once. Leave the job paused and preserve its payload, verified progress,
selection and limits. Only a separate resume can start new requests.
Never print URLs or addresses, add grants, or let a remote request or a
worker refresh DNS.
