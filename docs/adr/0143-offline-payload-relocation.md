# Move a verified single-file queue payload without breaking seeding

[ADR 0149](0149-contiguous-payload-moves.md) extends the eligible layouts to contiguous multi-file images.

## Decision

Support an explicit offline operation on native Linux local filesystems.
`bt queue ROOT move-payload ID ABSOLUTE_FILE` names a new regular file in
an existing private directory on the same filesystem. Check the held
directories against the [Linux filesystem identifiers](https://github.com/torvalds/linux/blob/v6.12/include/uapi/linux/magic.h)
for the ext family, XFS, Btrfs and tmpfs. Require the kernel and filesystem
to support [no-replace rename](https://man7.org/linux/man-pages/man2/rename.2.html)
and directory sync. The filesystem type cannot prove the backing device
is local. Operators must exclude remotely backed volumes. A tmpfs move
survives a process restart only while the mount exists. The operator chooses
the full destination, including its leaf. No torrent name or peer input
selects a write location. The command keeps the queue directory, job ID,
metadata, revision and transfer settings. No daemon or remote control can
select a destination. Keep paths out of transfer status and network errors.

A [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) multi-file image
concatenates its files and [BEP 52](https://www.bittorrent.org/beps/bep_0052.html)
can introduce alignment gaps. Accept only a public job whose one file
occupies the entire image, from offset zero with no padding. Require a
matching complete status and metainfo, no adoption in progress, and a
resume or recheck command. Verify every piece from the held file even
when the queue has a fast-resume record. Existing
[completion exports](0021-completion-filesystem.md) remain the way to
materialize directory trees.

## Authority and recovery

1. Take the queue lease before the command lock. Walk both paths one
   component at a time without following links. Limit the absolute target
   to 1,024 bytes and 64 components of at most 255 bytes each. Reject empty
   components, dot segments, unsafe leaves and destinations inside the
   queue or the configured completion root. Require owner-only job and
   destination directories, a singly linked regular image owned by the
   caller, the exact length and stable file identities. Retain the trusted
   account, private ancestors and stable mounts required by
   [the storage policy](../../SECURITY.md).
2. Flush the verified file. Persist a private bounded `payload-location.json`
   in the job directory with its job ID, starting revision, absolute
   target, both directory identities and file identity and length. Write
   the prepared record atomically with a file and parent directory barrier.
   Revalidate the source entry against the held file. Use the existing
   Linux `renameat2` binding with the two directory handles and
   `RENAME_NOREPLACE`. Never copy across volumes, replace a destination,
   or delete a conflicting entry. If the kernel refuses the call as
   unsupported, remove only a preparation created by this invocation.
   First verify the unchanged source, absent target, directory identities
   and exact prepared record. Sync the source directory after removal.
   Preserve all ambiguous outcomes for recovery.
3. Confirm that only the destination names the held file. Sync the
   destination and source directories before durably committing the record.
   Repeating the same command after interruption must check identities,
   rehash the surviving file and either retry the rename or finish the
   barriers and commit. A separate durable `payload-moved` receipt binds
   the journal digest to the post-rename change time. A journal without a
   receipt is prepared. A receipt without a matching journal is damaged.
   A completed retry is idempotent. Neither stale status nor a restarted
   daemon may authorize a different destination. A new completion root
   blocks a conflicting rename. It cannot prevent finishing a rename
   that already took place, since recovery writes only in the job folder.
4. Use `bt queue ROOT cancel-move ID` to abandon a prepared move while
   the original verified file still occupies the source. Remove just the
   prepared record and sync its parent. A retry without either record
   rechecks the intact source and repeats the directory sync. Never undo a
   completed rename.
   Leave missing or ambiguous identities intact for operator recovery.

A pending or malformed record blocks ordinary payload access and reuse.
A committed location survives later commands, removal and restart. Reopen
its file read-only under the recorded parent and check identity every time.
Reject an unexpected old payload, missing target, changed parent or
replacement file. Do not apply a checkpoint to a moved image. A failed
rehash must never start a download into it. Continue charging its logical
bytes to the queue, including after removal. Existing hash, upload, sharing,
privacy and completion checks remain in force.

## Evidence required

Exercise no-replace conflicts, changed files and parents, interruption on
both sides of rename, failed persistence and cancellation. In a disposable
loopback-only Linux namespace move synthetic content, restart the daemon,
recheck and seed it to a separate process, compare bytes and verify the
budget. Fail closed on unsupported platforms and filesystems. Process
recovery tests cannot establish power-loss behavior. Windows, cross-volume
copies and multi-file moves need separate designs and evidence.
