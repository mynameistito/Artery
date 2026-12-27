# ADR 0196. WebUI speed schedules

Use the [pinned WebUI fields](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp#L833)
and [day values](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/preferences.h#L48)
for the queue's single UTC schedule. Hours and minutes travel in pairs.
Keep Artery's exclusive end minute and overnight attribution to the start day.
The [upstream scheduler](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/bandwidthscheduler.cpp)
uses local time and includes the exact endpoint. Omit `scheduler_days` on
read when a custom mask has no matching enumeration.

Require a complete enabled schedule to create one. A patch may replace
individual rates, a time pair or the days of a saved rule. Disable with
`scheduler_enabled` set to false alone. This clears the rule and any
manual override. Artery stores no inactive alternate profile. Reject mixed
writes to separate preference records.

Validate the merged rule under the queue command lock. Audit once before
publication. Preserve a manual selection on an identical update and return
to scheduled operation on a change. Reuse the existing schedule file,
backup representation and live rate readers.
