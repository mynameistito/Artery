# 0173. Import qBittorrent timer defaults offline

Use the explicit `ini-share-defaults` action with a private offline UTF-8
INI copy of at most 1 MiB. Stop both clients before copying or applying it.
The importer holds the queue's daemon lease from the offline check
through publication under the command lock.
Keep the queue offline throughout the operation.

The [pinned session implementation](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp)
stores `GlobalMaxSeedingMinutes` and `GlobalMaxInactiveSeedingMinutes` under
`BitTorrent/Session`. It compares them to finished time and time since
activity, each divided by 60. Require both keys explicitly. Accept bare
whole minutes from 0 through 525600 and the disabled sentinel `-1`.
Apply both through the guarded writer from [ADR 0170](0170-queue-share-defaults.md).

The same group stores `GlobalMaxRatio`, `ShareLimitsMode` and
`ShareLimitAction`. Validate these keys even though the write contains
only timers. At the pinned revision, their absent values resolve to
`-1`, `MatchAny` and `Stop`. Accept those explicit spellings too, plus
the enum spelling `Default` for mode and action, which the session
normalizes to `MatchAny` and `Stop`. Refuse enabled ratios, `MatchAll`,
other actions and unsupported encodings. qBittorrent stores enum names
through [SettingsStorage](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/settingsstorage.h)
and [fromEnum](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/utils/string.h).
The [enum values](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sharelimits.h)
also include removal, removal with content and super-seeding. Numeric
Web API values are outside the supported INI format.

Reuse strict INI validation and Qt key matching. Refuse duplicate or
case-ambiguous selected keys, including policy keys, before writing.
Import no credentials, categories, per-job settings or elapsed time.
Artery applies the values according to its own inheritance and clocks
in [ADR 0151](0151-public-seed-time.md) and ADR 0170. Stopping means
withdrawing public sharing from an eligible completed job. Its timer
accounting starts and resets under Artery's rules.
