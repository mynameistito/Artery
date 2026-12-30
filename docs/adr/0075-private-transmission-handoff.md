# 0075. Exercise the live private queue handoff with Transmission

Run one v1 trial with Transmission CLI 4.1.1 as both the source and the fresh
receiver. Reuse the TCP-only profile and synthetic metainfo from the private
transfer suite. Keep the exact loopback UDP tracker approval, fresh process
profiles, and the packet, ticket, time and byte limits of the existing live
handoff.

The tracker can receive a withdrawal before the first source registration.
For Transmission, acknowledge that packet with an empty response. It cannot
register a peer, authorize a referral or satisfy the required source withdrawal.

Keep the source referral on IPv4 loopback. Bind the dedicated Artery peer
listener to the existing documentation address on the isolated loopback
device. The tracker proves local ownership before using that address for the
TCP identity probe and the receiver referral. Use the same primary wire hash,
port, peer ID and UDP key across the daemon lifecycle.

Stop Transmission CLI with SIGINT and require a successful process exit and
the corresponding stopped announce before starting the receiver. Wait for the
receiver's completion and stopped announces before stopping the daemon. Check
the original bytes, both fresh copies and both metainfo rechecks as in
[ADR 0062](0062-private-handoff-interop.md).

Allow 20 seconds for each Transmission process to exit after SIGINT. Its
[session close](https://github.com/transmission/transmission/blob/56442e2929cf4e9e20c8604a229e99fbb352190c/libtransmission/session.cc#L1455-L1500)
drains pending announcements and IP cache updates with a
[15-second default timeout](https://github.com/transmission/transmission/blob/56442e2929cf4e9e20c8604a229e99fbb352190c/libtransmission/transmission.h#L247).
The handoff still requires the tracker evidence and a zero exit status.
Use the tracker's 75-second lifetime for the tracker and the server spanning
both clients. The generic 30-second child limit expires during two normal
Transmission shutdowns. Keep the 30-second limits for individual transfer
checks and reserve the shutdown allowance separately for each client.

The fixture follows the private discovery and UDP announce rules.
[BEP 27](https://www.bittorrent.org/beps/bep_0027.html)
[BEP 15](https://www.bittorrent.org/beps/bep_0015.html)
[Transmission 4.1.1 CLI](https://github.com/transmission/transmission/blob/4.1.1/cli/cli.cc)
