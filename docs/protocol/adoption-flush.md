# Adoption record flushes on Windows

Offline adoption holds the queue lease and command lock. On Windows, it
flushes the stage identity journal before replacing that record and before
allocating or copying payload bytes. It flushes the staged payload and the
revision marker before renaming the stage over the empty payload. It flushes
the final status file before replacing status and removing the marker and
journal.

A journal file flush failure leaves the empty payload in place and triggers
cleanup of the unpublished stage. A marker file flush failure leaves the
journal and stage available for retry. A status file flush failure leaves the published
payload and recovery records available for retry without crediting new
progress in status. A retry checks the recorded file identity and rehashes
recoverable bytes before crediting them. A substituted stage is refused even
if its contents match the source.

Use an ACL-private queue on local storage. Keep its ancestors and drive
mapping under trusted control and exclude other writers. Blood 0.0.22 has no
effective Windows directory barrier. The file flushes do not establish
power-loss ordering for directory entries created by rename or removed by
cleanup. Physical power-loss recovery has not been tested. Linux retains the
directory barriers in [ADR 0074](../adr/0074-adoption-durability.md).

## Native verification

On Windows x64 10.0.26300.0 with local NTFS and Blood 0.0.22, the focused
adoption tests injected failures at each of the three file flushes. A separate
CLI trial used an ACL-private queue and a five-byte synthetic source. A
controller held the marker open without delete sharing to block replacement.
A new invocation refused a byte-identical substitute for the journaled stage.
After the controller restored the original stage and removed the source, it
blocked status replacement the same way. The next invocation recovered from
the published payload, preserved all five bytes, credited one verified piece
in paused status, and removed the recovery records.
