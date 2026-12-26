# Queue and tracker inspection

The desktop **Activity** view polls the queue phase journal while open. It fetches deltas by cursor and retains up to 128 events, newest first. It replaces its current view on a cursor reset and retains the last readable entries if a read fails. The local CLI and authenticated listeners use the same journal. [Queue events API](../API.md)

## Tracker inventory

The inspector reads the effective tiers from local metainfo. The `announce-list` takes precedence over `announce`. Tier order and entry order are preserved, with up to 32 tiers and 128 entries. [BEP 12](https://www.bittorrent.org/beps/bep_0012.html)

HTTP, HTTPS and UDP origins can display an ASCII host or bracketed IPv6 address and an optional numeric port. User information, paths, queries and fragments are discarded. An empty origin in a tier represents an address that could not be displayed safely. Origins serve as labels. Inspecting them performs no DNS lookup, authorization, announce or scrape.

Public jobs store this display inventory in `trackers.json`. Older jobs whose tracker fields were discarded report unavailable inventory. Approved tracker jobs store their private approvals and [announce results](queue-trackers.md) separately. Standalone sessions do not update the queue. For [private jobs](private-queue.md) the local CLI reports a restricted torrent with no origins. The desktop and management services omit these jobs.

| Read surface | Request |
| --- | --- |
| Local torrent | `bt tracker-info TORRENT` |
| Local queue | `bt queue ROOT trackers ID` |
| Management listener | JSON-RPC `v1.trackers` with `{"id":"INFO_HASH"}` |
| MCP stdio | `tools/call` with name `trackers` and arguments `{"id":"INFO_HASH"}` |
| Optional qBittorrent compatibility listener | `GET /api/v2/torrents/trackers?hash=INFO_HASH` |

The native JSON result contains `metadata`, `restricted` and `tiers`. The `available` state includes a possibly empty array of tiers. The `unavailable` state means there is no saved inventory. The `invalid` state means the metainfo’s tracker fields could not be parsed. A corrupted queue inventory fails the read.

The compatibility response contains one row per entry, with a zero-based `tier` and the redacted origin in `url`. The display inventory has no per-origin session state. Its compatibility status is `1` and its peer, seed, leech and download counts are `-1`. Read `bt queue ROOT tracker-status ID` for actual announce counters. Empty, unavailable and invalid inventories return an empty array. The compatibility listener requires its existing explicit opt-in and API authentication.

## Web seed origins

With `--compat` enabled, an authenticated `GET /api/v2/torrents/webseeds?hash=INFO_HASH` returns an array such as `[{"url":"https://mirror.example"}]`. A well-formed hash that does not resolve to a unique public job returns 404. This also hides private jobs and jobs awaiting removal. Missing, repeated or malformed parameters return 400.

Artery inspects the [BEP 19 list](../adr/0133-web-seed-origins.md) in public metainfo at admission and saves distinct HTTP and HTTPS origins in `webseeds.json`. It drops credentials, IP literals, local names, paths, queries and fragments. Hostnames and nondefault ports remain visible. An older job without a saved record uses any origins available from its metainfo. A job with no usable origins returns `[]`. A malformed record fails the read.

Internationalized domain suffixes supplied as ASCII labels such as `xn--p1ai` remain in that form. The inventory performs no Unicode conversion or registration checks. Use these values for inspection only. The request does not resolve the host or start a download.
