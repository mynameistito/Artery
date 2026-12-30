# 0093. Coordinate Windows queue reservations across daemons

On Windows x64, allow cooperating daemons to opt in to the same pre-existing
`reservation.lock` in an explicitly configured directory on a fixed local NTFS
volume. The operator provisions an ACL-private, stable directory chain and
file for the account running all participating daemons. The lock file is
regular, singly linked, and dedicated to reservation coordination.

Use the existing completion filesystem boundary to open the directory and
file without following reparse points. Record their identities at startup.
Pin the directory while waiting and verify the configured path and lock
identity again after acquiring the lock. Require the lock and opened payload
to report the same volume GUID. Refuse unverifiable identities.

Keep the scheduler's local claim first. Wait on the file lock outside the
scheduler mutex, retry only contention, and check cancellation, stop and job
revision. Sample free space after admission and hold the lock through stable
sync. Close the lock handle on every exit. Sparse mode bypasses admission.
Record the first contended attempt for a public job in the bounded queue
journal. Keep the job in its existing checking phase.

Blood's Windows opens allow delete sharing. Identity checks detect observed
replacement but cannot prevent races with writers that can rename or replace
the directory, lock file, or drive mapping. The operator must keep those
paths stable while any participant runs.
