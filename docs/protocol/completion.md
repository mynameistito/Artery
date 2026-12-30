# Queue completion exports

Completion exports copy fully verified public queue payloads to a separate private directory. The queue keeps its original packed image for seeding, recheck and resume. Private jobs stay in the queue and report exports disabled. A selected subset of files does not trigger export. There is no automatic move or delete operation.

Configure exports while the queue is stopped. Create the output directory before configuring it. Give the queue account exclusive write access to the queue, output and their ancestors. The output path must be absolute, at most 512 UTF-8 bytes, and outside the queue. The queue and output paths must be free of symlinks and `..` components.

- On Linux, give the output directory mode `0700` and make the queue account its owner. Use a local filesystem that supports atomic `RENAME_NOREPLACE`.
- On Windows 11 x86-64, use account-private ACLs and a local fixed NTFS drive. For example, an operator can configure `bt queue ROOT completion 'C:\Private\ArteryExports'` in PowerShell. Windows rejects mapped network drives, UNC and device paths, drive-relative paths, junctions, and other name-surrogate reparse points.

```text
bt queue ROOT completion /absolute/private/output
bt queue ROOT completion
bt queue ROOT completion-status ID
bt queue ROOT completion-verify ID
bt queue ROOT completion off
```

The daemon exports eligible jobs on completion and finds previously completed jobs on startup. A single-file torrent exports its logical filename. A multi-file torrent exports the relative tree, including empty files and excluding torrent padding. Both use `OUTPUT/ID/files/`. The sibling `OUTPUT/ID/receipt` identifies that publication for restart recovery. Consumers can watch for the final job directory. Hidden `.artery-ID-N` directories are staging data.

The exporter opens paths component by component without following links and checks the output directory's saved filesystem identity. It copies from the torrent's packed image using the same bytes it just verified against the metainfo. It saves the stage receipt in the queue, flushes the output files, and atomically installs the job directory. Linux also syncs the directories. Any other existing destination entry is a collision, including an empty directory or a dangling symlink. Windows filesystem aliases cannot merge distinct logical paths. On restart the exporter can recognize its own publication or recover an abandoned stage by matching the directory's identity and receipt. A forced exit before recording the stage can leave a hidden directory. While the queue is stopped, the operator can remove such abandoned stages. The exporter tries up to 32 distinct staging names per job and never opens an existing stage for writes.

The queue's `complete` phase and completion export status are independent. Export status reports `disabled`, `pending`, `staging`, `publishing`, `exported`, `collision`, `invalid`, `storage-full`, `interrupted`, `unsupported` or `io-error`. `exported` records a successful publication. Use a new `recheck ID` command after correcting a failure. A collision needs a vacant destination or a different configured output directory. Disabling exports leaves past copies in place. If the queue volume cannot save the export status, the activity journal attempts to record `export-status-error`. The privacy guarantee assumes trusted processes under the queue account and stable mounts, drive mappings and ancestors. macOS refuses export configuration with this toolchain. Power-loss behavior remains unverified.

With Blood 0.0.22 and Artery peers built from the same source on WSL2 Linux 6.18.58.1 and ext4, independent loopback transfers produced a byte-identical 2,097,159-byte v1 file and a 1,572,864-byte hybrid packed image. The unpacked hybrid tree matched all 1,048,588 bytes, including its empty file. After restart the daemon served the original hybrid image again, and both export directories were retained.

Run `interop queue-completion BT DAEMON NEW_DIRECTORY` with absolute paths to repeat the independent-process fixture. On Windows 11 x64 and Ubuntu x86-64 under WSL2 with Blood 0.0.22 the daemon published a 530,009-byte v1 file and a hybrid tree with 530,012 content bytes, a Unicode filename and an empty leaf. The fixture rewrites the journal to the pre-publication state after stopping the daemon. After restart it checks the unchanged receipt, compares each file with the original and confirms that the packed image remains intact.

The extended Windows 11 x64 run with Blood 0.0.22 also launched `bt queue ROOT completion-verify ID` in a separate process. For both the v1 and hybrid cases it refused a running queue, returned the saved revision after shutdown and journal recovery, and detected a same-length change in the exported file. With the original export restored, it still passed while the packed image held incorrect bytes. Neither rejection repaired the fixture. The receipt retained its identity and contents throughout.

The filesystem layer uses [explicit target guards](../compatibility/target-guards.md) to keep Windows-only calls out of Linux binaries.

## Offline verification

With the daemon stopped, run `bt queue ROOT completion-verify ID` for a currently
exported public job. Keep the queue and export tree stable throughout the check.
The command checks the current queue revision, configured output directory,
publication identity and receipt. It checks the exact length of every logical
file, including empty files, and checks each torrent piece using the exported
bytes and implicit zero padding. The packed queue image is unnecessary for this
check. Success prints JSON with `verified: true` and the checked revision. A
refusal exits nonzero. Queue records and exported bytes are only read. The result
describes this invocation, and a later filesystem change can invalidate it.
Queue preflight reads the marker, daemon lock and restore state relative to the
queue handle after opening every root component without following links.
Verification caches literal directory entry names from one scan per directory.
The final publication check uses a fresh cache. Each cache is limited to
320,032 directories, 350,000 entries and 16 MiB of name bytes, plus bounded
index overhead and a 16 KiB scan buffer. Entries outside the metainfo can
consume this budget. Verification fails closed if it exceeds a limit or safe
traversal is unavailable. The check covers the metainfo's logical paths.

On Windows x64 build 26300 with Blood 0.0.22, a separate queue process published
a 524,544-byte synthetic v1 file. The CLI refused while the queue was running,
verified the stopped queue's export after the packed image was overwritten,
and refused a same-length change to the export. The successful check preserved
the hashes of the export, receipt, packed image and job records.

## Queue payload budget

```text
bt queue ROOT storage-budget 10737418240
bt queue ROOT storage-budget
```

Set the optional total logical payload limit in bytes while the queue is stopped. `0` disables it. The queue counts observed payload and interrupted adoption file lengths, including retained files from removed jobs. Active downloads reserve their full logical image extent against the limit until they stop. Before a new download or adoption can grow the queue, the projected total must fit. A blocked download reports `storage-budget`. After increasing the limit or making space, issue `resume ID`. Existing images remain available to recheck.

The budget measures logical bytes. It excludes export copies, filesystem metadata and other files on the volume. `available_volume_bytes` is a separate observation of the space available to the queue account on the queue volume, or `null` when unavailable. Linux uses `fstatvfs`. Windows uses `GetDiskFreeSpaceExW` on the local NTFS volume identified by the open queue directory. Exports check the output volume before copying and still handle write-time exhaustion because free space can change.
