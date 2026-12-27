# Build unsigned Artery test packages

Use these packages with synthetic data on trusted machines. The Windows x64
package contains `Artery.exe`, `bt.exe`, `arteryd.exe`, `management.exe`, `artery-migrate.exe` and
the app-local Visual C++ runtime.
The Linux x64 headless package contains `bt`, `arteryd`, `management` and `artery-migrate`.
The [offline importer](../tools/migrate/README.md) is the only binary that uses Blood’s SQLite reader.
Use the portable install command below or extract the verified archive in a
private directory. Run the executables directly. Windows desktop rendering
uses the system Direct3D 12 and DirectWrite stack. Linux uses the build host's
glibc ABI. The CI baseline is Ubuntu 24.04.

Blood 0.0.22 cryptography and TLS remain unaudited. Keep public networking
disabled and follow [SECURITY.md](../SECURITY.md). Production distribution
requires independent security, platform and redistribution review, and separate authorization.

## Build on the target operating system

Two clean Windows x64 builds at `b3cda95` produced the same five executables and the same 22,953,984-byte unsigned archive. The extracted CLI completed a byte-verified loopback transfer. [Inputs, file hashes and reproduction steps](compatibility/windows-package.md).

1. Use a clean, committed checkout and a new private output directory outside
   the source tree. Fetch the Blood 0.0.22 native archive and verify its SHA-256
   from [the upstream inventory](UPSTREAM.md) before extracting it. Keep the
   compiler, matching store and notice files together. Check the compiler's
   full version banner against that inventory.
2. On Windows, use an x64 MSVC developer shell with Clang, `lld-link` and the
   Windows SDK. On Linux, use native x64 Clang, a compatible linker and the
   target sysroot. The [CI workflow](../.github/workflows/package.yml) specifies
   its compiler, linker and SDK version checks. Record the versions and sysroot
   or SDK actually used for the package.
3. From the checkout root, run the following in PowerShell 7. Set
   `$toolchain` to the verified Blood archive's extraction root (the directory
   containing `LICENSE`). Set `$builder` to a short, printable identifier for
   the native Clang, linker and SDK or sysroot versions. Reuse it for verification.
   On Windows, set `$runtime` to the pinned x64 `vcruntime140.dll` in
   `VC/Redist/MSVC/<version>/x64/Microsoft.VC143.CRT` in your Visual Studio
   installation. The required file version is 14.44.35211.0 and its SHA-256 is
   `d5e4d9a3e835fa679450145d6a7d94e36573a509317111904d9b3712c30d9066`.

   ```powershell
   $ErrorActionPreference = 'Stop'
   $PSNativeCommandUseErrorActionPreference = $true
   if (git status --porcelain) { throw 'Use a clean, committed checkout' }
   $revision = git rev-parse HEAD
   $env:BLOOD_JOBS = '2'
   $env:BLOOD_CPU = 'generic'
   $env:BLOOD_TOOLCHAIN_AUTO = '0'
   if ($IsWindows) {
       $target = 'windows-x64'
       $suffix = '.exe'
       $blood = Join-Path $toolchain 'bin/blood.exe'
       $env:BLOOD_STD_STORE = Join-Path $toolchain 'share/blood/std-store'
   } else {
       $target = 'linux-x64'
       $suffix = ''
       $blood = Join-Path $toolchain 'blood'
       $env:BLOOD_STD_STORE = Join-Path $toolchain 'std-store'
   }
   $root = New-Item -ItemType Directory (Join-Path ([IO.Path]::GetTempPath()) "artery-$([guid]::NewGuid())")
   $bins = New-Item -ItemType Directory (Join-Path $root binaries)
   $pack = Join-Path $root "distribution$suffix"
   $out = Join-Path $root package
   & $blood --version
   & $blood pkg fetch
   git diff --exit-code HEAD -- package.lock
   & $blood check tools/distribution
   & $blood lint tools/distribution
   & $blood test tools/distribution --engine native --timeout 30
   & $blood build distribution.main -o $pack
   & $blood build bt.main -o (Join-Path $bins "bt$suffix")
   & $blood build daemon.main -o (Join-Path $bins "arteryd$suffix")
   & $blood build management.main -o (Join-Path $bins "management$suffix")
   & $blood build migrate.main -o (Join-Path $bins "artery-migrate$suffix")
   if ($IsWindows) {
       if ((Get-AuthenticodeSignature -LiteralPath $runtime).Status -ne 'Valid') {
           throw 'Visual C++ runtime vendor signature is invalid'
       }
       Copy-Item -LiteralPath $runtime -Destination (Join-Path $bins 'vcruntime140.dll')
       & $blood build desktop.main -o (Join-Path $bins 'Artery.exe')
   }
   & $pack stage --controlled-test $target $revision $builder $bins.FullName $toolchain package.lock $out
   & $pack verify $target $revision $builder $out
   ```

## Verify the package

The output contains a flat `stage` directory, a USTAR archive named
`artery-TARGET-unsigned-controlled-test.tar` and its `.sha256` sidecar.
`manifest.json` lists the packaged files, their SHA-256 hashes, lengths and
modes. `SHA256SUMS.txt` covers those files and the manifest. The sidecar covers
the archive. If staging fails after creating the output directory, use a new
directory on retry.

Use the expected source revision, target and builder identifier from your build
record. Run the verifier before opening the archive. To check extraction, use
`tar -xpf ARCHIVE -C EMPTY_DIRECTORY` and run `distribution verify-stage TARGET
REVISION BUILDER EXTRACTED_DIR`. Use `distribution.exe` on Windows. Linux
verification checks the staged file modes. The README's transfer examples use a
separate private working directory for data, so the extracted package can keep
its verified inventory.

