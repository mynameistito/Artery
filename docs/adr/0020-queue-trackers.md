# 0020. Operator-approved queue trackers

The daemon may discover TCP peers for public v1 and hybrid torrents through exact tracker URLs provided by a local operator. A torrent can order approved URLs into tiers. The daemon never derives permission from metadata, a redacted origin, a redirect, or a tracker response.

Keep approvals in the same private command record as the job revision. A separate snapshot records only announce events, outcomes and counts. Queue backups, event logs and management surfaces do not serialize the approval list. Require a settled pause for approval changes while the daemon holds the queue lease, so the previous session can send its terminal event before a new policy is committed.

Reuse the explicit HTTP and UDP tracker clients and the queue's verified TCP transfer path. Filter returned peers before starting a worker. Use the queue sharing port when configured. Each download attempt owns its announce identity and ends on verification, selected-file completion, cancellation or a transfer failure. The existing sharing listener can continue serving a complete image after this discovery session ends.
