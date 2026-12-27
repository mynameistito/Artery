# Copy a verified public single-file payload across Linux devices

Expose an explicit offline move for completed public single-file images
without padding. Keep the lease before the command lock and the path,
filesystem and rehash rules of [ADR 0143](0143-offline-payload-relocation.md).
Require different device IDs on the held directories. Same-device bind
aliases and unsupported filesystems fail before preparation. The operator
must keep both directories and their ancestors private and mounts stable.

Check available destination bytes against the full logical length. Write a
durable copy intent before creating a reserved, exclusive no-follow stage
in the destination directory. Record the stage identity before writing
bytes. Copy in chunks of at most 64 KiB, sync and verify every piece. Write
a versioned location record binding the destination inode and verified
stamp before publishing with a no-replace rename and syncing the directory.
The capacity check is a sample. Concurrent allocations can still fail.

Recover by reopening held directories and matching the recorded identities.
An identified unpublished stage can be recopied from the verified original
after checking capacity for a full fresh allocation. Logical bytes in the
stage cannot establish that overwriting them requires no new blocks. If
space is insufficient, cancellation can release the identified stage
before a fresh attempt checks capacity again.
An unrecorded stage is ambiguous and must be preserved. With the original
intact and no published image, cancellation can clear the intent while
leaving that entry in place. Fresh attempts select the first vacant name
from 64 job-specific slots, so a preserved entry leaves other slots available.
Exhaustion requires operator inspection. A published image
must match the location record and pass a fresh rehash before removing the
original. With both files present, verify the exact original again before
directory-relative removal under the private-directory contract. Recheck
the source entry immediately before removal. Preserve conflicts and refuse
removal when the recorded identity or verified stamp disagrees. With the
source missing, finish only from the identified, reverified published
image. Sync the source directory and seal the location with the existing
receipt mechanism. Ordinary queue access refuses an unsealed copy.

Apply the current completion-root exclusion before each publication. A
later completion-root change still permits recovery from a final entry
that matches the recorded stage inode and passes verification. Recovery
in that case needs no new publication in the destination directory.

Cancellation requires an intact verified source and no published image.
Preserve ambiguous entries for operator inspection. Linux process tests
can exercise interruptions and conflicts. They cannot establish power-loss
behavior.
