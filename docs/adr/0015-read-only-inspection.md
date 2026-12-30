# Read-only queue inspection

The tracker inventory follows the effective metadata tiers from BEP 12. The queue preserves only display-safe origins in a bounded job record. It stores no tracker credentials, paths, queries or fragments for inspection. This record is independent of discovery, and the BEP 27 transfer policy applies as before.

The native desktop, CLI, MCP and authenticated management API use the same reader. The optional qBittorrent compatibility endpoint returns metadata rows with unknown activity and unavailable counts. It accepts no tracker mutations.
