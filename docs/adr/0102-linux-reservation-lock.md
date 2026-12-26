# 0102. Coordinate Linux queue reservations across daemons

Extend the opt-in reservation lock to Linux x86-64 and arm64 using the existing
Blood 0.0.22 filesystem capabilities. Cooperating daemons run under one
effective UID and use one preprovisioned `reservation.lock` per payload
device on a local filesystem supporting advisory file locks and reservation.

Require a strict absolute directory path and walk it with descriptor-relative
no-follow directory opens. Require the final directory to be owned by the
effective UID with mode 0700 and the regular, singly linked file to be owned
by that UID with mode 0600. Open the existing leaf without following links
or blocking on a FIFO. Check the entry against the open descriptor, retain
the directory and file identities from configuration, and verify them at
admission. Compare the open payload's device to the lock's device.

Keep the scheduler claim and the nonblocking advisory lock through allocation
and stable sync. Reuse the existing cancellation, stop and revision checks
and 20 ms contention polling. Bound each Linux admission to 500 waits and
return the job to checking on exhaustion.

The operator keeps the coordination file, its ancestors, and mounts stable
while the daemons run. Identity checks detect observed replacements. Linux
allows rename and unlink while descriptors are open. Use trusted ancestors
and a fixed local mount. This coordination applies to cooperating reserve-mode
workers. Other writers can still consume available space.
