# Roadmap

Use the [feature matrix](FEATURE-PARITY.md) for implemented behavior and the [compatibility matrix](COMPATIBILITY.md) for platform evidence. Release approval remains open.

1. Test restart, cancellation and interrupted publication with active queues, disk pressure and concurrent control changes. Extend bounded state models and crash injection.
2. Extend the verified v1 live handoff to v2 and hybrid with independent clients. Exercise additional third-party trackers and longer public seed queues. Test adaptive choking under mixed-client contention, path changes after a successful MTU probe, partial v2 proof exchange with independent clients and long mixed-source runs.
3. Verify Windows path and sharing semantics, isolated desktop integration and accessibility. Reproduce graphics on hardware and validate each target on its own OS.
4. Harden authenticated local management, DNS and outbound policy, interface binding, request budgets and audit retention. Review secret handling and unaudited first-party security components before any production exposure.
5. Expand managed tracker and file operations, migration fixtures, desktop automation, search and subscription controls. Match published qBittorrent behavior with independent client tests.
6. Measure scalability from one through 10,000 jobs, including mixed uploads and downloads, multi-gigabyte data, DHT latency and frame time. Require licensing review, security gates, reproducible package verification and signing before release.
