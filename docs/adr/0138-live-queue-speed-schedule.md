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
