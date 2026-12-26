# Roadmap

Use the [feature matrix](FEATURE-PARITY.md) for implemented behavior and the [compatibility matrix](COMPATIBILITY.md) for platform evidence. Release approval remains open.

1. Test restart, cancellation and interrupted publication with active queues, disk pressure and concurrent control changes. Extend bounded state models and crash injection. Verify payload relocation on more local filesystems and investigate Windows and multi-file moves.
2. Exercise additional third-party trackers, repeated private handoffs under load with qBittorrent and Transmission and longer seed queues. Extend adaptive choking beyond six independent receivers, test IPv6 path changes, verify partial v2 proof exchange with independent clients and run longer mixed-source transfers.
3. Verify Windows path and sharing semantics, isolated desktop integration and accessibility. Reproduce graphics on hardware and validate each target on its own OS.
4. Harden authenticated local management, DNS and outbound policy, interface binding, request budgets and audit retention. Review secret handling and unaudited first-party security components before any production exposure.
5. Expand managed tracker and file operations, migration fixtures, desktop automation, search and subscription controls. Match published qBittorrent behavior with independent client tests.
6. Measure scalability from one through 10,000 jobs, including mixed uploads and downloads, multi-gigabyte data, DHT latency and frame time. Require licensing review, security gates, reproducible package verification and signing before release.
