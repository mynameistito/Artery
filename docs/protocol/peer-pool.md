# Public TCP peer exchange download pool

`bt pex-get` and public queue jobs admitted with `add-pex` can dial up to 32 distinct endpoints per attempt. This includes the explicit bootstrap endpoints. At most eight TCP download lanes are active at once. Bootstrap endpoints are tried first. Eligible referrals are rotated by source, with up to 32 pending hints. Addresses are deduplicated across the attempt. A later queue retry starts with the saved bootstrap list and a fresh referral pool.

When a connection fails, its lane can dial another eligible peer. A peer with a known inventory can also leave early after exhausting its wanted pieces, provided its lane first reserves a replacement. A peer stays eligible to help if it advertises a piece that is still in flight and might be released. Verified pieces stay in the image across lane changes. Existing connection, handshake, frame and request deadlines apply.

The existing [queue PEX approval](../adr/0038-queue-pex.md) still governs destination addresses and the IP filter. The pool uses the same bootstrap syntax and is available only for opt-in public TCP PEX downloads. See [ADR 0070](../adr/0070-public-pex-download-pool.md).

Build the CLI, daemon and interop driver using the repository's pinned Blood toolchain. Use a new directory for each run. Both variants keep a handshake open, serve an oversized frame and use a chain of ephemeral IPv4 loopback referrals. The direct variant runs `pex-get` in a separate process. The queued variant admits the job with `add-pex`, waits for the daemon to mark it complete and stops the daemon. Both check that the first and last pieces come from different partial peers and compare the resulting bytes.

```sh
blood test --timeout 30 -k PEX
blood build bt.main -o bt
blood build daemon.main -o arteryd
blood build interop.main -o interop
./interop peer-pool ./bt /path/to/new-directory
./interop peer-pool ./bt ./arteryd /path/to/new-queue-fixture-directory
./interop peer-pool --full-pool ./bt /path/to/new-full-directory
./interop peer-pool --full-pool ./bt ./arteryd /path/to/new-full-queue-directory
```

The default runs ten candidate listeners alongside the bootstrap publisher.
`--full-pool` uses exactly 32 ephemeral IPv4 loopback sockets, including the
two explicit bootstrap endpoints and 30 referrals. It holds the early peers
at an eight-lane checkpoint before advertising candidate 8. A single readiness
poll checks the bootstrap publisher, stalled handshake and six negotiated
referrals. The fixture releases the barrier only when all eight sockets are
quiet. A readable socket, including EOF on the stalled connection, fails the
checkpoint. The oversized-frame peer is excluded from the checkpoint. Every
referral must be consumed, and only endpoint 32 serves the last piece. Both
entry points compare all 262,145 final bytes and check the original 45-second
deadline after comparison and worker teardown, including daemon shutdown when
used.
See [ADR 0118](../adr/0118-full-pex-pool.md).

`--choked` exercises the delayed replacement described in
[ADR 0121](../adr/0121-saturated-pex-rotation.md). Eight explicit IPv4 loopback
peers advertise the same wanted piece, negotiate PEX and remain choked without
Allowed Fast grants. After all eight handshakes, one peer advertises the ninth
endpoint. The driver drains the bootstrap connections while watching for that
dial. It requires the dial from 60 to under 120 seconds after the first
bootstrap advertisement begins, leaving a margin before the 150-second idle
timeout. It requires exactly one bootstrap closure before the ninth peer
serves the payload and measures that closure from the retiring peer's own
advertisement. It then checks the child exit and compares the output bytes.

```sh
blood test --timeout 30 -k "choked peer pool fixture"
./interop peer-pool --choked ./bt /path/to/new-choked-directory
./interop peer-pool --choked ./bt ./arteryd /path/to/new-choked-queue-directory
```

On Windows NT 10.0.26300 with Blood 0.0.22 and synthetic peer ID
`-ARPOOL-000000000001`, both direct and queued full-pool trials consumed all
30 referrals. The source and both output images had SHA-256
`c40afd116064f92a7957080dc5fce872650938f321f15a74bba08b0104f0db95`.

## Rotation and shutdown checks

At `7946c52` the ninth peer supplied the only payload byte after one
bootstrap connection closed. Each of these trials used eight choked
bootstrap peers advertising the wanted piece. Times run from the
first advertisement to the replacement dial.

| System with Blood 0.0.22 | Direct | Queued |
| --- | ---: | ---: |
| Windows 11 x64 | 60,079 ms | 60,018 ms |
| Debian 13 x86-64, shared KVM guest | 60,030 ms | 60,030 ms |

The Windows run also compared all 262,145 bytes in both 32-endpoint
transfers. Both Linux 32-endpoint transfers passed at `c907ecf` and
exercised every referral. Each trial ran on IPv4 loopback. These are
synthetic peers under [controlled conditions](../compatibility/ssh-gift.md).
