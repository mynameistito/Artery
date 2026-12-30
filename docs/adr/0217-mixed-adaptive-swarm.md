# Mixed adaptive swarm fixture

Run `performance adaptive-mixed BT DAEMON INTEROP QBIT TRANSMISSION` in the
isolated Linux namespace documented for seed interoperability in
[the benchmark guide](../../benchmarks/README.md#independent-queue-seeding).
Use its loopback aliases, pinned client versions, and absolute executable paths.
Allow 355 seconds for the outer timeout.

Six qBittorrent-nox receivers use direct TCP and two Transmission CLI receivers
use separate one-shot UDP tracker referrals for TCP. Each receives a distinct
synthetic public v1 torrent in a fresh profile and download directory. The
daemon shares four upload slots and a 512 KiB/s ceiling across the eight jobs.
Reserve 192 MiB of temporary storage. Tracker ports are 49373 and 49374 (UDP),
Transmission listens on 49406 and 49407, and the daemon and qBittorrent use the
existing isolated fixture ports.

Require competing interest beyond the four active slots, productive overlap
between client families, and a first-write handoff before the daemon has sent
one payload in aggregate. Every receiver must produce a byte-identical file,
pass the torrent recheck, and have a corresponding settled upload total.
