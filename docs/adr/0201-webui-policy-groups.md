# 0201. Apply WebUI label and limit changes to explicit groups

The pinned qBittorrent controller accepts pipe-separated hashes for
[rate and share limits](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1610-L1669),
[category assignment](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1943)
and [tag edits](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L2066-L2125).

Use the [lifecycle group](0194-webui-group-lifecycle.md) policy for those
actions. Keep each existing form and its permissions. Resolve one to 32
explicit keys against the public catalog under the queue command lock.
Reject unknown or ambiguous entries, repeated canonical jobs and wildcards.
Compute and validate each job's new policy, including inherited category
timers and the opposite bandwidth direction, before auditing any job.

Audit each canonical job before publishing the first update. Validation
failure changes no records. Audit failure may consume audit slots but
changes no job policy. Use the existing individual publication and wake
rules in request order. Storage failure or interruption can leave earlier
jobs changed. Read back each target before retrying.