Archive bytes and metadata reproduce from identical executable bytes, a verified
Blood notice set, the locked inputs, and the same source and builder labels.
The archive uses fixed member order, zero timestamps, uid and gid zero, fixed
modes and LF line endings for the lockfile. The workflow compiles the deliverables
serially in two clean checkouts of the same revision with separate workspace
stores, native object caches, output directories and temporary directories.
It disables the compiler daemon and reuses the verified
toolchain and package downloads, fetches offline for the second build, and
checks the lockfile before and after compiling in each checkout. One packager
stages and verifies both binary sets and checks both extractions and portable
installs. The first pass also runs the portable installation fixture below.
CI compares
the full SHA-256 digests of every packaged binary and the archive. Machine
paths, clock time and run IDs are
excluded from generated metadata. Linker, SDK, sysroot or compiler changes can
change executable bytes. A match establishes byte integrity against the inputs.
An unsigned package has no authenticated publisher.

## Install a portable test package

Run this on the package's target operating system. Use the same expected target,
revision and builder from your independent build record. Pass absolute paths
to the complete package output and a fresh directory with an existing parent.
Use a local filesystem and an existing account-private destination parent.
Keep the package and destination paths stable so other users and processes
cannot replace their path components during installation. On Windows, use
drive-letter paths and an account-private ACL for the new files to inherit.

```powershell
# Set $privateParent to the absolute path of your existing account-private directory.
$install = Join-Path $privateParent portable
& $pack install --controlled-test $target $revision $builder $out $install
```

The command verifies the archive, sidecar and stage together, then copies the
verified stage files, notices, checksums and inventory. It checks the installed
bytes and Linux file modes before returning success. Existing destinations,
linked inputs, overlapping paths and unexpected files are refused. Installation
creates the destination exclusively and publishes files into it one at a time.
If it fails after creation, treat the directory as incomplete and use a fresh
destination on retry. Keep concurrent writers away from the package and
destination. Run the executables directly when needed. The command makes no
PATH, profile or service changes.

### Install from a standalone archive

If you have just the USTAR file, obtain the target, source revision,
builder and **lowercase SHA-256 from a trusted, independent build record**.
A hash next to an unsigned archive cannot identify its publisher. Use
the matching host and the same private, stable local directories as above.
Keep Windows paths free of reparse points, including cloud placeholders.

```powershell
$archive = Join-Path $privateParent "artery-$target-unsigned-controlled-test.tar"
$install = Join-Path $privateParent standalone
& $pack install-archive --controlled-test $target $revision $builder $expectedSha256 $archive $install
if ($LASTEXITCODE -ne 0) { throw 'Archive installation failed' }
& $pack verify-stage $target $revision $builder $install
```

The installer reads one bounded, singly linked regular file. It verifies
the digest, canonical member names, modes, padding, executable headers,
pinned inputs, regenerated metadata and exact end blocks before it creates
the destination. It copies the verified bytes from memory, then checks
the installed files. The same incomplete-directory precautions apply.
[ADR 0147](adr/0147-standalone-archive-installation.md) records the size
limits and path assumptions. The archive remains unsigned and restricted
to controlled tests.

### Exercise installer refusals

Run the Blood process fixture on the target OS with the same inputs as the
build above. Give it a new directory under the private parent. It stages its
own copy, leaving the original package alone.

```powershell
$trial = Join-Path $root "portable-trial$suffix"
& $blood build interop.portable.main --dev -o $trial
& $trial $pack --controlled-test $target $revision $builder $bins.FullName $toolchain package.lock (Join-Path $privateParent install-trial)
```

Omitting the acknowledgement and changing one checksum digit must each
leave the destination absent. After restoring the checksum the same install
must succeed. A second install must fail and the installed stage must still
pass verification. The standalone trial also checks a wrong digest, target
and revision, modified notices and provenance, truncation, an extra byte
and an occupied directory. It verifies a clean standalone installation.
The altered-content cases use new matching digests to exercise the
archive checks after the initial SHA-256 check.

## Software inventory

- `sbom.cdx.json` is a CycloneDX 1.6 source component inventory for the
  packaged application. It identifies the Blood standard library and runtime
  plus the target's pinned runtime library closure. Windows also includes the
  Blood UI libraries and native Win32 host, and the Visual C++ runtime DLL.
  The Blood compiler and `tar`
  library build the package. The `verify` library is used in workspace tests.
- `provenance.json` records the source commit, target, build settings,
  supplied builder identifier, published Blood archive digest, pinned lockfile
  digest and the exact executable subjects. It is an unsigned build record.
  Build mode and CPU describe the prescribed build commands.
  The checked-in lockfile is also included for per-package revisions and
  content hashes. A lockfile change requires rechecking the component inventory
  and updating its expected digest in the packager.
- The archive includes the [Artery MIT license](../LICENSE) from beside the lockfile, the verified Blood MIT license, third-party notices and
  Unicode license. The Blood notices describe the applicable terms for embedded
  or derived upstream material. OS-provided libraries are prerequisites.
  The Windows DLL comes unmodified from Visual Studio 2022 Redist. The package
  records its license reference. Distribution of the DLL is subject to the
  applicable Microsoft Software License Terms. [Visual Studio 2022 REDIST list](https://learn.microsoft.com/visualstudio/releases/2022/redistribution).
  qBittorrent, libtorrent, Transmission, wgpu-native and the test tools are
  outside the payload. See [the upstream inventory](UPSTREAM.md) for their
  provenance and use.

The dedicated CI workflow runs on relevant pull requests and on explicitly
acknowledged manual requests. It uses read-only repository access and ephemeral
runner outputs. Each platform's log and job summary record the full matching
SHA-256 digests.
