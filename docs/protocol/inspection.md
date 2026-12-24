# Queue and tracker inspection

The desktop **Activity** view polls the queue phase journal while open. It fetches deltas by cursor and retains up to 128 events, newest first. It replaces its current view on a cursor reset and retains the last readable entries if a read fails. The local CLI and authenticated listeners use the same journal. [Queue events API](../API.md)

## Tracker inventory

The inspector reads the effective tiers from local metainfo. The `announce-list` takes precedence over `announce`. Tier order and entry order are preserved, with up to 32 tiers and 128 entries. [BEP 12](https://www.bittorrent.org/beps/bep_0012.html)

HTTP, HTTPS and UDP origins can display an ASCII host or bracketed IPv6 address and an optional numeric port. User information, paths, queries and fragments are discarded. An empty origin in a tier represents an address that could not be displayed safely. Origins serve as labels. Inspecting them performs no DNS lookup, authorization, announce or scrape.

New queue jobs persist only this display inventory in `trackers.json` alongside their normalized metainfo. Older jobs whose tracker fields were discarded report unavailable inventory. The queue uses configured peer endpoints and has no saved per-tracker announce result. Standalone tracker transfers do not publish their session state to the queue. The existing private-torrent admission policy applies. [BEP 27](https://www.bittorrent.org/beps/bep_0027.html)

| Read surface | Request |
| --- | --- |
| Local torrent | `bt tracker-info TORRENT` |
| Local queue | `bt queue ROOT trackers ID` |
| Management listener | JSON-RPC `v1.trackers` with `{"id":"INFO_HASH"}` |
| MCP stdio | `tools/call` with name `trackers` and arguments `{"id":"INFO_HASH"}` |
| Optional qBittorrent compatibility listener | `GET /api/v2/torrents/trackers?hash=INFO_HASH` |

The native JSON result contains `metadata`, `restricted` and `tiers`. The `available` state includes a possibly empty array of tiers. The `unavailable` state means there is no saved inventory. The `invalid` state means the metainfo’s tracker fields could not be parsed. A corrupted queue inventory fails the read.

The compatibility response contains one row per entry, with a zero-based `tier` and the redacted origin in `url`. Status is `1` for a metadata entry the queue has not contacted, and peer, seed, leech and download counts are `-1`. Empty, unavailable and invalid inventories return an empty array. The compatibility listener requires its existing explicit opt-in and API authentication.
