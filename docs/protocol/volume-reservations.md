# Queue payload volume reservations

In reserve mode, the queue coordinates preallocation attempts for payloads on
the same volume. Each worker measures space from its opened payload. It waits
for any in-flight reservation on that volume to finish allocation and sync
before using a fresh measurement. An unidentified volume waits for all other
reservations, and new reservations wait for it.

When the additional space required exceeds the bytes available to the caller,
the job enters `storage-full`. On supported Windows NTFS files, this compares
the growth needed beyond the current allocation. On Linux, the early check
applies to empty files with no backing blocks and uses total free blocks as
an upper bound, including blocks reserved for privileged callers. For other
Linux files, the OS determines what the requested range still needs, including
any holes. If the
measurement is unavailable, the existing OS allocator decides whether the
reservation can proceed.

The claim ends when the reservation attempt settles, including on error.
The logical image and queue payload ceilings still apply. Sparse mode skips
the physical admission check. The coordination covers a single scheduler and
follows the volume identities reported by Windows and Linux. Distinct Linux
device identities can still share a backing storage pool.
Other processes, sparse writes, imports, and exports can consume space during
an attempt. The allocator and sync can still report `storage-full`.
