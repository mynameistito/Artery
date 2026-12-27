# Queue settings backups

Stop the daemon before creating or restoring a settings backup. In these examples, `jobs` is the queue directory.

```sh
bt queue jobs backup settings.json
bt queue jobs restore settings.json
```

Use a new output file outside the queue directory and protect it as private data. The current format, version 7, records each public job's torrent identifier, command revision, labels, file priorities, piece selection mode, first/last-piece priority and upload and download caps. It also records the queue download limit and upload ceiling, the saved UTC bandwidth schedule, storage allocation mode, per-image limit, queue payload budget and [queue and category seeding timers](bandwidth.md#seeding-and-inactivity-timers). The first/last-piece priority field is a required JSON boolean. A saved `false` disables the setting on restore. An unset or disabled schedule is encoded as `null` and restores to `off`. Unset caps are saved and restored as `0`, which clears the corresponding limit. An unset storage policy is saved and restored as sparse allocation with an unlimited per-image size.

Version 7 stores both queue timer defaults and the complete category timer table. The table has at most 64 rules in ascending category order and is bounded to 16 KiB. The exported generation is always zero. Restore replaces the destination table, so an empty table clears existing rules. A table change advances the destination queue generation once. A restored category change advances the corresponding destination label revision once. Timer counters and upload grants stay local to the queue.

The backup omits the local timer generation. Version 7 restore therefore needs a readable destination timer snapshot and guard if the queue has used timers. If either is damaged, first recover the intact destination files together from a consistent offline copy. Deleting them can reuse a generation. For an individual damaged label file the job retains the last bound category revision, so an explicit restore can replace the damaged contents and advance past that revision. Unsafe paths still block restore.

Version 1 restores labels, file priorities and the queue download limit. Version 2 also restores piece selection. Both preserve the saved schedule, job caps and storage policy. Version 3 adds schedule, job caps, allocation and per-image limit. Version 4 adds the queue payload budget. Version 5 adds the queue upload ceiling. Version 6 adds first/last-piece priority. Versions 1 through 5 preserve each job's current first/last-piece priority. Versions 1 through 6 preserve the destination queue timer defaults and category rules, including during recovery. All versions leave the machine-specific completion directory and receipts unchanged.

Restore accepts the compact JSON emitted by Artery, up to 128 MiB and 10,032 jobs. It checks the complete document, including record counts, allowed fields, setting values and duplicate jobs, before starting to apply it. Each job must already exist with matching non-private metainfo and the same command revision. Restore applies settings to the listed jobs and leaves other jobs alone. Private jobs are excluded. The file contains no payloads, metainfo, filesystem paths, credentials, peer addresses, tracker approvals or transfer state.

## Compatibility after updating rates

A version 5 or later restore writes both normal queue limits in one
`normal-rates-v1` record, even if the queue previously used separate
files. A version 1 through 4 restore changes only the download limit and
preserves the upload ceiling. Once the pair exists, all current writers use it.
**Do not downgrade or run an older daemon or client against that queue.**
Older versions can read stale limits or treat them as unlimited. Keep a
private copy of the original queue before migrating if rollback is required.
A version 1 through 4 restore first checks that it can preserve the
upload ceiling in an existing pair. If that read fails, the restore
leaves the queue untouched. [Repair both limits](bandwidth.md#saving-both-normal-rates)
before trying again, or restore a version 5 or later backup containing both.

## Recovering an interrupted restore

Restore saves the validated input in `settings-restore.pending` inside the queue before replacing the settings files. It removes the record after every replacement succeeds. Until then, the daemon, backups and commands that change these settings or job revisions refuse to proceed. A read-only command may show some settings already applied.

If the pair was damaged **after** a version 1 through 4 restore started,
the pending journal blocks the normal repair command. Stop all queue users
and preserve a private copy. Restore the intact `normal-rates-v1` file
from a trusted copy of that queue by atomic replacement, then replay the
journal. The older backup has no upload ceiling to recover on its own.

Resolve the filesystem error, then repeat the restore with the same backup. If the original backup is unavailable, use the pending record as the source.

```sh
bt queue jobs restore jobs/settings-restore.pending
```

Recovery revalidates every job against the queue and reapplies the same settings. Queue timer settings and job categories that already match the backup keep their destination generations and revisions. Keep the queue private, use a local filesystem, and keep the pending record until recovery completes. This procedure covers process interruptions and ordinary I/O failures. Power-loss durability has not been verified.
