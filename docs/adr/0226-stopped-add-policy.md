# 0226. Set display, file selection and sharing policy on stopped WebUI adds

The [pinned add action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1150-L1284)
accepts an initial display name and sharing limits. It requires known
metadata for file priorities. Artery already holds the approved metadata
when resolving a magnet. Require `stopped=true` and new public jobs for
these options. Stage them with the existing stopped job before publication.

* `rename` sets a validated display name only. Keep all paths and hashes.
* Use the existing share permission and limits for `ratioLimit`,
  `seedingTimeLimit`, `inactiveSeedingTimeLimit`, `shareLimitAction` and
  `shareLimitsMode`. Omitted numbers inherit and omitted enums use Default.
  Resolve category defaults and initialize timer accounting under the
  command lock. Keep the daemon's upload ceiling and sharing permissions.
* `filePriorities` requires one approved magnet. Reject uploads and lists
  with this option. Take one comma-separated priority per non-padding file
  in metadata order. Map 0 to skip, 1 to normal and 6 or 7 to high.
  Supply zero for padding internally. Reject empty fields, unknown values,
  length mismatches and selections with no payload.

Both form encodings use the same validation. Other options still follow
[the existing add rules](0187-approved-add-fields.md). No API may specify a
save path or acquire network permissions through these fields.
