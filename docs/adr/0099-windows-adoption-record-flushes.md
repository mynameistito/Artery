# 0099. Flush adoption recovery records on Windows

Extend the ordering in [ADR 0074](0074-adoption-durability.md) to flush the
Windows stage identity journal, revision marker and final status file before
each atomic replacement. Keep the queue lease and command lock through
publication and cleanup. Keep the Linux directory barriers.

Windows has no effective directory barrier in this Blood runtime. The file
flushes improve the persistence of record contents. Rename and unlink ordering
across physical power loss remains unverified. Use an ACL-private queue on
local storage with trusted ancestors and a stable drive mapping.
