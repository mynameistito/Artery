# Functional parity

| Area | Exercised | Remaining |
| --- | --- | --- |
| BEP 3 | Single-file v1 create, inspect, exact info hash, sequential TCP get, seed, recheck | Multi-file, swarm scheduling, bitfield-aware selection, pipelining, choking policy, queue and rate management |
| BEP 9 and 10 | Hex and base32 BTIH extraction | Extension handshake, fetching metadata, btmh |
| BEP 15 and 23 | Loopback connect, started seed announce, compact v4 filtering | Retries, recurring and stopped announces, stable peer identity across announce and wire, discovery integration |
| BEP 27 | Refuse private networking | Authorized private tracker sessions |
| BEP 5, 6, 7, 11, 12, 14, 19, 29, 42, 47, 52 | None | DHT, fast, IPv6, PEX, tiers, LSD, web seeds, uTP, secure node IDs, padding, v2 and hybrid |
| Storage | Exclusive files, sync, cold recheck, verified prefix reuse into a new output | Large-file evidence, sparse allocation, fast resume, atomic state, cache and disk policy |
| Desktop | Local metadata, recheck results, light and dark controls | Responsive background work, transfer management, system theme, tray, graphs, accessibility and virtualization |
| Headless | Foreground single-seed service, JSON session, structured events and graceful idle stop | Concurrent queues, persistent downloads, authenticated IPC, health and installation |
| CLI | create, inspect, get, resume, seed, recheck, daemon start and stop | Shared management, complete JSON output, completion |
| Integration | Local qBittorrent seed to Artery | Reverse direction, Transmission, API, MCP, RSS, migration, watch folders, plugins, proxy and VPN policies |
| Delivery | Windows development binaries, Linux CI definition | Multi-OS test evidence, security scanning, regression baselines, SBOM, provenance, installers and signing |
