# 0171. Expose public seeding timer defaults through Web API preferences

Authenticated `app/preferences` reads the guarded queue defaults from
[ADR 0170](0170-queue-share-defaults.md) alongside the existing rate fields.
It returns `max_seeding_time` and `max_inactive_seeding_time` in minutes and
the corresponding `_enabled` booleans. A disabled timer reads as `-1` and
`false`. Guard or snapshot errors follow the existing HTTP error mapping.

On a write-enabled compatibility listener, `app/setPreferences` accepts a
timer-only patch through the existing bounded form and JSON parsers. Validate
every supplied key and value before auditing or writing. Each timer accepts
whole minutes from 0 through 525600 or the disable sentinel `-1`. An explicit
`false` disables the timer even if valid minutes accompany it. An explicit
`true` requires supplied nonnegative minutes. Minutes alone apply directly.
An absent pair preserves its saved value. Reject duplicate or unknown keys,
empty objects, and patches that combine rates and timers.

Authorize the write through the listener and record `set_share_defaults`
with id `queue` before calling the guarded writer. Audit records contain
neither preference values nor queue paths. The writer merges both timer
changes under one command lock and publishes one generation. The timer
operation is scoped to the Web API.

The field names and disabled read representation follow the qBittorrent
app controllers. The pinned controller accepts minutes alone, while 5.1.4
requires the enable field for a write. Artery accepts either form and
requires a valid explicit value when enabling a timer.
[Pinned controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp#L846)
[5.1.4 controller](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/appcontroller.cpp#L785)
