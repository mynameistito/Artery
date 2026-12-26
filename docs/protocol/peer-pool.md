# Public TCP peer exchange download pool

`bt pex-get` and public queue jobs admitted with `add-pex` can dial up to 32 distinct endpoints per attempt. This includes the explicit bootstrap endpoints. At most eight TCP download lanes are active at once. Bootstrap endpoints are tried first. Eligible referrals are rotated by source, with up to 32 pending hints. Addresses are deduplicated across the attempt. A later queue retry starts with the saved bootstrap list and a fresh referral pool.

When a connection fails, its lane can dial another eligible peer. While there is a referral waiting, a peer with a known inventory can also leave early after exhausting its wanted pieces. This includes pieces selected by queue priorities. A peer stays eligible to help if it advertises a piece that is still in flight and might be released. Verified pieces stay in the image across lane changes. Existing connection, handshake, frame and request deadlines apply.

The existing [queue PEX approval](../adr/0038-queue-pex.md) still governs destination addresses and the IP filter. The pool uses the same bootstrap syntax and is available only for opt-in public TCP PEX downloads. See [ADR 0070](../adr/0070-public-pex-download-pool.md).

Build the CLI and interop driver using the repository's pinned Blood toolchain. Run the fixture with a new directory. It launches a separate CLI process, keeps a handshake open, serves an oversized frame and uses a chain of ephemeral IPv4 loopback referrals. It checks that the first and last piece come from different partial peers and compares the resulting bytes.

```sh
blood test --timeout 30 -k PEX
blood build bt.main -o bt
blood build interop.main -o interop
./interop peer-pool ./bt /path/to/new-directory
```
