# 191. Import an explicit qBittorrent schedule

Add `ini-import-schedule QUEUE OFFLINE_INI_COPY --source-clock-is-utc`.
The operator confirms that the source used UTC throughout the year. Read
the bounded offline INI through the existing source checks and require an
explicit enabled flag, both times, a named day selector and both alternate
rates. Missing values, disabled schedules, duplicate keys and ambiguous
records fail before queue settings change. Refuse the legacy enable and
alternate-rate keys because their presence makes the source format ambiguous.

At qBittorrent revision `a423f85fc6eac2907716615091979cdde6aa3d3e`,
`base/preferences.cpp` defines the scheduler keys and
`base/settingsstorage.h` persists day selectors by enum name.
`base/bittorrent/sessionimpl.cpp` defines the enable flag and the signed
32-bit KiB/s to byte-rate conversions. Accept explicit zero (unlimited)
and 32 through 2,097,151 KiB/s per direction.

Qt QSettings writes QTime as an escaped Qt 4 QVariant containing a
big-endian type ID and milliseconds since midnight. Decode this bounded
form. qBittorrent's recurring window has an inclusive millisecond end
and belongs to its start day even across midnight. Artery's window ends
at an exclusive minute boundary. Require a whole-minute start and an end
at the last millisecond of a minute. Advance the end to the next minute,
wrapping at midnight. Equal destination boundaries cannot be represented.
This preserves the recurrence at QTime precision. Each client applies
its own polling and transfer limit behavior.

The [WebUI preference writer](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/appcontroller.cpp)
saves a whole-minute end instead. Support that form only with a second
explicit option, `--end-exclusive`. Stop at the specified minute, dropping
the final inclusive millisecond. Never round arbitrary seconds or accept
an exact last-millisecond value in this mode.

See the pinned [scheduler](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/bandwidthscheduler.cpp),
[settings storage](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/settingsstorage.h)
and [Qt INI serialization](https://github.com/qt/qtbase/blob/v6.10.2/src/corelib/io/qsettings.cpp).

Use the queue's atomic compare-and-set to install a rule only when no
schedule exists. An identical rule succeeds without rewriting it,
preserving any manual override. A different rule is a conflict. Leave
normal rates and other settings alone. The source's saved alternate
mode is outside the imported settings. The operator-defined UTC window
in [ADR 94](0094-offline-qbittorrent-speed-schedule.md) remains a separate
action for times that need deliberate adjustment.
