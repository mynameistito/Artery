# 0075. Exercise the live private queue handoff with Transmission

Run one v1 trial with Transmission CLI 4.1.1 as both the source and the fresh
receiver. Reuse the TCP-only profile and synthetic metainfo from the private
transfer suite. Keep the exact loopback UDP tracker approval, fresh process
profiles, and the packet, ticket, time and byte limits of the existing live
handoff.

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

The fixture follows the private discovery and UDP announce rules.
[BEP 27](https://www.bittorrent.org/beps/bep_0027.html)
[BEP 15](https://www.bittorrent.org/beps/bep_0015.html)
[Transmission 4.1.1 CLI](https://github.com/transmission/transmission/blob/4.1.1/cli/cli.cc)
