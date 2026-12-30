# 0209. Group WebUI picker toggles and queue removal

Accepted, 27 December 2026

qBittorrent accepts pipe-separated hashes in the two picker [toggles](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1660-L1676) and [delete](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1705-L1719) actions.

Use the existing authenticated control listener and the same 1–32 explicit public targets as ADRs 0194 and 0201. Resolve every alias, read each member's own picker state or prepare its remove command, and audit each canonical ID under the queue command lock before publishing any edit. Reject wildcards, duplicates, ambiguous names, private jobs and stale targets. A failed audit can leave earlier audit records. Storage failure during publication can leave a prefix applied.

Only literal `deleteFiles=false` permits removal. The daemon retains payloads. No filesystem deletion authority is granted.
