# Roadmap

See [parity](FEATURE-PARITY.md) for the tested subset. All milestones remain open.

1. Extend platform evidence to native Linux GPU rendering, ARM and macOS. Reproduce compiler restrictions in minimal workspaces. Expand deterministic effect models for scheduler safety and crash recovery.
2. Complete tracker lifecycle, secure private-session policy, cancellation and retry. Extend the DHT routing table and add ongoing PEX and IPv6 local discovery, uTP, combined peer and web-seed transfers and more BEP 52 proof cases against isolated clients.
3. Extend bandwidth, queue and seeding policy, disk budgets and fast restart. Exercise concurrent mutations, stalled peers, disk failures and multi-gigabyte transfers.
4. Serialize management through authenticated local IPC. Move blocking desktop operations off the UI thread and add peer inspection, live socket counters, shortcuts and accessibility coverage.
5. Gate optional remote management, compatibility, expanded migration and automation behind scoped permissions and interoperability tests.
6. Require security and licensing review, measured performance, regression gates, signed packages, SBOMs and provenance before release.
