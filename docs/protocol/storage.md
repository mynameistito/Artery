# Queue storage

`bt queue ROOT storage` shows the allocation policy and `max_image_bytes`. Set the policy while the queue is stopped.

```text
bt queue ROOT storage sparse 10737418240
bt queue ROOT storage reserve 10737418240
bt queue ROOT fast-resume-enable
```

`sparse` is the default. It writes verified pieces at their offsets as they arrive. The filesystem determines whether holes use physical space. `max_image_bytes` limits each logical image, including alignment and padding, before a download or a new adoption writes. `0` uses the existing metainfo ceiling. This setting does not cap total volume usage. Manual `recheck` can still verify an existing image after the limit is reduced.

`reserve` asks the filesystem to allocate the image before writes. Blood 0.0.22 uses `posix_fallocate` on Linux. On macOS the first-party API can reserve the whole image only if the file is empty. Windows x64 uses the [local NTFS allocation boundary](../adr/0056-windows-queue-reservation.md) on regular, singly linked files. Sparse, compressed, offline and reparse-point files are refused. The Windows path extends EOF as needed so the allocation can survive close. The queue still verifies pieces independently. `bt queue ROOT storage-budget` reports available bytes on supported [Linux](../adr/0021-completion-filesystem.md) and [Windows](../adr/0025-windows-completion-filesystem.md) filesystems. An unavailable result is `null`. The reservation itself checks space with the OS, and writes also handle `ENOSPC`. A volume that has run out of space may be unable to publish a status record.

[Reservation coordination](../adr/0076-volume-reservations.md) serializes simultaneous allocations on the same volume within a queue scheduler. Each waiting worker checks the stop marker and job revision. Once admitted, it checks space again and holds the claim through allocation and sync. A volume with unknown identity conflicts with every active claim. Windows uses volume GUIDs and NTFS allocation size. Linux uses the open file's device number and treats the demand as known only for zero length with zero allocated blocks. When the estimate is unavailable, the OS allocator still decides. Sparse writes, daemons outside the lock group, and other programs can consume space independently.

