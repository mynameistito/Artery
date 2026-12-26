# 0076. Coordinate queue payload reservations by volume

Reserve-mode queue workers take an exclusive in-flight claim on the volume of
the opened payload before calling the existing allocator. Workers on the same
volume wait and sample caller-available space again after the claim settles.
Hold the claim through allocation and stable sync, then release it on every
exit. An unidentified volume conflicts with every claim in the scheduler.

Use the existing completion platform boundary and its already granted volume
queries. Windows uses the volume GUID and the validated NTFS allocation size.
Linux uses the descriptor's device identity and `fstatvfs`. Linux block counts
cannot establish backing for a particular range, so only a file with zero
length and zero blocks contributes a known demand on Linux. If the platform
cannot establish available bytes or demand, keep the OS allocation attempt and
its error handling.

See [ADR 0021](0021-completion-filesystem.md) for Linux space reporting and
[ADR 0056](0056-windows-queue-reservation.md) for the NTFS allocator.

Claims are process-local and apply only to scheduled reserve-mode allocation.
Logical queue and image limits still apply separately. Sparse jobs, completion
exports, adoption, and other writers can change available space independently.
