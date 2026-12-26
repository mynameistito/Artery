# 13. Explicit peer discovery on TCP transfers

PEX runs only in explicit discovery commands for public torrents. A PEX message supplies candidate ports only within the local loopback test scope or at an IP explicitly supplied by the operator. The shared contact list records only outgoing TCP peers that completed a same-torrent handshake. Received PEX entries and incoming peers’ advertised ports cannot enter that list. Each recipient sees a bounded difference of the live list at most once a minute.

Local discovery remains an explicit per-interface command. It advertises only after binding the TCP listener and derives a transfer address from the UDP source and announced port. Blood 0.0.22 provides IPv4 multicast membership and scoped IPv6 destinations. [ADR 29](0029-ipv6-local-discovery.md) adds scoped IPv6 group membership through a separate service.