Separate queue daemons can coordinate reserve-mode allocation with `--reservation-lock-dir DIR` before any API flags. See the [Windows NTFS setup](volume-reservations.md#cooperative-locking-on-windows) and the [Linux decision](../adr/0102-linux-reservation-lock.md).

On Linux x86-64 or arm64, provision one absolute coordination directory per payload device on a local filesystem supporting advisory locks and file reservation. Run the participating daemons under the same effective UID. As that account, create the directory with mode `0700` and an empty `reservation.lock` inside it with mode `0600` before starting any daemon. For example, run `mkdir -m 700 -- "$lock_dir"` followed by `(umask 077; set -C; : > "$lock_dir/reservation.lock")` during initial setup. Use trusted ancestors and keep the directory chain, file and mount stable until every participant stops. The path must contain ordinary components without symlinks, repeated separators, dot segments or a trailing separator. The file must be regular and singly linked. Each daemon checks the directory and file identities again at admission and requires the payload descriptor to report the same device.

Linux workers try the advisory lock without blocking, check for stop, revision changes and task cancellation between attempts, and return to checking after 500 waits of 20 ms in a single admission. The lock covers the space check, reservation and stable sync. Public jobs record the first contention event in each admission.

To exercise the Linux regression tests, use a symlink-free absolute temporary directory on a local filesystem that supports advisory locks, hard links and `posix_fallocate`, with umask `022`. Run `blood test --timeout 30 -k "Linux cooperative reservation"`. For the independent-process fixture, build `daemon.main` and `interop.reservation.main`, then run `./reservation "$PWD/arteryd"` in an isolated loopback-only environment. The fixture verifies contention with three separate daemons, shutdown while the lock stays held, and byte checks on two reservations after release.

The queue reports `storage-limit`, `storage-full` or `storage-unsupported` when it stops for one of these conditions. After changing the policy or freeing space, issue `bt queue ROOT resume ID`. The storage policy and fast-resume key are local to the queue. Keep a separate copy of any configuration you need when rebuilding a queue.

## Move a completed payload on Linux

Stop the queue. Choose a completed public job with a nonempty image.
For a multi-file job, Artery checks the file order and every byte of
piece padding or v2 alignment space. Those bytes must be zero even
when the torrent's piece hashes exclude them. Empty files are allowed.
The whole backing image counts against the storage budget. Create a
private destination directory on the same local mount, outside both
the queue and its configured completion root. Supply a new absolute
filename and the full job ID.

```text
bt queue ROOT move-payload ID /srv/finished/example.bin
```

Artery verifies all pieces and moves the backing file without replacing
another entry. A multi-file job stays packed in **one file**. To create
a directory tree, use
[completion export](completion.md). The job keeps its ID, revision and settings. Restart the queue to
seed the new file. A later `recheck` reads the moved file without
allocating, redownloading or writing to it. A changed file or parent
directory blocks access. The queue continues to count the file's logical
length against `storage-budget` after removal.

If interrupted, stop the queue and repeat the exact command. It verifies
the file identity and bytes on either side of the rename. While the
original still occupies the queue, `bt queue ROOT cancel-move ID` can
clear the preparation. After the rename only the original target can
finish the move. Preserve both paths and the job's `payload-location.json`
and `payload-moved` records if recovery fails. A different target,
a second move, a missing file or two competing entries require operator
attention. Never substitute a file or edit the records to force recovery.

Use an operator-controlled local ext-family, XFS, Btrfs or tmpfs mount
with no-replace rename and directory sync support. Keep a separate backup.
A tmpfs file disappears with the mount. See
[the relocation decision](../adr/0143-offline-payload-relocation.md)
for the identity checks, [ADR 0149](../adr/0149-contiguous-payload-moves.md)
for contiguous layouts and [ADR 0160](../adr/0160-padded-payload-moves.md)
for padding and alignment. Moving to a separate bind mount can fail even when
both paths are on the same device. If the kernel refuses the rename with
`EXDEV`, Artery removes a new preparation only after confirming the original
file, directories, absent target and unchanged journal. A previous pending
move still requires its original target or explicit cancellation.

## Move a completed payload on Windows

Stop the queue and use the same move or cancellation command as on Linux.
Choose a new drive-absolute filename on the same fixed, local NTFS volume
on Windows x64. Protect both directories with private ACLs and keep the
drive mapping stable. Artery verifies the file identity and all pieces
after the rename. [Recovery](../adr/0198-windows-payload-relocation.md)
covers process interruption. Directory durability after power loss remains
unverified.

For a [copy across two fixed NTFS volumes](../adr/0203-windows-cross-volume-copy.md), use a new destination on the other drive.

```text
bt queue ROOT move-payload ID D:\Finished\example.bin --copy-across
```

Keep both directories private and the queue stopped. Reserve space for the
whole packed image. Artery closes and verifies the staged copy before
publishing it, then verifies the destination before deleting the original.
To recover from interruption, repeat the same command. Before publication,
use `bt queue ROOT cancel-move ID` if the original still verifies. The move
requires NTFS support for POSIX file disposition. Power-loss recovery
remains unverified.

## Copy a completed file across Linux filesystems

For a completed public single-file or [packed multi-file image](../adr/0180-multifile-cross-device-copy.md), use a private
directory on a different supported local device. Reserve enough free space
for the whole file. Stop the queue and keep both mounts in place.

```text
bt queue ROOT move-payload ID /mnt/finished/example.bin --copy-across
```

The flag requires different device IDs. A bind mount of the same
filesystem does not qualify. Artery copies to an exclusive staging file,
syncs it, verifies each piece, then publishes without overwriting the
target. It syncs the destination directory and verifies the original
again before removing it. Keep the original queue and the destination
private even after the move. The queue still charges the logical size.

After an interruption, repeat the same command with the flag. Before
publication you can run `bt queue ROOT cancel-move ID` instead if the
original still verifies. Artery leaves unrecognized files untouched.
Preserve both directories and the job records if recovery fails. In
particular, keep `payload-copy.json`, `payload-copy-stage.json`,
`payload-location.json` and `payload-moved` if present. Once the target
has been published, finish the move by retrying. See [ADR 0174](../adr/0174-offline-cross-mount-payload-copy.md)
for the identity and recovery rules.

## Adoption recovery

Run `bt queue ROOT adopt ID SOURCE` with the queue stopped and the job paused. On Linux filesystems that support the required flushes, adoption flushes the staged image, durably publishes the revision marker, and flushes the job directory after renaming the payload. It publishes durable status before removing the marker.

Retry the same command after an interruption. If the payload is still empty and the journal identifies a populated stage, adoption rehashes and flushes the stage in place. This works after another pause and without the original source. A partially written stage can contribute verified pieces. If no pieces pass verification, an explicit retry with a readable source can replace the confirmed stage. If the stage is empty or missing, adoption needs the source to prepare a new image. If the payload was already published, adoption verifies that the payload identity matches the journal, rehashes and flushes the existing bytes, and on Linux retries the directory barrier. A repeated pause does not invalidate that identity.

Pending adoption blocks resume and recheck, including commands already queued at restart. For an older interrupted adoption with only the revision marker, explicitly rerun adoption. It can clear the marker by verifying the existing queue payload in place and checking that at least one piece matches. A journal with a mismatched identity still blocks recovery. Remove the job and use the offline discard command to release the adoption records while retaining the published bytes. Windows supports process recovery with atomic record replacement and payload flushes. Physical power-loss recovery has not been exercised.

To free the storage budget charged to an interrupted stage after removing its job, stop the queue and run `bt queue ROOT discard-adoption ID`. This deletes the stage identified by the journal and preserves the published payload and unrecognized files.

## Fast resume

Fast resume is disabled by default. Enable it while the queue is stopped, on a private Linux ext-family filesystem with subsecond change timestamps. The queue writes an exclusive `0600` staging file, flushes and closes it, then publishes `fast-resume.key` and flushes the queue directory. If the process exits before publication, rerun `fast-resume-enable` to replace the abandoned private staging file. If the final key already exists, enabling again refuses to replace it. Keep the root and its job directories private, and keep the queue key private even if the bitmap is exposed. Removing the key while the queue is stopped disables fast resume. Windows, macOS, network filesystems, overlays, tmpfs, and filesystems that lack suitable metadata use ordinary piece verification.

Each checkpoint authenticates the bitmap with HMAC-SHA-256 and binds it to the queue root identity, Linux boot ID, SHA-256 of the torrent info, device and inode, logical length, modification time, and inode change time. The reader uses a bounded, no-follow open, rejects multiply linked files and checks the payload descriptor against its path. It derives byte and piece counts from the authenticated bitmap. It checks the payload stamp again before accepting the result. Imported and backup completion data have no role in this calculation.

The daemon keeps its writer lease through verification and publication. It can publish a checkpoint after verifying an existing image or after its download workers have joined. It flushes the image, checks that the on-disk stamp still matches the one observed before verification, waits for the filesystem timestamp to advance, and publishes by flushing a new sibling file, renaming it and flushing the job directory. Leftover staging files are ignored. An active transfer can invalidate a checkpoint before it can publish a replacement. Recovery then rehashes the available pieces and fetches the missing ones. A new boot also requires full verification. `recheck` always reads and hashes the payload, even with a valid checkpoint.

Queue resume and manual recheck flush the payload before crediting newly verified pieces. Completion also requires a successful payload flush when a fast-resume checkpoint matches. After a failed flush, a matching authenticated checkpoint can substantiate earlier progress. A changed image invalidates the previous count, which the queue rebuilds after a successful flush. Checkpoint publication remains best-effort after that flush.

Use the queue under one trusted account with no shared payload writers. Keep ancestor directories, mount topology and system clock under trusted control. Filesystem or VM snapshot rollback and raw filesystem alteration are outside the checkpoint boundary. Power-loss durability and macOS allocation were not exercised.

## Reproduce

Build with Blood 0.0.22 and its matching standard store. Run the independent-process fixture from an ext4 directory. Give it a path that does not yet exist.

```sh
blood build bt.main --dev -o "$PWD/bt"
blood build daemon.main --dev -o "$PWD/arteryd"
blood build interop.main --dev -o "$PWD/interop"
./interop queue-storage "$PWD/bt" "$PWD/arteryd" "$PWD/storage-trial"
./interop move-payload "$PWD/bt" "$PWD/arteryd" "$PWD/storage-move"
mkdir -p "$PWD/storage-test-tmp"
TMPDIR="$PWD/storage-test-tmp" blood test --timeout 30 -k 'fast resume'
```

The move trial checks contiguous public v1, v2 and hybrid images,
a nested empty file, a v2 alignment gap and explicit hybrid padding.
To test mount boundaries, use a disposable Linux mount and
network namespace with only loopback. Before starting the fixture, provide
two empty private directories next to the requested output directory.
For output `storage-move`, mount a fresh tmpfs at `storage-move-other`
and bind an empty directory from the original mount to `storage-move-bind`.
Confirm distinct mount IDs, give both paths to the unprivileged test user
and set `ARTERY_MOVE_MOUNT_TRIAL=1`. The fixture checks both refusals, the
original inode and bytes, the budget and the absence of relocation records.
It then exercises the explicit cross-device command.

On Debian 13 x86-64 (shared KVM, Linux 6.12.96, AMD EPYC 9254) the
opt-in run refused an occupied target and 64 occupied staging names.
With just the first staging name occupied, the copy to a separate tmpfs
succeeded. A replacement source blocked recovery of a missing receipt.
After the fixture removed the replacement, retry sealed the recorded
destination and preserved the unrelated staging file. A fresh daemon
seeded all 530,009 bytes to another Artery process. The fixture compared
the bytes and checked the storage charge after removing the job.
These trials cover interrupted operations. Power-loss behavior remains
unverified.

On Debian 13 x86-64 with Blood 0.0.22, the isolated move trial passed
both mount checks. The Artery daemon seeded an exact 530,009-byte file
and all five multi-file images. The fixture compared the three exported
files for each image. The aligned v2 image occupied 262,146 logical bytes
and reported five payload bytes. The fixture changed one alignment byte
and confirmed relocation failed even though piece verification succeeded.
The padded hybrid counted all 524,288 bytes toward progress. These results
cover the move fixture on shared virtual hardware. The separate qBittorrent
Cancel experiment in the same guest failed.

On WSL2 Linux 6.18.58.1 using ext4 and the Artery peer built from this checkout, four earlier trials killed the daemon at 1,048,576 of 33,554,439 bytes. The replacement seeder sent the remaining 32,505,863 bytes in each trial. After introducing the Fast picker, an assumption that all surviving pieces formed a prefix caused this test to fail. The fixture now counts reusable bytes by independent piece comparisons. Three subsequent rarest-first runs each retained 1,048,583 bytes including the seven-byte tail and required 32,505,856 bytes from the second seeder. All 33,554,439 bytes matched. The fixture compared the recovered image byte-for-byte. Restart after that checkpoint took 5 ms from daemon spawn to observed completion in all four trials. Manual recheck took 25–78 ms. A corrupted tag took 25–36 ms to reject and rebuild. A same-size edit with restored modification time took 56–62 ms to reject and rehash. Timings include polling and process startup and reflect local test data with a warm filesystem cache. The focused Blood test exercised a verified piece at offset 4,294,967,296 in a sparse image.

A separate Linux test used a 1 MiB private tmpfs and requested reservation for the fixture's 32 MiB image. The queue reported `storage-full` before writing payload bytes. Fast resume refused the tmpfs queue.

Run `interop queue-storage-rehash BT DAEMON NEW_DIRECTORY` on a tmpfs or another filesystem excluded from fast resume. It requires explicit refusal without a key or pending key. The fixture interrupts a real transfer, compares the recovered bytes, replaces the status with malformed data and checks that recovery rehashes the image without producing a checkpoint. The original Linux `queue-storage` and `queue-storage-reserve` trials still require a supported filesystem and check authenticated restart and rejection of a modified checkpoint.

At `6704f69` the [disposable Linux run](../compatibility/ssh-gift.md) used an ext4 image in a loopback-only User-Mode Linux 6.12.113 guest. With `queue-storage-reserve` the first process stopped at 1,048,583 verified bytes. The fixture compared all 33,554,439 bytes after recovery and passed its fast restart, corrupted tag, full recheck and stale image checks. The guest used two Blood threads and 1,536 MiB of memory. This was a functional check on shared virtual hardware.

### Linux filesystem checks on disposable guests

At `805afdc` on Debian 13 x86-64, `queue-storage-rehash` on tmpfs
recovered all 33,554,439 bytes after interruption at 1,048,583 bytes.
The reserve-mode ext4 recovery run in User-Mode Linux timed out with
the job retrying. A separate `queue-storage-reserve` run on tree
`ba948601b720a8486853d39b542a102da7213408` passed on ext4 under
User-Mode Linux 6.12.113. It recovered the same byte counts and passed
the fast restart, full recheck, modified tag and stale image checks.
These are separate fixture outcomes. The latter batch also contained
the [adaptive upload timeouts](adaptive-choking.md#admission-across-jobs).

### Windows crash recovery

Use `interop queue-storage-reserve BT DAEMON NEW_DIRECTORY` on local NTFS to run the independent-process recovery fixture with reservation enabled. It checks that the interrupted image reaches its full logical length, that the second seed supplies only missing pieces, and that the recovered bytes match. Run `blood test --timeout 30 -k "Windows NTFS reservation"` with a local NTFS temporary directory to check allocation size after close and reopen, preservation of a written prefix and zero reads through the unwritten range.

On Windows 11 x64 build 26300 with Blood 0.0.22, the reserve run killed the daemon after 1,048,583 verified bytes. The replacement Artery seed sent 32,505,856 bytes and the recovered 33,554,439-byte image matched. In a separate admission run with no peer data, `fsutil file queryextents` reported 17 allocated 4,096-byte NTFS clusters after closing a 65,537-byte image. Its eight-byte prefix survived and the unwritten range read as zero. Sparse and compressed fixtures returned `storage-unsupported` while retaining their original contents and lengths. Windows volume exhaustion and power loss were not exercised.

The same `interop queue-storage BT DAEMON NEW_DIRECTORY` fixture on Windows 11 x64 requires the CLI to refuse Linux-only fast resume and leave no key or checkpoint. It kills the daemon during a rate-limited download and checks that the second seed sends only the bytes still missing. With Blood 0.0.22 the Windows run retained 1,310,727 bytes, recovered in 3,383 ms and matched all 33,554,439 bytes. Rebuilding a deliberately malformed status by reading the payload took 61 ms. A same-length edit with the saved modification time restored invalidated exactly one 262,144-byte piece. This covers process termination and ordinary file corruption. Physical power loss remains untested.

### Interrupted NTFS writes

Run `interop queue-storage-interruption BT DAEMON NEW_DIRECTORY` on
Windows x64 with a disposable local NTFS directory. A separate writer
creates the synthetic image and keeps its writable handle while the
fixture moves the image into the queue. After the first successful
check, the writer damages one interior piece without changing file size.
The fixture terminates the writer before it closes the handle, restores
the original modification time on the same file and verifies the damage
before starting a fresh daemon.

At `6ffd6e5` on Windows 11 x64 with Blood 0.0.22, both interruptions
(immediately after the write and after a successful stable flush)
retained 524,295 good bytes and fetched exactly 262,144 bytes. Both
786,439-byte files matched the original. Neither case produced a
fast-resume key or checkpoint. The 33,554,439-byte reserve recovery
also passed on this revision. Process termination leaves the operating
system running. Hardware power loss remains untested.

Windows continues to rehash the image. The current grants provide
neither a stable boot identifier nor the owner and access-control
checks needed for the local checkpoint key. The pinned
[Windows metadata implementation](https://github.com/anomalyco/blood/blob/0d07ddcf89721ce27cff19f8a346029fc0f28937/std/sys/pal/win/fs/meta.blood#L257)
can substitute creation time when change time is unavailable.
[File timestamp visibility](https://learn.microsoft.com/en-us/windows/win32/sysinfo/file-times)
also depends on handle closure. A successful
[flush](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-flushfilebuffers)
on a writable handle alone cannot validate a future checkpoint.
