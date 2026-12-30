# Linux x64 controlled package verification

## Clean builds at different checkout paths

On 27 December 2026 UTC two fresh [ssh.gift guests](ssh-gift.md) built
`671721226b339a872a4e782b36dac235d6b771f7` from the public repository.
One checkout used `/work/src` and the other used `/work/clean-artery-build`.
Each KVM guest reported eight virtual CPUs, AMD EPYC 9254, 11,966 MiB of
RAM and Debian 13 x86-64. The guests may share a physical host.

Both built the distribution tool, CLI, daemon, management server and
migration tool in release mode using `BLOOD_CPU=generic`, six jobs and
five threads. Both used Blood 0.0.22 (`22a8a91f`, standard store
`97d9c993`), Clang 19.1.7, GNU ld 2.44 and glibc 2.41. The builder
identifier was `debian13-clang19-generic-x86_64`.

Each run staged and verified the package, installed it using
`install-archive --controlled-test` with the expected archive digest,
then ran `verify-stage` on the installed directory. All 16 SHA-256
digests matched across the two runs, covering the 14 staged files,
archive and checksum sidecar. The second archive was transferred out
of the guest and its size and digest checked again.

| Output | SHA-256 |
| --- | --- |
| Unsigned tar, 22,288,896 bytes | `808224c5d57409938051bb56b1c1fb59132678cf4a5ada5a3e82e0c15f18a1fd` |
| CycloneDX SBOM | `d6e8b0d91848a5f84f9752ba0daec035e5fa572314027b9b0159aba7aa7268bd` |
| Provenance | `b059cd42dec479f553f4ac16a11f7178b8595b3ff356bbf84c074f2ed048161d` |
| Package lock | `fb8afbd6100399496716f5c0d6d4183a263b685891042fe2004a4d648fa5e3fd` |

The complete sessions took 216 and 504 seconds including provisioning
and, for the latter, retrieval. A separate SSH connection ended during
retrieval and is excluded. These are controlled builds for testing.
Independent physical hosts, different toolchains, signatures and
redistribution review remain open.

## Separate disposable builds on Debian 13

On 26 December 2026 UTC two [disposable guests](ssh-gift.md) built
`95011cbdab40a4c9cb48f2fcca319362be821edd` from separate checkouts with
empty object caches. The guests reported six CPUs with 9,950 MiB RAM
and four CPUs with 7,946 MiB RAM. Both ran Debian 13 x86-64 with
Clang 19.1.7, GNU ld.bfd 2.44, glibc 2.41 and Blood 0.0.22
(`22a8a91f`, store `97d9c993`). Both used generic CPU targeting, four
jobs and three threads. The sessions completed in 182 and 267 seconds
including provisioning and verification.

The unsigned archive was 20,340,224 bytes in both runs. Its SHA-256 was
`084ed2f8b422fe00e23b1c10e701bd60f66ae18445d26150e6afa3a568be439a`.
All 48 corresponding file hashes matched across guests, covering the four
release binaries, 16 package and stage paths, 14 files installed by the
portable installer and 14 independently extracted files. Both guests checked
the sidecar, compared the trees and verified the stage. The installer refused
missing acknowledgement, a corrupted checksum and an occupied destination.

The guests may have shared a physical host. This result covers two fresh
virtual environments using the same distribution and toolchain.

## Earlier Ubuntu run

The source under test was Artery `2931279b3c2942393d55c1bf8eae7038e8d82a31`.
The package is for controlled testing with synthetic data. The test followed
the [release procedure](../release.md) on Ubuntu 26.04.1 LTS under WSL2
(`6.18.58.1-microsoft-standard-WSL2`, x86-64). The host used Ubuntu Clang
21.1.8 (`6ubuntu1`), GNU ld 2.46 (binutils `2.46-3ubuntu2.2`), glibc 2.43
(`libc6-dev 2.43-2ubuntu2.8`) and Linux headers `7.0.0-48.48`.
The packaging builder identifier was `clang-21.1.8-binutils-2.46-glibc-2.43`.

