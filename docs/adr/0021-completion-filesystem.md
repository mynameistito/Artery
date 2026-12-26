# 0021 Publish verified downloads without replacing existing entries

A completion export needs a directory rename that fails if the target already exists. Checking a name and then calling a replacing rename would leave a race. Blood 0.0.22 uses a private no-replace helper in `std/os/unix.blood` when creating files. Its public directory API cannot publish an already populated tree this way. Operators also need the free space available to the writing account.

## Decision

Use a typed Blood service with two Linux libc symbols. Keep all filesystem policy and path validation in Blood. The daemon and the CLI provide the service to the queue runner. Callers use the directory capability from `std.os.DirFd`.

- [renameat2](https://man7.org/linux/man-pages/man2/rename.2.html) accepts two relative names inside the same open directory with `RENAME_NOREPLACE`. Refuse publication on unsupported filesystems. Preserve any existing entry, including an empty directory or symlink.
- [fstatvfs](https://man7.org/linux/man-pages/man3/statvfs.3.html) supplies the fragment size and the number of blocks available to an unprivileged user. The binding uses a bounded Linux LP64 result buffer. Saturate the product on overflow. Space can change between observation and a write. Keep the normal write and sync error paths.

Limit the ABI to Linux x86-64 and ARM64 with a libc that exports both functions. ARM64 still requires execution evidence. Other platforms report unavailability. The typed service permits deterministic tests without host access. No generic syscall number, executable helper or new library is required.

## Risks and retirement

The operator owns the private destination, queue, and ancestor directories. Directory handles and no-follow opens protect against torrent-controlled paths. An attacker with the same account or control over mounts is outside this boundary. Keep verified queue images for restart and seeding. Verify the export again while reading it, stage in a fresh directory and publish only after syncing. A receipt identifies the staged directory across process restarts. Recovery after power loss needs separate testing.

Replace both bindings with first-party descriptor-relative APIs when Blood exposes them. Remove the FFI grants and keep the hostile-name, collision, capacity and interrupted-publication tests.
