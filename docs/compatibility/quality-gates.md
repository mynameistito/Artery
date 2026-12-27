# Security and performance checks

The Linux verification job uses the SHA-256-verified Blood 0.0.22 release and its matching standard store. It runs on pushes and pull requests with read-only contents access and checkout credential persistence disabled. The checks use the repository checkout, the Blood release and first-party package verification. The benchmark stage runs offline. The [isolated HTTPS step](../protocol/private-queue.md#isolated-https) uses temporary OpenSSL test certificates in a private mount and network namespace. The interoperability executable uses the same pinned Blood HTTP and TLS dependencies and capability lists as the daemon. It adds no FFI, callbacks or external package sources.

Both x64 verification jobs run the five-job tracker saturation fixture after the tracked queue fixture. Each uses fresh synthetic files, one loopback tracker and independent CLI and daemon processes. The fixture checks that the waiting fifth job acquires a registration after a pause and that all five uploads match their sources.

The reviewed [verification workflow](../../.github/workflows/verify.yml) also runs authenticated management, tracker shutdown, adaptive metadata, uTP reconnection, TCP and uTP upload caching, public share limits, public tracker withdrawal and recovery, schedule repair, tracked cancellation, metadata remapping and proof recovery on both x64 platforms. The `share-limit` trial checks live upload withdrawal. The `share-tracker` trial checks acknowledged tracker withdrawal, a quiet restart with an exhausted share limit, and recovery without a wake hint. On Linux these twelve trials share a fresh loopback-only network and private profile. Both this setup and the isolated HTTPS tracker trial require one link and check all IPv4 and IPv6 routing tables before dropping privileges. A failed query or any route outside the local table on `lo` stops the trial. Each trial has its own output directory. On Linux, management has a 75-second timeout and the remaining trials have 120 seconds each within a 660-second aggregate timeout.

Both x64 jobs also exercise reserve-mode recovery, adaptive TCP upload permits, DHT publication and partial-peer layer resolution. Linux creates isolated networks for the multicast and private HTTPS fixtures. The hosted runner refused the user namespace UID map on its first run. The workflow now uses the [runner's passwordless sudo](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#administrative-privileges) for namespace setup, then runs the Blood programs as the invoking account with no supplementary groups, an empty capability bounding set and `no_new_privs`.

## Security scan

Before `blood pkg fetch`, the job builds `tools/distribution/quality.blood` in an isolated directory with a minimal manifest and no dependencies. It reads the Git index inventory and scans the tracked UTF-8 files in the clean checkout. Findings identify the file and rule with matching contents redacted.

- Detects PEM and PGP private-key headers, GitHub token shapes, AWS access-key ID shapes and tracked `.artery-key` files. It refuses unreadable, non-text or oversized files, symlinks and Git submodules. The limit is 4 MiB per file and for the index inventory.
- Requires a reviewed SHA-256 for every `package.blood`, `workspace.blood`, `package.lock` and YAML workflow. Additions, edits and deletions require approval updates. The review covers dependency URLs, revisions and tree hashes, capability grants, FFI and callbacks, and workflow permissions and downloads.
- Checks ordinary `uses:` lines against the approved full checkout commits. The exact workflow digests cover YAML outside that limited line check. Review the workflow diff when authorizing a digest change.
- Runs `blood pkg fetch`, checks that it preserved the lockfile, and keeps the full workspace checks, lint, tests and parser fuzzing.

When approving a change, review the diff first. Confirm that package sources, commit and content hashes, capabilities and FFI match the intended boundary. Confirm full commit pins and least-privilege permissions for workflow changes. Stage the reviewed text, compute its digest from the staged blob and update the corresponding `Approval` entry in `tools/distribution/quality.blood`. Add or remove an entry when adding or removing a guarded file. The scanner normalizes CRLF to LF, so give Git blobs LF line endings when refreshing a pin.

The desktop manifest at `c85aa66a048421693c8a451b9134f3dc5d68acc3f0d9f8131861aa8024f0a842` adds only `GetDriveTypeW` to the existing Kernel32 bindings so saved search can reject mapped drives before opening a file. Dependencies, callbacks and the lockfile are unchanged.

The approved workflow digest for the public sharing gates is `1ee1a26f869a5889a15a316e89ccc600ccf4bd3151d6802271c4402c3f22eb0a`.

The Artery manifest permits `SetFileInformationByHandle` for the [Windows queue reservation boundary](../adr/0056-windows-queue-reservation.md). It uses allocation and EOF information classes on an existing writable payload handle.

For [Windows interface address ownership](../adr/0077-interface-address-ownership.md), the Artery manifest permits `ConvertInterfaceIndexToLuid` and `GetUnicastIpAddressEntry` from the system IP Helper library. Both queries use fixed-size caller-owned records.

The [package matrix](../../.github/workflows/package.yml) pins the full Blood version line on each platform. Keep each banner quoted. YAML treats a space followed by `#` as a comment and would drop the standard store revision from an unquoted line. The package job checks the archive checksum, `sysroot.k2` and the exact compiler and store banner before building.

The package job builds the same revision twice in separate source, workspace store, native object cache, output and temporary directories. It disables the compiler daemon and reuses the verified toolchain and the job-local locked package cache, with an offline fetch in the second checkout. Distribution checks and packaging-tool compilation run once per platform. Both archives, extractions and portable installs are verified. The first build also runs the [Blood installer process fixture](../release.md#exercise-installer-refusals) against a separate package to check acknowledgement, sidecar and overwrite refusals. Logs and job summaries report full SHA-256 digests for the matching binaries and archive. Package files stay on the runner.

```sh
git show :packages/artery/package.blood | sha256sum
```

To reproduce the scan and its tests from the repository root on Linux with Blood 0.0.22 installed:

```sh
set -euo pipefail
export BLOOD_JOBS=2 BLOOD_TOOLCHAIN_AUTO=0
gate=$(mktemp -d)
cp tools/distribution/{quality,benchmark_check}.blood "$gate/"
printf '%s\n' 'Package { name: "quality" }' > "$gate/package.blood"
(cd "$gate" && blood build quality.main -o "$gate/artery-quality")
git ls-files --stage -z > "$gate/tracked"
"$gate/artery-quality" "$PWD" "$gate/tracked"
blood test tools/distribution/quality_tests.blood --timeout 30
blood test tools/distribution/benchmark_check_tests.blood --timeout 30
```

Treat the scan as evidence for merge review. Its coverage is limited to the current tracked checkout, the listed credential shapes and the listed configuration inputs. Review changes to the workflow and scanner themselves as well as application-level authority and dynamic behavior.

## Native benchmark comparison

The job extracts reference commit `8df1be71cb247b7c049c421377d39f956dc2c7dc` from the checkout's history. It uses the same `benchmarks/quality_fixture.blood` on both revisions. The fixture parses and hashes the same one-piece v1 metainfo dictionary documented in `BENCHMARKS.md`. Its checksum stays fixed across different calibration counts. This workload covers in-memory parsing and SHA-1 hashing. Disk, network, daemon and desktop performance are outside its scope.

Both revisions use the same release compiler and system Clang on the same runner. The job runs them serially on the first CPU allowed by the runner, sets `BLOOD_CPU=generic` and `BLOOD_THREADS=1`, and requests 15 samples, a 300 ms warmup and a 100 ms calibration target. It saves the reference with `blood bench --save` and applies Blood's `--compare` verdict directly. Blood checks the checksum, heap bytes and buffer copies, and uses instruction counts when hardware counters are available.

The Blood helper also checks the expected report schema, workload checksum and sample count, then calculates a 95% confidence interval for the wall-time ratio using `std.perf.ratio_ci_95`. This uses per-iteration times and works without hardware counters. A lower bound above 1.20 triggers a fresh comparison in reverse order, measuring the candidate before the reference. The wall-time gate fails if both comparisons exceed that bound. Invalid reports fail immediately.

The workflow logs both native benchmark results, the commits, the CPU and Clang version. Use the same workflow commands and an idle machine for local reproduction. The Blood package cache must contain the pinned reference dependencies for the offline fetch. Shared runner load can still cause variance. Use repeated local runs when investigating a reported regression. Update the reference with a reviewed commit and new same-machine measurements when intentionally changing the fixture or accepting a measured regression.
