# Migrate a qBittorrent backup

Build the standalone importer from the Artery workspace with Blood 0.0.22.

```sh
blood pkg fetch
blood build migrate.main --dev -o ./artery-migrate
blood build bt.main --dev -o ./bt
```

On Windows, use `artery-migrate.exe` and `bt.exe` for the build outputs.

1. Shut qBittorrent down cleanly. In its local data directory, verify that
   `torrents.db-wal`, `torrents.db-shm` and `torrents.db-journal` are absent.
   If any remain, let qBittorrent recover the database and shut down cleanly
   before copying it. A main file copied out of an active WAL backup may be
   missing committed rows.
2. Copy `torrents.db` into a private local directory separate from Artery's
   queue. Use a regular file with one hard link and keep the whole path under
   your control. The tool reads at most 64 MiB and refuses all three sidecars
   beside the copy, including empty files. It queries a read-only memory image.
3. Initialize the queue if needed, then supply numeric peers that you trust.
   A bare port selects IPv4 loopback. The tool makes no network connections.

```sh
./bt queue jobs init
./artery-migrate sqlite jobs offline/torrents.db 51378
./bt queue jobs list
```

To copy [display names](../../docs/adr/0219-import-public-display-names.md),
append `--display-names` to the SQLite command above or use
`bt queue jobs migrate offline/BT_backup 51378 --display-names`.
Names are visible to queue readers. The option applies only to new public
jobs with full metadata. It leaves filenames untouched and preserves local
edits on repeat imports. An invalid name rejects the affected job.

The importer accepts up to 10,000 rows from the SQLite schema v8 written by
qBittorrent 5.1.4 and schema v10 at the qBittorrent revision in
[the migration decision](../../docs/adr/0016-qbittorrent-sqlite-import.md).
Each valid row becomes a paused job with an empty payload and zero verified
bytes. The importer uses the metainfo identity, validates the database ID and
full resume hashes, and imports valid categories, tags, sequential selection
and file ranks. It also imports first and last piece priority independently of
sequential selection. SQLite must store the priority as integer 0 or 1.
Rank 0 skips a file, 1–4 become normal, and 5–7 become high.
Both SQLite and legacy fastresume imports preserve per-torrent static
download and upload caps from 32,768 through 2,147,483,646 bytes per
second. Absent fields and the libtorrent unlimited values (-1, 0 and
2,147,483,647) leave that direction unlimited. A malformed or
unrepresentable cap rejects the job. Caps are stored before the paused
job is published.
Inspect the imported rates with `bt queue ROOT job-limit ID`.

Use `bt queue ROOT share-limit ID` to check a newly imported job's ratio,
seeding minutes and idle minutes. An [inherited value](../../docs/adr/0186-imported-job-limits.md)
uses the destination policy. Read the inheritance notices on stderr before
resuming a job. Imported counters start at zero. An existing job retains
local edits on repeat import. Explicit ratio disable and actions other
than Default or Stop cause the import to reject that new job.

Private torrents, incomplete magnet entries, malformed priority, invalid labels or ranks, and v2
torrents without sufficient data to verify their piece layers are rejected.
Source paths, renamed files, peer addresses, tracker settings, credentials,
queue order, running state and completion state grant no authority.

The SQLite command prints JSON counts for `added`, `existing` and `rejected`.
Existing queue entries, including removed job records, are left alone. Exit
status is 1 when any row is rejected or when the operation fails. Successfully
published jobs persist if a later row or queue write fails. Use `bt queue jobs
adopt ID SOURCE_IMAGE` with an explicitly selected local image to verify and
adopt existing bytes separately.

## Restore the SQLite download order

After import, stop the queue and preview the [saved positions](../../docs/adr/0204-migration-queue-order.md) using the same offline database copy.

```sh
./artery-migrate sqlite-queue-order jobs offline/torrents.db --preview
./artery-migrate sqlite-queue-order jobs offline/torrents.db --apply
```

The preview lists matched public downloads in source order. Applying it replaces only those slots and leaves other jobs in place. Finished and unranked source jobs are excluded. Both commands refuse a live queue. The source database stays read-only.

## Import both normal rates together

