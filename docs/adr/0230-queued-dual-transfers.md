# 0230. Keep both explicit transports on a queue job

Persist the two lists from [ADR 0229](0229-concurrent-tcp-utp.md) as
`dual=TCP_PEERS|UTP_PEERS` in the existing peers field and require
`transport` to be `dual`. Both markers are mandatory. Older readers reject
the unknown transport. Normal peer and transport edits must not convert
a dual job or turn a different route into one.

Apply the eight-lane limit to the two lists together and the queue's
numeric unicast and IP policy to every destination at admission. Require
distinct addresses including ports across both lists because queue peer
snapshots use the endpoint as a key. Reapply filtering before each run.
Keep permitted peers in TCP then uTP order and let a fully blocked list
contribute no workers. Do not infer another route. No permitted peers means
the job is unavailable.

Use the same public-only admission, packed payload, global and per-job
limits, operator pause and recheck, storage checks, progress and byte
accounting as direct queue jobs. Exclude tracker, proxy, discovery and
web-seed routes and partial serving. Completed public images retain normal
seeding eligibility. Test with synthetic complementary senders on loopback.
