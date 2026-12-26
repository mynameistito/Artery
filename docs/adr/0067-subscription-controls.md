# 0067. Feed subscription controls

Add `pause NAME`, `resume NAME` and `preview NAME` to `bt feeds ROOT`.
Version-one stores default to active when the pause flag is absent. Pause and
resume change only that flag, under the existing feed lock. Poll and watch
skip paused subscriptions before network access.

Preview holds the existing feed lock and evaluates only the named subscription.
For an active subscription it requests the exact stored source using the poll
transport and applies the same title rules, enclosure approvals and receipts.
It reports zero-based approved enclosure positions. The result contains no
feed text, URLs or receipt digests. A paused subscription yields an empty
selection without a request. Preview opens the lock without creating it. A
copied version-one store without a lock can be previewed from its validated
atomic snapshot. If a writer creates the lock during the snapshot read, the
command fails. A writer that starts later can change the state after that
snapshot. Preview leaves queue state, metainfo and jobs untouched.

Feed networking is disabled under an explicitly pinned interface. The existing
HTTP and TLS path has no feed-specific interface verification. Local
subscription controls remain available.