Stop Artery and qBittorrent. Keep a private backup of the queue and a
separate offline copy of qBittorrent's INI file. To set both limits from
one snapshot, run

```sh
./artery-migrate ini-rates jobs offline/qBittorrent.conf
./bt config show --queue "$PWD/jobs"
```

The selected download and upload keys must each occur once. Use bare
decimal integers from 32 through 2,097,151 KiB/s. Keep comments on
separate lines. An inline comment on a selected value prevents import. The UTF-8 copy must fit in 1 MiB.
Append `--alternate` to import the alternate pair as Artery's **normal**
limits. This leaves the UTC schedule unchanged. If either value is missing
or ambiguous, neither limit changes. After the first paired write, use
[compatible binaries](../../docs/protocol/bandwidth.md#saving-both-normal-rates)
or restore the pre-import backup before downgrading.

## Import a saved schedule from a UTC source

Stop both clients and back up the queue. Use a private copy of the INI from
a clean qBittorrent shutdown. Confirm from the source host's configuration
that qBittorrent used UTC year-round, then run

```sh
./artery-migrate ini-import-schedule jobs offline/qBittorrent.conf --source-clock-is-utc
./bt queue jobs schedule
./bt queue jobs speed-mode
```

The source must explicitly enable scheduling and contain both alternate
rates, the named day selector and both Qt QTime records. Rates must be
0 (unlimited) or 32 through 2,097,151 KiB/s. The start must be on a
minute boundary. By default the inclusive end must be at second 59.999. For
example, a Friday window from 22:30:00.000 through 06:14:59.999 imports
as Friday 22:30 through Saturday 06:15 UTC, with an exclusive end.
For a schedule saved with the qBittorrent minute picker, append
`--end-exclusive` after `--source-clock-is-utc`. This accepts only a
whole-minute end such as 06:15:00.000. Artery switches back at 06:15,
one millisecond earlier than qBittorrent's inclusive endpoint. For any
other adjustment, use the operator-supplied `ini-schedule-utc` action below.

An identical repeat succeeds and preserves any Artery manual mode override.
A different existing schedule is refused. Normal rates and other queue
settings are preserved. Disabled, missing, malformed or ambiguous source
records are refused before publication. See [ADR 191](../../docs/adr/0191-import-explicit-qbittorrent-schedule.md).

## Import a static rate limit

Copy the qBittorrent INI file into the private input directory and explicitly
apply its primary download limit to the queue.

```sh
./artery-migrate ini jobs offline/qBittorrent.conf
./bt queue jobs limit
```

The command uses `Session\GlobalDLSpeedLimit` under `[BitTorrent]`. Pass
`--alternate` after the input file to use `Session\AlternativeGlobalDLSpeedLimit`
as the queue's static download limit. The tool converts a supported positive
KiB/s value to bytes per second and prints that value. A missing, duplicate,
zero or unsupported value leaves the queue limit untouched. The INI must be
UTF-8 and at most 1 MiB.

To apply an upload limit, select `ini-upload`.

```sh
./artery-migrate ini-upload jobs offline/qBittorrent.conf
./bt queue jobs upload-limit
```

This imports `Session\GlobalUPSpeedLimit` from `[BitTorrent]`. Pass
`--alternate` after the input file to select
`Session\AlternativeGlobalUPSpeedLimit`. Both keys store KiB/s in
[the pinned qBittorrent source](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/bittorrent/sessionimpl.cpp), in `globalUploadSpeedLimit()` and `altGlobalUploadSpeedLimit()`.
The importer accepts 32 through 2,097,151 KiB/s and prints the resulting
bytes per second. Zero, missing, duplicate and invalid values are refused.
The upload importer recognizes Qt escapes and the [reserved General section](https://github.com/qt/qtbase/blob/v6.10.2/src/corelib/io/qsettings.cpp#L1543-L1550).
Because [INI key case depends on the source platform](https://doc.qt.io/qt-6/qsettings.html#section-and-key-syntax), the selected upload key must use qBittorrent's exact capitalization. A case-only variant also prevents importing a conflicting value.
Each command updates only its selected queue ceiling and leaves the source
file untouched.

For legacy backups, see the [`bt queue migrate` command](../../README.md#migrate-a-local-qbittorrent-backup).
Legacy fastresume files use `qBt-firstLastPiecePriority`. An absent key
leaves priority disabled, and a present value must be integer 0 or 1.
The [WSL2 compatibility run](../../docs/compatibility/qbittorrent-migration.md)
covers both formats.

## Verify a magnet-only backup in an isolated Linux VM

Use the [migration driver setup](../../docs/compatibility/qbittorrent-migration.md#reproduce)
to build the three executables and prepare the pinned qBittorrent binary in a
disposable Linux VM. With `out` and `qbit` set as in that setup, run this
opt-in scenario in a fresh namespace and output directory.

```sh
trial=$(mktemp -d "$out/magnet-trial.XXXXXX")
timeout 180s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  "$out/verify" "$out/bt" "$out/artery-migrate" "$qbit" "$trial" --magnet-only
```

The scenario adds a synthetic magnet with no source of metadata to each
disposable profile. It checks for one rejected SQLite row and a skipped legacy
resume-only entry on both imports. The five full-data jobs still exercise
the existing migration and transfer checks. The four-argument invocation
runs the full-data scenario alone.

In both scenarios the driver turns on first and last piece priority for
one job in qBittorrent. It checks that the importer preserves the flag
on that job and leaves the control job unchanged. It then disables the
flag in Artery and verifies that a second import keeps the local choice.

## Use alternate caps in a UTC schedule

With qBittorrent closed, copy its INI into a private local directory
separate from the queue. Pass the UTC window you want Artery to use.

```sh
./artery-migrate ini-schedule-utc jobs offline/qBittorrent.conf sat,sun 22:00 06:00
./bt queue jobs schedule
```

Use `daily` or a comma-separated list of `mon,tue,wed,thu,fri,sat,sun`.
Times are UTC in `HH:MM`, with an inclusive start and exclusive end.
Overnight windows belong to their start day. Success replaces the saved
schedule. The static rates and upload ceiling retain their settings.

The command reads both `Session\AlternativeGlobalDLSpeedLimit` and
`Session\AlternativeGlobalUPSpeedLimit` under `[BitTorrent]` from the
same UTF-8 copy of at most 1 MiB. Each cap must be an explicit decimal
integer from 32 through 2,097,151 KiB/s. Missing, duplicate, ambiguous and
unsupported cap values are refused before the schedule is written.
Quoted multiline values and line continuations are also refused because
they can obscure cap records. The source file stays untouched.

qBittorrent saves its schedule times as Qt variants and evaluates them
in local wall time with an inclusive end. Its saved days, times,
scheduler enable flag and active rate mode are ignored by this command.
Choose the UTC window yourself, including any day changes needed when
crossing midnight. It stays fixed in UTC through local daylight-saving
changes. [Decision and source references](../../docs/adr/0094-offline-qbittorrent-speed-schedule.md)

## Import global seeding timer defaults

Stop both clients, back up the Artery queue and put a private offline
copy of the qBittorrent INI in a separate local directory. Keep the
queue stopped until the command finishes. To replace both defaults, run

```sh
./artery-migrate ini-share-defaults jobs offline/qBittorrent.conf
```

In `[BitTorrent]`, the keys `Session\GlobalMaxSeedingMinutes` and
`Session\GlobalMaxInactiveSeedingMinutes` must each appear once. Give
each a canonical decimal value from 0 through 525600 minutes or `-1`
to disable it. Zero is reached immediately. Keep comments on separate
lines. The UTF-8 input must fit in 1 MiB.

The command requires a disabled global ratio (`GlobalMaxRatio=-1`),
first-limit-wins mode (`ShareLimitsMode=MatchAny`) and stop action
(`ShareLimitAction=Stop`). Omitted policy keys use those defaults from
the pinned qBittorrent revision. The explicit enum name `Default` is
also supported for mode and action. A conflicting policy, duplicate or
ambiguous key, missing timer or detected active Artery daemon refuses
the import before updating either timer.

Only jobs configured to inherit a timer use its new default. Artery
withdraws public sharing when its timers expire and accounts for time
under its own rules. The command leaves the source file untouched and
imports only the two timer values.
[Decision and source references](../../docs/adr/0173-offline-qbittorrent-share-defaults.md)
