# Functional parity

| Area | Implemented or exercised | Remaining |
| --- | --- | --- |
| BEP 3 | v1 creation including file trees, TCP get and seed, pipelined blocks, bitfield and HAVE, eight-peer limit, priority-aware rarest-first and sequential selection, two-peer duplicate requests and cancellation, queue download and seed upload limits | Choking policy, alternate speed schedules, swarm-wide share policy |
| BEP 9, 10 | Metadata exchange, hex and base32 BTIH, SHA-256 BTMH, mixed magnets | Bootstrap without an explicit peer, extension negotiation breadth |
| BEP 7, 12, 15, 23 | One HTTP or UDP started announce, compact IPv4 and IPv6 UDP, HTTP peers6 parsing, numeric IPv6 peer transport, approved tier fallback | HTTPS and public tracker verification, daemon integration and persistent tier preference |
| BEP 6 | Fast negotiation, Have All/None, hint validation, choked request rejection, IPv4 Allowed Fast offers, rejection retries and late-block handling | Cross-client Fast validation and adaptive scheduling |
| BEP 19 | Explicit HTTP ranges, cross-file assembly and padding | Automatic source selection, concurrent peer and web-seed scheduling |
| BEP 27 | Single approved embedded tracker for private downloads, no DHT, PEX or LSD | Authenticated private tracker seeding and persistent private sessions |
| BEP 47, 52 | Padding layouts, v2 tree and hybrid single-file creation, multi-file reading, Merkle roots and piece layers, v2 magnet resolution | Full hash proofs, leaf requests, broader hybrid interoperability |
| BEP 5, 32, 42, 43 | IPv4 and IPv6 lookups, address checks, explicit loopback nodes with routing persistence, refresh and token-authenticated announce_peer | Public serving, public interoperability, daemon integration |
| BEP 11, 14 | Initial inbound PEX and one-shot IPv4 multicast discovery | Periodic exchange, dropped peers, IPv6 multicast |
| BEP 29 | Explicit single-peer uTP get and seed, v1/v2/hybrid loopback transfers, v1 transfers with Transmission in both directions, loss recovery and ordered delivery | Adaptive MTU, zero-window probing, discovery and queue integration, WAN validation |
| Storage | Exclusive outputs, directory-relative tree operations, offset I/O over 4 GiB, verified noncontiguous recovery, atomic JSON, per-image limits, native reservation, opt-in same-boot Linux fast resume | Cross-platform fast resume and reservation, volume-wide budgets, free-space reporting, automatic moves and power-loss verification |
| Desktop | Windows and Linux X11 desktop, native queue, virtual transfer and file lists, worker I/O, bulk selection, columns, keyboard controls, upload totals, ratios and sampled rate graph, search, filters, file ranks, live download peers and piece coverage, labels, inspector and light/dark themes | Upload peers, tracker details, system theme, tray, persistent preferences and accessibility testing |
| Headless | Up to four downloads, retry backoff, optional loopback sharing and ratio caps, cooperative stop, shared local control, lock health, optional authenticated loopback RPC, phase journal and live SSE | Concurrent upload peers, service setup, detailed diagnostics |
| Integrations | JSON-RPC v1 and MCP over stdio, optional authenticated qBittorrent Web API subset, CLI, labels, file ranks, audit requests, settings backup, watch folders, approved RSS and Atom rules, bencoded qBittorrent migration | Remote management, full Web API coverage, SQLite migration, automation rules, proxy, VPN and IP filters, completion |
| Delivery | Windows binaries, Linux X11 and headless, CI definitions | Hosted runs, security scans, comparative benchmarks, SBOM, provenance, installers, licensing and signing |
