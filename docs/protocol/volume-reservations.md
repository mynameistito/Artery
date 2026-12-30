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
the physical admission check. By default, coordination covers a single scheduler and
follows the volume identities reported by Windows and Linux. Distinct Linux
device identities can still share a backing storage pool.
Other processes, sparse writes, imports, and exports can consume space during
an attempt. The allocator and sync can still report `storage-full`.

## Cooperative locking on Windows

Windows x64 daemons with separate queue roots can coordinate reservations by
passing `--reservation-lock-dir DIR` after the queue arguments and before any
API flags. Use the same absolute directory and a pre-existing, dedicated
`reservation.lock` file for all participating daemons. The file may be empty.
It must be regular, singly linked and writable by the account running them.
Keep it outside all queues and payload directories.

The directory chain and file must be ACL-private and stable for the entire
life of every participating daemon. Use a fixed local NTFS drive and keep the
drive mapping stable. Artery checks volume and file identities. Windows opens
allow delete sharing, so the checks cannot enforce replacement protection on
paths writable by other users. Never rename, replace or unlink the file or
its ancestors while a participant is running.

Each reserve-mode job must use the same volume GUID as the lock file. An
unsupported platform, invalid lock path, unverifiable identity or mismatched
volume fails closed. Contending workers wait outside the scheduler mutex and
check cancellation, shutdown and job revision. Once admitted, the worker
resamples space and holds the lock through allocation and stable sync.
Windows releases the lock when its handle closes, including on process exit.

For a public job, each reservation attempt emits one `reservation-wait`
queue event when its first lock attempt reports contention. The job phase
remains `checking` while it waits. Read the queue journal with a version of
Artery that recognizes the new event. An older reader rejects the entire journal
page if it contains this event. An older daemon starts a fresh activity
history when it cannot read the previous journal.

### Windows process fixture

On Windows x64, use Blood 0.0.22 and an account-private NTFS temporary
directory. Build the daemon and the standalone fixture in sequence.

```powershell
$env:BLOOD_JOBS = '1'
$env:BLOOD_THREADS = '1'
blood build --dev daemon.main -o arteryd.exe
blood build --dev interop.reservation.main -o reservation.exe
.\reservation.exe "$PWD\arteryd.exe"
```

The fixture holds the shared lock and waits for each daemon's
`reservation-wait` event on a separate queue root. It requests shutdown of
one daemon while holding the lock, checks its exit and empty payload, and
then releases the lock. The other two daemons reserve their payloads. The
peer endpoint is an ephemeral loopback listener and serves no payload.

Verified on Windows 11 Pro x64 build 26300 with Blood 0.0.22, compiler
`#bf91a928` and store `#97d9c993`. The stopped daemon exited successfully
with an empty payload while the lock stayed held. The two remaining daemons
advanced to downloading after release, and both 32,768-byte reserved images
matched the expected zero-filled bytes.

## Cooperative locking on Linux

Use the [Linux setup](storage.md) and the [lock requirements](../adr/0102-linux-reservation-lock.md)
on a trusted local filesystem. For the process fixture, set `TMPDIR` to
a fresh private directory on the target filesystem. Run the following
commands inside a loopback-only namespace with the pinned toolchain.

```sh
blood test --timeout 30 -k 'cooperative reservation'
blood build daemon.main --dev -o "$PWD/arteryd"
blood build interop.reservation.main --dev -o "$PWD/reservation"
./reservation "$PWD/arteryd"
```

At `805afdc`, [disposable Linux checks](../compatibility/ssh-gift.md)
used Debian 13 x86-64 with kernel 6.12.96+deb13-amd64 on tmpfs and
a separate User-Mode Linux 6.12.113 ext4 filesystem. Both runs observed
all three queue daemons waiting on one lock. The stopped daemon left
its payload empty while the lock was still held. Both remaining jobs
reserved byte-checked payloads after release. The separate ext4
[recovery trial](storage.md#linux-filesystem-checks-on-disposable-guests)
in that batch timed out. Two [AArch64 trials under QEMU](../compatibility/linux-arm64.md#emulated-volume-reservations)
passed at `7946c52` on tmpfs and rootfs. Native ARM64 hardware remains
untested.
