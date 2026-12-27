# Atomic WebUI download order

The pinned qBittorrent WebUI splits the four priority commands on pipes.
Its session sorts queued targets by current position and visits them from the
front for increase and bottom, and from the back for decrease and top.
It filters missing and nonqueued targets and delegates the actual moves,
including edge behavior, to libtorrent's per-torrent operations.
[WebUI controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1720),
[session implementation](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp#L2797),
[target filtering and sorting](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp#L6399).

Artery accepts one to 32 distinct eligible public downloads per request.
Each contiguous selected run moves across one unselected neighbor for an
increase or decrease, or stays in place when already against that edge.
Top and bottom move the selection as a group. Both selected and unselected
jobs retain their relative order for every direction. This deliberately
keeps an edge run together. Upstream's individual steps can exchange two
selected jobs when the first step is clamped at the edge.
[Libtorrent queue positioning](https://github.com/arvidn/libtorrent/blob/f842b09db3a9720120d9bb7f3c053cdc3bf31939/src/session_impl.cpp#L5138).

Resolve the whole group from one bounded public catalog under the existing
command lock. Reject malformed input, the wildcard, unresolved or ineligible
targets, and aliases that resolve to an already selected job. Record one
audit entry with the canonical IDs joined by pipes in their original queue
order. A single target retains the original audit format. Audit even a
valid no-op. Publish a changed order with one `Fs.write_durable` call in
`.Stable` mode after audit succeeds. Retain the existing restart format.
A directory flush can fail after the replacement becomes visible. In that
case read back the current order before retrying a relative move.
