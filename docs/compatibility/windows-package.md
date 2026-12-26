# Windows x64 package verification

## Windows 11 repeat builds on 26 December 2026 UTC

Two fresh build directories at `95011cbdab40a4c9cb48f2fcca319362be821edd`
produced identical unsigned archives. Each was 24,317,952 bytes with SHA-256
`c102d9b8f9451f0df2b590c931b87ac91ecfe5695699449851b525e655a4e793`.
SHA-256 and binary comparisons agreed on all 42 paths, covering six
executable and runtime files, 19 package paths and 17 installed files.

Both runs used the same Windows host, Blood 0.0.22 (`bf91a928`, store
`97d9c993`), generic CPU targeting, one job and one thread, MSVC
14.44.35207 and SDK 10.0.26100.0. Local Clang and LLD were 23.1.7.
The pinned CI configuration below uses 20.1.8. The runtime DLL passed
the digest and Authenticode checks. Both portable installer trials verified
the stage and refused a missing acknowledgement, bad checksum and occupied
destination.

With the search path limited to the Windows system directories, the first
installation's CLI, daemon and management bridge passed v1 and hybrid
completion and authenticated management tests. The separate interop driver
came from `c692a07`. The run exercised the WebUI, CLI, MCP and 17 authorized
operations. This does not establish reproducibility across Windows hosts
or redistribution rights.

## Earlier comparison using the workflow toolchain

On 2026-12-25, a local Windows x64 build verified Artery commit
`b3cda9557433b44a84b08b15f85b8774d781e2d7` using the
[release procedure](../release.md) and the Windows toolchain versions pinned
in the [package workflow](../../.github/workflows/package.yml).

- Windows 10.0.26300.0, PowerShell 7.6.11, Clang and LLD 20.1.8,
  MSVC 14.44.35207, and Windows SDK 10.0.26100.0.
- Blood `0.0.22 (#bf91a928, store vintage #97d9c993)` from the Windows x64
  ZIP with SHA-256
  `52292dd17861f8f33edab7b8f395e52487d184c5da01c6e2392d2cb2132cfbff`.
  The installed compiler, notices, and sysroot matched the verified archive.
- Microsoft Visual C++ runtime `14.44.35211.0` had a valid Microsoft
  Authenticode signature and SHA-256
  `d5e4d9a3e835fa679450145d6a7d94e36573a509317111904d9b3712c30d9066`.
- `package.lock` remained stable after fetching 15 dependencies and building.
  Its SHA-256 was
  `fb8afbd6100399496716f5c0d6d4183a263b685891042fe2004a4d648fa5e3fd`.

## Repeat the comparison

1. Prepare two clean checkouts of the recorded commit in distinct paths.
   Start each with a fresh workspace store. Give the second checkout its
   own temporary directory through `TEMP` and `TMP`.
2. Follow the release procedure in each checkout with the same verified
   inputs, target, and builder identifier. Set `BLOOD_JOBS=1`,
   `BLOOD_CPU=generic`, and `BLOOD_TOOLCHAIN_AUTO=0`. Build the CLI, daemon,
   management tool, importer, and desktop app serially using Blood's default
   release profile. Use separate binary output directories outside the
   checkouts. Check the lockfile with `git diff --exit-code HEAD -- package.lock`.
3. Stage each complete binary set with the verified runtime. Run
   `distribution verify`, extract each tar with `tar -xpf` into a new
   directory, then run `distribution verify-stage` on each extraction.
   Compare both SHA-256 hashes and bytes for each executable and the archive.

## Results

The second checkout started with a fresh workspace store for the importer
and reused that store for the other four application builds. The original
verified packager staged and verified the complete rebuilt set. Verification
also passed on a fresh extraction. Every executable, the runtime DLL, and
the 22,953,984-byte archive matched the first build byte for byte.

| File | SHA-256 in both builds |
| --- | --- |
| `Artery.exe` | `04f806f6b5b6a1f4a98ccdfbc50ea00195b62985427c04af67b34fd9d84bcbc3` |
| `bt.exe` | `9a90f686ada44c993fb5117c74cb9ee5a93ff4bd58e12922c432ada5a3113638` |
| `arteryd.exe` | `a30314f8453cab1afea063f7cec74b76400062cf64c0bb4a3f66a22f7cc2339b` |
| `management.exe` | `80b157565432d91407d40583eff519ac45d76b98431be22fce9fa7a88700e527` |
| `artery-migrate.exe` | `8e46c3a2f46932f4310eb23e3b4d675378a30ceef5d9f5f523d7827214cf7640` |
| `artery-windows-x64-unsigned-controlled-test.tar` | `ecc2225a90765bc7a9b4eed617cffd73bf7fd25c26f52f18b79ad47b113fe617` |

## Verification scope

`blood check tools/distribution`, `blood lint tools/distribution`, and
`blood test tools/distribution --engine native --timeout 30` passed. The
native suite ran 11 tests with zero skips and refusals. Independent
inspection of the first archive checked 17 USTAR members, 16 CycloneDX
components, executable and provenance records, notices, manifest entries,
and both checksum layers. Staging the first binary set twice yielded
identical archives.

Two separate processes using the first extracted `bt.exe` seeded and received
340,000 synthetic bytes over IPv4 loopback. The CLI recheck passed, and source
and output matched at SHA-256
`c38eed01a366a431ce0624985ed953d16cd334bc436c3429621737ac08f72aca`.
The smoke test covered CLI transfer and recheck. The build comparison uses
one host and one pinned toolchain. The package is unsigned and intended for
controlled testing.
