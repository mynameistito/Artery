# Migrate a qBittorrent SQLite backup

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

The importer accepts up to 10,000 rows from the SQLite schema v8 written by
qBittorrent 5.1.4 and schema v10 at the qBittorrent revision in
[the migration decision](../../docs/adr/0016-qbittorrent-sqlite-import.md).
Each valid row becomes a paused job with an empty payload and zero verified
bytes. The importer uses the metainfo identity, validates the database ID and
full resume hashes, and imports valid categories, tags, sequential selection
and file ranks. Rank 0 skips a file, 1–4 become normal, and 5–7 become high.
Private torrents, incomplete magnet entries, invalid labels or ranks, and v2
torrents without sufficient data to verify their piece layers are rejected.
Source paths, renamed files, peer addresses, tracker settings, credentials,
queue order, running state and completion state grant no authority.

The SQLite command prints JSON counts for `added`, `existing` and `rejected`.
Existing queue entries, including removed job records, are left alone. Exit
status is 1 when any row is rejected or when the operation fails. Successfully
published jobs persist if a later row or queue write fails. Use `bt queue jobs
adopt ID SOURCE_IMAGE` with an explicitly selected local image to verify and
adopt existing bytes separately.

## Import a download limit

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

For legacy backups, see the [`bt queue migrate` command](../../README.md#migrate-a-local-qbittorrent-backup).
The [WSL2 compatibility run](../../docs/compatibility/qbittorrent-migration.md)
covers both formats.
