# Refresh the saved speed schedule during queue transfers

Queue download attempts and the shared upload budget refresh the saved
UTC speed schedule on demand. Each caches the result for 500 ms on the
monotonic clock, including malformed and unreadable results. A failed
read stops new grants until a later check succeeds. A missing or disabled
schedule selects the normal rates.

TCP downloads choose their request window under the same lock as the
rate lookup. An unlimited lane can submit up to eight requests. A paced
lane admits one, and lets already authorized requests drain. Queue uTP
downloads retain their single-request window. Both transports recheck
the policy while waiting for credit. Upload workers share the same
policy cache and retain the existing queue ceiling and per-job buckets.

This changes local pacing only. It preserves the existing BEP 3 request
size and BEP 29 transport limits, queue slot division, and standalone
filesystem access.

## Recovery after invalid settings

Treat a missing or disabled schedule as normal. Cache an unreadable
or malformed record as a failure even on the first read. Keep the
daemon and its management listener available for repair. No payload
grant can use a failed reading. A seeding connection may close and
must reconnect after the repair.

When a download needs a grant and its saved schedule is broken, use
the queue's existing retry state. Check the record again after 500 ms
without repeating a torrent scan or spending a peer retry. A pause,
removal or other command supersedes the wait through the ordinary job
revision check. Already verified, selected and recheck-only jobs can
still finish. An interrupted tracker attempt still sends its normal
best-effort stop before the queue releases the worker.
