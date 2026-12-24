# Queue completion exports

Completion exports copy fully verified public queue payloads to a separate private directory. The queue keeps its original packed image for seeding, recheck and resume. Private jobs stay in the queue and report exports disabled. A selected subset of files does not trigger export. There is no automatic move or delete operation.

On Linux, create an output directory with mode `0700`, owned by the account that runs the queue. Configure it while the queue is stopped. Keep the directory and its ancestors under trusted control on a local filesystem that supports atomic `RENAME_NOREPLACE`. Use a symlink-free queue path with no `..` components. The output path has the same restrictions and must be absolute, at most 512 bytes, and outside the queue.

```text
bt queue ROOT completion /absolute/private/output
bt queue ROOT completion
bt queue ROOT completion-status ID
bt queue ROOT completion off
```

The daemon exports eligible jobs on completion and finds previously completed jobs on startup. A single-file torrent exports its logical filename. A multi-file torrent exports the relative tree, including empty files and excluding torrent padding. Both use `OUTPUT/ID/files/`. The sibling `OUTPUT/ID/receipt` identifies that publication for restart recovery. Consumers can watch for the final job directory. Hidden `.artery-ID-N` directories are staging data.

The exporter opens paths component by component without following symlinks and checks the output directory's saved device and inode. It copies from the torrent's packed image using the same bytes it just verified against the metainfo. It saves the stage receipt in the queue, flushes the output files and directories, and atomically installs the job directory. Any other existing destination entry is a collision, including an empty directory or a dangling symlink. On restart the exporter can recognize its own publication or recover an abandoned stage by matching the directory's identity and receipt. A forced exit before recording the stage can leave a hidden directory. While the queue is stopped, the operator can remove such abandoned stages. The exporter tries up to 32 distinct staging names per job and never opens an existing stage for writes.

The queue's `complete` phase and completion export status are independent. Export status reports `disabled`, `pending`, `staging`, `publishing`, `exported`, `collision`, `invalid`, `storage-full`, `interrupted`, `unsupported` or `io-error`. `exported` records a successful publication. Use a new `recheck ID` command after correcting a failure. A collision needs a vacant destination or a different configured output directory. Disabling exports leaves past copies in place. If the queue volume cannot save the export status, the activity journal attempts to record `export-status-error`. The privacy guarantee assumes no hostile processes under the queue account and no changes to mount topology or ancestors while running. Windows and macOS refuse export configuration with this toolchain. Process restart is covered. Power-loss behavior remains unverified.

With Blood 0.0.22 and Artery peers built from the same source on WSL2 Linux 6.18.58.1 and ext4, independent loopback transfers produced a byte-identical 2,097,159-byte v1 file and a 1,572,864-byte hybrid packed image. The unpacked hybrid tree matched all 1,048,588 bytes, including its empty file. After restart the daemon served the original hybrid image again, and both export directories were retained.

## Queue payload budget

```text
bt queue ROOT storage-budget 10737418240
bt queue ROOT storage-budget
```

Set the optional total logical payload limit in bytes while the queue is stopped. `0` disables it. The queue counts observed payload and interrupted adoption file lengths, including retained files from removed jobs. Active downloads reserve their full logical image extent against the limit until they stop. Before a new download or adoption can grow the queue, the projected total must fit. A blocked download reports `storage-budget`. After increasing the limit or making space, issue `resume ID`. Existing images remain available to recheck.

The budget measures logical bytes. It excludes export copies, filesystem metadata and other files on the volume. `available_volume_bytes` is a separate Linux `fstatvfs` observation of the queue volume, or `null` when unavailable. Exports check the output volume before copying and still handle write-time exhaustion because free space can change.