Both independent builds produced identical bytes for all five ELF outputs
and for the complete `artery-linux-x64-unsigned-controlled-test.tar`.
The 20,169,216-byte archive had SHA-256
`2023042556d7b0f4a7144bd8f90796e9166a43134d588c2397911867ca820797`.

## Inputs and checks

- The native Blood archive matched SHA-256
  `f2189452575967f00d754e8a9c67dc6a915f9d8e8110b65514dcf52547e20b7b`.
  The compiler extracted from it reported Blood 0.0.22 `#22a8a91f` with store
  `#97d9c993`, matching the [upstream inventory](../UPSTREAM.md). The compiler,
  standard store and notices came from the same verified extraction.
- Both source trees came from `git archive` of the recorded commit. Each build
  had its own source, HOME, XDG directories, temporary directory and Blood
  workspace store. Each received a copy of the warm dependency source cache.
  In both trees `blood pkg fetch` verified 15 dependencies and `cmp` confirmed
  that `package.lock` matched the committed blob.
- The distribution tool declares Env, Fs and Stdio and depends on `tar`.
  The workspace grants Clock via `http → schedule` and Fs and Net via
  `http → tls.io`. The explicit CLI and daemon grants for HTTP and tracker
  clients cover Clock, Fs, Net, Process, Random and Scheduler. The CLI grants
  the same to its admin client. The daemon grants Fs to TLS. The offline
  importer grants Clock, Fs and Stdio to `bsqlite`. The CLI and daemon allow
  workspace FFI for `artery` and local membership.
- `blood check tools/distribution` passed. `blood lint tools/distribution`
  reported zero findings. `blood test tools/distribution --engine native
  --timeout 30` passed 11 tests with zero skips and zero refusals.
- The native `quality.main` scanner passed for all 467 tracked files.
  The scan used a temporary Git index populated from the tested commit and
  checked the source export against the [reviewed input inventory](quality-gates.md).

## Build and package procedure

The native invocations ran in sequence with `BLOOD_JOBS=1`, `THREADS=1`,
`BLOOD_CPU=generic` and `BLOOD_TOOLCHAIN_AUTO=0`. `BLOOD_CC` pointed to the
cached Ubuntu Clang and `BLOOD_STD_STORE` to the verified standard store.
The system supplied the GNU linker and glibc development files.
In each tree the default release `blood build ENTRY -o PATH` used these
entry points and output names.

| Entry point | Output |
| --- | --- |
| `distribution.main` | `distribution` |
| `bt.main` | `bt` |
| `daemon.main` | `arteryd` |
| `management.main` | `management` |
| `migrate.main` | `artery-migrate` |

The distribution tool ran `stage --controlled-test`, then `verify`, with the
same Linux target, source revision and builder identifier. GNU tar extracted
each verified archive with `tar -xpf` into an empty directory. The native
tool checked that directory with `verify-stage`, and GNU `sha256sum -c`
independently checked the archive sidecars and member digests.

The run began at 05:00:48 UTC on 2026-12-25. Archive listing completed at
05:15:26 UTC for the first run and 05:33:30 UTC for the second. The largest
`/usr/bin/time -v` maximum resident set was 1,491,052 KiB for
`migrate.main` in the first run.

`cmp` confirmed each ELF and both archives byte for byte. The unpackaged
`distribution` executable had SHA-256
`dd5c32b19c8fb887ba7c2de9b9a8ce2fac851589bfd6d4f464f0bd08ecffe792`.
`readelf` found no GNU build IDs, debug sections or dynamic search paths.
`strings -a` found no references to the private scratch root. The ELF notes
declare the x86-64 baseline ISA. All five link libc, and `artery-migrate`
also links libm. The highest numbered glibc symbol versions were
`GLIBC_2.38` for the importer and `GLIBC_2.34` for the other outputs.
Blood's build help lists explicit `--release` and opt-in `--symbols`.
The documented default release invocation reproduced without post-processing
or a toolchain change.

