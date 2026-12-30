# Limit public uploads per job

## Decision

Store a public job's share settings and a monotonically increasing
generation in its existing command record. Old jobs inherit the daemon
ratio. Use the command lock, validate the current job and metainfo and
publish one bounded atomic update. Reject private and removed jobs.
Preserve the job's action, download revision, transfer counters, transport
and approvals. Send the existing wake hint after publishing a change.
Repeating an identical request consumes no generation. Refuse overflow.
A malformed policy must never grant upload credit.

Use the smaller of the job cap and the daemon cap. The daemon's startup
value of zero still means unlimited. A job's explicit zero permits no
upload. A finite job ratio in thousandths ranges from 0 through 1,000,000.
Compute whole bytes by rounding down the product of the ratio and the
validated payload size divided by 1,000. Check size and ratio bounds
before multiplying. Charge the larger of persisted uploads and reserved
bytes. A lost reservation can conservatively exhaust a limit. Changes to
the policy never clear prior charges. Keep standalone transfers and
dedicated private seeds on their existing policies.

Bind each public queue admission to the generation it read. Recheck it
when spending existing or new credit, after pacing and before writes,
including short writes and retransmissions. Close stale admissions and
settle unused reservations. Data already handed to the socket and an
in-flight syscall cannot be withdrawn. Never hold the command lock across
network I/O or pacing. Apply the cap to ordinary and adaptive TCP, partial
uploads, the queue uTP sender and completed-seed discovery. Download
discovery and the tracker's completed event remain available.

Use charged bytes to decide whether to publish a new seed. Distinguish
temporary credit held by live connections from settled exhaustion. On
withdrawal, close acknowledged tracker sessions with bounded stopped
cleanup and delivered totals. When the policy permits sharing again,
reconsider registration even after a missed hint, within the existing
worker and queue bounds. Do not reannounce merely because a scan repeated.
Local and DHT publication must check again before sending. Existing DHT
records time out at the receiving node.

## Control surface

Expose a local queue command and a single-hash authenticated WebUI
`torrents/setShareLimits` request with the existing write authorization
and audit boundary. Add no MCP capability or unauthenticated route.
Follow the [pinned qBittorrent setter](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1638-L1658)
and [read fields](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/serialize/serialize_torrent.cpp#L173-L178).
Also accept the [qBittorrent 5.1.4 setter form](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/torrentscontroller.cpp#L1085-L1098).
Both forms require `hashes`, `ratioLimit`, `seedingTimeLimit` and
`inactiveSeedingTimeLimit` exactly once. The six-field form also requires
both action and mode. The four-field form saves `Default` for both, replacing
any previously saved action and mode. Reject unknown or duplicate fields.
Resolve exactly one public hash through the existing compatibility lookup,
including its ambiguity checks.

- `ratioLimit` accepts `-2` to inherit, or 0 through 1000 with up to three
  fractional digits. Reject the unlimited override `-1`.
- `seedingTimeLimit` and `inactiveSeedingTimeLimit` accept `-2` or `-1`.
  Artery has no inherited timers at this boundary.
- `shareLimitAction` accepts `Default` or `Stop`. Exhaustion stops uploads
  and seed publication. It never removes a file or stops a download.
- `shareLimitsMode` accepts `Default`, `MatchAny` or `MatchAll`. There is
  only one active condition.

Read back the configured fields separately from observed transfer ratio.
This subset uses Artery payload accounting. qBittorrent also uses
historical download totals, timers and category policies. Keep these
differences visible.

## Verification

Check legacy data, malformed records, exact arithmetic and generation
exhaustion. Exercise the actual authenticated request and readback through
restart, failed authorization and failed audit. Lower the cap with held
credit and multiple senders. Exercise exhausted, released and inherited
limits through real queue transfers and tracker recovery. Verify unchanged
private handling and the last check before local and DHT announcements.
