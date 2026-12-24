# Functional parity

| Area | Implemented or exercised | Remaining |
| --- | --- | --- |
| BEP 3 | v1 creation including file trees, TCP get and seed, pipelined blocks, bitfield and HAVE, eight-peer limit, ranked selection, queue download and seed upload limits | Choking policy, endgame, alternate speed schedules, rarest-first, swarm-wide share policy |
| BEP 9, 10 | Metadata exchange, hex and base32 BTIH, SHA-256 BTMH, mixed magnets | Bootstrap without an explicit peer, extension negotiation breadth |
| BEP 7, 12, 15, 23 | One HTTP or UDP started announce, compact IPv4, HTTP peers6 parsing, numeric IPv6 peer transport, approved tier fallback | HTTPS verification, UDP IPv6, recurring, completed and stopped events, retries and persistent tier preference |
| BEP 6 | Fast negotiation, Have All/None, hint validation, choked request rejection | Allowed Fast set generation and scheduling, rejection retries |
| BEP 19 | Explicit HTTP ranges, cross-file assembly and padding | Automatic source selection, concurrent peer and web-seed scheduling |
| BEP 27 | Refuse private networking after metadata is known | Authorized private tracker sessions |
| BEP 47, 52 | Padding layouts, v2 and hybrid single-file creation, multi-file reading, Merkle roots and piece layers, v2 magnet resolution | Full hash proofs, leaf requests, v2 tree creation, broader hybrid interoperability |
| BEP 5, 42, 43 | Read-only IPv4 get_peers, XOR-ordered referrals, CRC32C node checks and two-node loopback fixture | Persistent K-buckets, refresh, announce_peer, IPv6, public interoperability |
| BEP 11, 14 | Initial inbound PEX and one-shot IPv4 multicast discovery | Periodic exchange, dropped peers, IPv6 multicast |
| BEP 29 | Pending | uTP |
| Storage | Exclusive outputs, directory-relative tree operations, offset I/O over 4 GiB, verified noncontiguous recovery, atomic JSON, crash restart | Fast resume, allocation and cache settings, automatic moves, free-space and power-loss handling |
| Desktop | Windows native queue, upload totals and ratios, search, paging, filters, controls, file ranks, configured peers, labels, inspector and light/dark themes | Live peers, tracker details, graphs, system theme, tray, keyboard and accessibility testing, background inspection and virtualization |
| Headless | Up to four downloads, retry backoff, optional loopback sharing and ratio caps, cooperative stop, shared local control, lock health | Concurrent upload peers, authenticated IPC, service setup, logs and events |
| Integrations | JSON-RPC v1 and MCP over stdio, CLI, labels, file ranks, audit requests | Remote management, qBittorrent Web API, RSS, migration, watch folders, automation, proxy, VPN and IP filters, backup, completion |
| Delivery | Windows binaries, Linux headless, CI definitions | Hosted runs, security scans, comparative benchmarks, SBOM, provenance, installers, licensing and signing |