## Archive inventory

The archive has 14 regular-file members in the order shown. Each member has
uid and gid 0 and mtime `1970-01-01 00:00:00 UTC`. The executable modes are
`0755` and the data modes are `0644`.

| Member | Bytes | SHA-256 |
| --- | ---: | --- |
| `artery-migrate` | 6,380,936 | `2ba052f722014c021d927935dd05aa851dc17ec73c75bb42214c230ce4557e69` |
| `arteryd` | 5,320,072 | `967c05807f6ea84ef83cad8684cd0d0abbc8b475bd2914aaf8cd425a1286dfa6` |
| `bt` | 5,729,672 | `54c64fe96a65b2fbb0bca1a17c0974fd902f474701bcdb327ed286c850e42901` |
| `management` | 2,686,344 | `5360f3d7b4b60b8faa6fffd3f29b584d1086376e129bcd887be905571638503b` |
| `Blood-LICENSE` | 1,064 | `b1fe69afe2f6fe0884efc8936dab69bbdf3a319b3828a965ee1304fbd6a60021` |
| `Blood-THIRD-PARTY-NOTICES.md` | 24,586 | `c1034ffac4c6c1a9bc11f2fa3f1dde89cc6ab7ffb516014e1257919e4c916266` |
| `Blood-UNICODE-LICENSE.txt` | 1,995 | `e7a93b009565cfce55919a381437ac4db883e9da2126fa28b91d12732bc53d96` |
| `package.lock` | 4,960 | `fb8afbd6100399496716f5c0d6d4183a263b685891042fe2004a4d648fa5e3fd` |
| `LICENSE` | 1,076 | `981a379f5eea61811a2850436094078596c473a4ac47b1599fbf5f64da67c5a4` |
| `CONTROLLED-TEST.txt` | 442 | `54484c685b5f62f7d50705a7d10d6b99f82f2d56448c4037faf850dfdf346414` |
| `provenance.json` | 1,116 | `30edd943a17d81f12e23759b26b94e06787591a416ca59ef3ed36a7db66b7a3e` |
| `sbom.cdx.json` | 2,087 | `bec170a4c87f344ce2eaa7d413e1f1acf4c0022e82cfa56b834ab9f912ec1f00` |
| `manifest.json` | 1,709 | `794166fb3015f7bd492da1e4caaeec6092634269999515675f7892fa475004da` |
| `SHA256SUMS.txt` | 1,049 | `1eb8c344266ba6dd85cd5471ba0f12f9637bd883b486fc22b33efd1ec2f15b0e` |

## Transfer smoke test

In each extraction, `bt` created a two-piece torrent from 524,288 synthetic
bytes and seeded it on IPv4 loopback. The extracted `arteryd` ran as a separate
process and downloaded it into a new queue. The namespace had only an active
loopback interface and empty IPv4 and IPv6 main routing tables. The smoke
test used a fresh HOME and XDG directories and a 90-second outer timeout.
The job reached `complete`. Both `cmp` and `bt recheck` passed. The seed
exited successfully and `bt queue jobs stop` shut down the daemon cleanly.
The input and queue payload shared SHA-256
`28929bcb072f0b3b9f10e46011dc94fe31ccbf446243c33539ac0f001f2edc61`.

## Limits

This evidence covers one native Linux x64 host and the pinned build inputs
above. It leaves cross-host and cross-toolchain reproducibility open, including
the Ubuntu 24.04 CI baseline. The release tool caps ELF inputs at 16 MiB each
and metadata files at 128 KiB each. The transfer exercised a local v1 TCP
seed and a queued download between Artery processes built from the same
commit. Use the unsigned package under the controlled-testing restrictions
in [SECURITY.md](../../SECURITY.md).
