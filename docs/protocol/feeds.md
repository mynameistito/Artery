# RSS and Atom subscriptions

Each subscription grants access to one exact feed URL, up to four exact metainfo
URLs and a list of numeric BitTorrent peers. A matching title and enclosure can
select an authorized URL. The HTTP client requests the URL from the subscription
record, with redirects disabled. The queue receives public metainfo and the
operator's peers. Feed entries supply no filesystem paths, peers, trackers or
magnet identifiers to the downloader.

Configuration and enclosure history live in an atomically replaced record under
the queue root. Keep that directory account-private. Polls and configuration
changes serialize through a file lock. A job is staged with its category and
tags before it becomes visible to the daemon. Polls recognize existing queue
jobs by torrent identifier, including removed jobs.

## Configure and run

Use `bt` and `arteryd` built with Blood 0.0.22. In this example, replace the
example URLs and numeric peer endpoint with operator-controlled services.
`TAGS` is a comma-separated list. Pass an empty string for a category or list
of tags you want to omit. An empty title filter matches all titles.

```powershell
bt queue ./queue init
bt feeds ./queue add releases https://publisher.example/feed.atom 127.0.0.1:51378 'stable' 'Releases' 'atom,stable' https://publisher.example/latest.torrent
bt feeds ./queue list
bt feeds ./queue poll
```

`poll` runs one pass and can enqueue jobs while the daemon is offline. Run
`arteryd queue ./queue` to transfer the queued files. With the daemon running,
`bt feeds ./queue watch` polls immediately, then waits 60 seconds between
passes. Supply a poll interval from 5 to 3,600 seconds after `watch`. Stop the
watcher with Ctrl+C or stop the queue with `bt queue ./queue stop`. The watcher
checks for daemon shutdown between passes and during its sleep.

`bt feeds ./queue remove releases` removes the subscription and its receipts.
Jobs already published to the queue retain their current state.

## Matching and retry

The title filter is an ASCII case-insensitive substring. For each authorized
enclosure URL, the first matching item in document order is eligible. A source
that changes the torrent behind a stable URL should put the latest matching
item first and use a new RSS GUID or Atom ID for each release. If the ID is
missing, the item title identifies the release.

The queue persists one receipt per authorized enclosure URL. It records the
item after publication, when its torrent identifier is already in the queue,
or when the torrent is private or above the automatic size limit. Failed
network requests, malformed responses and failed job publication are eligible
for retry on the next pass. The poll summary counts attempted feeds, added
jobs, existing jobs, refused torrents and operations eligible for retry.
Successfully published jobs use the queue's regular transfer retry policy.
Existing jobs keep their peers, labels and operator-selected state.

## Supported inputs and limits

- RSS 2.0 uses `channel/item/enclosure`. Atom uses `feed/entry/link` with
  `rel="enclosure"` and the Atom namespace. Atom elements use a common default
  namespace or the same prefix as the root. Both formats use UTF-8 and plain
  title text. Enclosures may omit the MIME type or declare
  `application/x-bittorrent` or `application/octet-stream`.
- HTTPS permits ASCII dotted hostnames and optional explicit ports. The HTTP
  client rejects non-global addresses for HTTPS. For controlled fixtures,
  only `http://127.0.0.1:PORT/feed.rss`, `/feed.atom` and
  `/payload.torrent` are permitted, on ports 1024 through 65535. HTTP responses
  must be full, identity-encoded 200 responses. Relative URLs, credentials,
  fragments and redirects are excluded.
- Each queue accepts 8 subscriptions, with 4 exact enclosure URLs each.
  URLs are limited to 2,048 bytes, feed responses to 256 KiB, metainfo responses
  to 8 MiB and automatic torrent images to 1 GiB. Each HTTP request has a
  10-second timeout. Each XML document permits up to 128 items, 8 distinct
  torrent enclosure URLs per item, 4,096 tokens and 24 levels of nesting.
  Titles and item IDs are limited to 1,024 bytes each. The configuration and
  receipts are limited to 128 KiB.
- The parser accepts predefined XML character escapes, numeric references and
  CDATA. It refuses DTDs, entity declarations and unknown entity names.

HTTPS uses the pinned Blood HTTP and TLS implementation. The project security
limits apply to feeds and the resulting queue jobs. See [SECURITY.md](../../SECURITY.md).

## Verification

On Windows 11 x64 with Blood 0.0.22, a local Blood HTTP fixture, Artery CLI
seeder and Artery daemon ran as separate processes. An RSS watch and an Atom
one-shot poll each queued a transfer. Both 540,013-byte downloads matched the
seed byte for byte. Labels and receipts persisted, and stopping the daemon
also stopped the watcher. This exercise covered the loopback HTTP transport.
