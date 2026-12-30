# Copy verified packed queue images across Windows NTFS volumes

Extend the offline `bt queue ROOT move-payload ID ABSOLUTE_FILE --copy-across`
operation in [ADR 0174](0174-offline-cross-mount-payload-copy.md) and
[ADR 0180](0180-multifile-cross-device-copy.md) to Windows x64. Use the
drive-absolute, fixed local NTFS and private ACL boundary of
[ADR 0198](0198-windows-payload-relocation.md). Require distinct held volume
identities. Operators keep both ancestor chains and drive mappings stable,
with no concurrent writers outside the queue locks.

Keep the version 2 copy intent and stage identity, bounded packed-file
copy, piece and zero-padding verification, and receipt. Refuse existing
destinations and preserve unrecorded stages. Use a directory-relative,
no-follow DELETE handle to publish without replacement or to remove an
identified file. Check the volume, complete file ID, link count and
reparse attributes on the mutation handle. Windows removal requires
NTFS to accept handle-based POSIX disposition so the name disappears
while verification handles remain open. Refuse an unsupported disposition.

Use uppercase 8.3 stage names and skip names that match the requested
destination case-insensitively. This prevents an automatically generated
short alias for a long stage name from occupying the final name.

Flush and close the stage writer, then reopen the identified stage to
verify its bytes and record its final last-write timestamp. Verify the final
image before removing the source. A retry may complete from an identified,
reverified publication. Cancellation requires the verified original and
an absent final target. Blood 0.0.22 cannot flush Windows directory metadata.
File flushes, atomic journal publication and process-restart recovery
provide no guarantee of metadata ordering across power loss.
