# 0231. Combine pinned web seeds with explicit TCP peers in the queue

A new public torrent can opt into one web worker alongside one to seven
numeric TCP peers. Save the peers as `mixed=PEERS` and require a nonempty
`web_approvals` list and the TCP transport. The prefix keeps a plain peer
list plus web approvals invalid. A web-only job keeps an empty peers field.
Never infer a mirror from metadata alone. Keep the [existing approval and
renewal checks](0223-renew-web-seed-approvals.md), exclude other routes and
partial seeding and reject conversion through peer or transport edits.

At admission and renewal check every pinned mirror address against the
queue IP filter under the command lock. Check TCP peers when adding them.
On each worker start, skip any mirror whose pinned set includes a blocked
address. Treat that set as a unit so HTTP validation still sees the full
answer. Filter TCP peers individually. If neither source remains, mark
the job unavailable. Never resolve again on restart.

Reserve the last picker lane for web ranges. Share the same selection,
rate budget, storage checks and accepted-byte counter across workers.
Wait for a claimed piece to complete or return to the picker if the
other source fails. Retain the existing upper bounds of eight workers
and eight approved mirrors, with serial failover within the web lane.
Close all workers before final verification or reporting a pause.
