# 94. Offline qBittorrent alternate caps for a UTC schedule

The pinned qBittorrent preferences store `Preferences/Scheduler/start_time`
and `end_time` as Qt `QTime` values, serialized in QSettings INI as
`@Variant(...)`. The `days` setting is a selector enum with daily,
weekdays and weekends at 0–2 and Monday through Sunday at 3–9.
[qBittorrent preferences](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/preferences.cpp#L675-L712)
[Day selector enum](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/preferences.h#L48-L60)
[Qt INI serialization](https://github.com/qt/qtbase/blob/v6.10.2/src/corelib/io/qsettings.cpp)

qBittorrent's scheduler uses the local date and clock, an inclusive end
and start-day ownership of overnight windows. Converting that recurrence
requires knowing the source time zone and accounting for daylight-saving
transitions. Artery represents one fixed UTC rule with minute resolution,
an exclusive end and a Monday-first bitmask.
[qBittorrent scheduler](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/bandwidthscheduler.cpp#L95-L111)

Require an explicit `ini-schedule-utc` action with UTC days, start and end.
The operator supplies the whole window. The source scheduler's days, times,
enable flag and current alternate mode carry no authority in this action.
Read both explicit alternate values under `BitTorrent/Session`,
`AlternativeGlobalDLSpeedLimit` and `AlternativeGlobalUPSpeedLimit`, from
one bounded offline INI image.
Accept only unambiguous positive integers from 32 to 2,097,151 KiB/s, the
range shared by the existing importer and the upstream signed 32-bit
byte-rate conversion. Resolve Qt key escapes for both caps and refuse
case-only alternatives, ambiguous multiline records, and missing, duplicate
or malformed caps before publication.

Reuse the existing offline source checks and the queue schedule validator
and atomic setter. The action replaces only the selected queue's saved
schedule. Static rate commands and other queue controls retain their
existing behavior. No new capability grants are needed.
