# RSS and Atom subscriptions

Each subscription grants access to one exact feed URL and a list of numeric
BitTorrent peers. It has up to four approval slots for exact metainfo URLs or
magnet topic sets. A matching title and enclosure can select an approval.
The HTTP client requests saved URLs with redirects disabled. The queue
receives verified public metainfo and the operator's peers.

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

To change the approved downloads, pass the entire new list of one to four
exact torrent URLs or magnet links to `bt feeds ./queue enclosures-replace releases URL_OR_MAGNET...`.
The feed URL and peers stay fixed. A receipt follows its exact URL or magnet
topic set even when the order changes. Removing an approval forgets its receipt.
Adding it again makes the current match eligible for another poll. Existing
queue jobs keep their settings.

Append `--exclude-title 'preview'` after the last enclosure approval when adding a
subscription to skip titles containing that text. Omit the option or pass an
empty value to disable exclusion. Existing subscriptions without an exclusion
continue to use their positive filter and saved receipts.
When adding a subscription, give `--exclude-title` its own value. Another
`--exclude-title`, a size option or `--start-paused` in that position fails
before saving. Use `feeds filter` to set a literal exclusion with one of those
values.

Append `--min-bytes=N` or `--max-bytes=N` after the enclosure approvals to set
inclusive bounds on total content bytes. Each bound takes unsigned decimal
bytes. When both are set the minimum must be at most the maximum.
`bt feeds ROOT size NAME [--min-bytes=N] [--max-bytes=N]` replaces both bounds
offline. Omit a bound to clear it, or omit both to clear the size rule.
The edit preserves the approved URLs, peers, labels, title filters, pause
state, receipts and jobs. Saved subscriptions without bounds continue to run.

`poll` runs one pass and can enqueue jobs while the daemon is offline. Run
`arteryd queue ./queue` to transfer the queued files. With the daemon running,
`bt feeds ./queue watch` polls immediately, then waits 60 seconds between
passes. Supply a poll interval from 5 to 3,600 seconds after `watch`. Stop the
watcher with Ctrl+C or stop the queue with `bt queue ./queue stop`. The watcher
checks for daemon shutdown between passes and during its sleep.

`bt feeds ./queue pause releases` skips the subscription in both `poll` and
`watch`, including source requests. `resume releases` makes it eligible for
the next pass. Both commands preserve receipts and existing jobs. New and
older subscriptions default to active. `list` includes the `paused` flag.

Append `--start-paused` after the enclosure URLs to publish matched jobs in
the paused state. The subscription still polls and records receipts as usual.
Use `bt feeds ROOT start-mode NAME paused` or
`bt feeds ROOT start-mode NAME running` to change the mode for future jobs.
The edit needs no daemon connection and can run while the daemon is active.
It fails if a poll or another edit holds the feed lock. It preserves polling
state, approvals, receipts and existing jobs. `list` shows the subscription's
`start_paused` flag. It defaults to false for new subscriptions and older
stores. Resume a paused job with `bt queue ROOT resume ID`.

Set [defaults for new jobs](../adr/0221-subscription-job-defaults.md)
with `bt feeds ROOT defaults NAME rarest|sequential normal|first-last DOWNLOAD UPLOAD`.
For example, `bt feeds jobs defaults local sequential first-last 524288 0`
prioritizes file edges, requests pieces in sequence and caps downloads at
512 KiB/s. Zero clears that direction's per-job limit. Use
`rarest normal 0 0` to reset all four settings. Inspect `defaults` in
`bt feeds ROOT list`. Existing jobs keep their own settings.

New subscriptions and changes to saved rules or controls use [store version five](../adr/0208-subscription-management.md). Each entry records both pause flags and a revision.
Active job defaults require store version six. Clearing the last active
defaults returns to version five. Artery reads versions one through four
with ordinary defaults and preserves approvals and receipts. Clients that
cannot read the saved version refuse it.

`bt feeds ./queue filter releases 'stable' --exclude-title 'preview'`
replaces both title filters on the named subscription. Omit
`--exclude-title` or pass an empty exclusion value to clear the existing
exclusion. An empty include value matches every title before exclusion.
The command runs offline and preserves the pause state, exact approved URLs,
peers, labels, receipts and existing queue jobs. It fails for unknown names,
invalid arguments or a busy feed lock. The next poll or preview applies the
new filters and still deduplicates releases against saved receipts.

`bt feeds ROOT labels NAME CATEGORY TAGS` replaces the category and tags for
future jobs from that subscription. Pass both arguments, using an empty string
to clear either field. Separate tags with commas. The command runs offline under
the feed lock and preserves approved URLs, peers, title and size rules, pause
state, receipts and all existing jobs. Unknown names, invalid labels and a busy
feed lock fail the edit.

`bt feeds ./queue preview releases` checks one named subscription under the
feed lock. A successful preview returns JSON with `paused` and `enclosures`.
For example, `{"paused":false,"enclosures":[0]}` selects the first approved
enclosure from the original `add` command. Positions are zero-based and use
the same title rules and receipt deduplication as a poll. A paused subscription
returns an empty array without contacting the source. An active preview
requests only its configured feed source and emits no URLs, titles, IDs or
receipt digests. It leaves feed state and queue jobs untouched. Unknown names,
busy locks and invalid feed responses fail the command. `--interface` refuses
`poll`, `watch` and `preview` before any feed network access.
A copied version-one store without `feeds.lock` uses a validated snapshot.
If a writer creates the lock during the snapshot read, retry the preview.
The snapshot can become stale if a writer starts after it was read.

`bt feeds ./queue remove releases` removes the subscription and its receipts.
Jobs already published to the queue retain their current state.

## Matching and retry

Both title filters use literal substrings with ASCII case folding. Each filter
allows up to 128 UTF-8 bytes and rejects control characters. Spaces, wildcards,
and regex punctuation are literal. For each approved enclosure slot, the first
item in document order that passes the title and episode rules is eligible.
Excluded items do not trigger metainfo requests or create receipts. A source
that changes the torrent behind a stable URL should put the latest matching
item first and use a new RSS GUID or Atom ID for each release. If the ID is
missing, the item title identifies the release.

Poll checks size after obtaining and validating the approved enclosure's metainfo. A
single-file torrent uses its file length. Multi-file torrents sum non-padding
file lengths, excluding alignment gaps. Feed size attributes and HTTP headers
play no role in this decision. The separate 1 GiB image ceiling includes
padding and alignment. Preview continues to report title and receipt
candidates and does not request metainfo even with size bounds configured.

The queue persists one receipt per approved enclosure slot. It records the
item after publication, when its torrent identifier is already in the queue,
when HTTP metainfo describes a private torrent, or when the torrent exceeds
the automatic size limit. Failed network requests, malformed responses and failed job publication are eligible
for retry on the next pass. A subscription size mismatch counts as refused
and leaves the receipt untouched so a later poll can apply changed bounds or
metainfo. The poll summary counts attempted feeds, added
jobs, existing jobs, refused torrents and operations eligible for retry.
Successfully published jobs use the queue's regular transfer retry policy.
Existing jobs keep their peers, labels and operator-selected state.

## Select TV episodes

Append `--episodes=S02E03-S02E05,S03E98-S04E02` after the enclosure approvals
when adding a subscription. Use `bt feeds ROOT episodes NAME RULE` to
replace the selection offline or `bt feeds ROOT episodes NAME` to clear it.
`list` shows the saved `episodes` rule. Existing subscriptions default to
an empty rule. An edit preserves exact approvals, title filters, size bounds,
pause settings, receipts and existing jobs.

A rule accepts at most 16 comma-separated terms with no spaces. Each term
selects a single episode or a closed inclusive range. Endpoints have exactly
two ASCII digits for the season and two for the episode, from 00 through 99.
The letters are case-insensitive. A range can span seasons and compares
season first, then episode. For example, `S03E98-S04E02` includes `S03E99`
and `S04E00`.

With the rule enabled, a title must contain exactly one complete episode
token. The title edges, ASCII spaces, tabs, periods, hyphens, underscores
and round or square brackets delimit tokens. For example, `Show.S02E03.1080p`
can match. Alternate formats such as `2x03` and a pair such as
`S02E03-S02E04` do not match. Preview and poll apply the episode rule
alongside the existing title and receipt rules before any enclosure request.

Episode rules require version three or later. Each subscription in these stores has an explicit episode rule, which can be empty.
See [the episode rule decision](../adr/0152-episode-rules.md) for the upstream
scope.

## Approve a magnet enclosure

Pass a quoted magnet URI in an enclosure position to approve that exact topic
set. Slots can mix metainfo URLs and magnets.

```powershell
bt feeds ./queue add magnet-release https://publisher.example/feed.atom 127.0.0.1:51378 'stable' 'Releases' 'atom,stable' 'magnet:?xt=urn:btih:0123456789abcdef0123456789abcdef01234567' --start-paused
```

Approve one BTIH (40 hex or 32 base32 characters), one BTMH (hex multihash
prefix `1220` and the full 64-character SHA-256 digest), or both for a hybrid.
The feed enclosure must have the same complete topic set. Topic order and
supported encodings are normalized. Unsupported, duplicate, or conflicting
topics, including numbered topic keys, make the enclosure ineligible. Display
names, tracker URLs, web seeds and peer hints are discarded. Feed magnets
provide no DNS, DHT, tracker, web seed, or peer discovery authority.

Preview lists matching slot indices without resolving metadata. Poll resolves
the saved topics through the subscription's numeric TCP peers, subject to the
queue IP filter and a ten-second aggregate lookup deadline per enclosure.
Every supplied identity must match verified
public metainfo before admission. A metadata lookup that fails, including
when the peer's metadata is private, counts as a retry and leaves the receipt
unchanged. Use only public torrent identifiers because the peer sees the
identifier before Artery learns the private flag. Size limits, labels,
start-paused and receipts work as for metainfo URLs.

Magnet approvals require version four or later.
Existing URL-only subscriptions continue to use their saved approvals and
receipts. See the [magnet approval decision](../adr/0199-feed-magnet-approvals.md).

With the CLI, daemon and fixture built from the same checkout, run
`interop feed-magnets BT DAEMON INTEROP NEW_DIRECTORY` to verify RSS and Atom
magnet polling over loopback. The fixture provides an enclosure with an
unapproved secondary identity before the eligible enclosure. It expects only
feed requests on its HTTP port, even though the eligible link points its
tracker, web seed and peer hints at that port. The runner checks the paused
job, labels, receipt and repeat poll before resuming through a separate seeder
and comparing the downloaded bytes.

The RSS and Atom loopback fixtures passed on Windows 11 x64 build 26300
using Blood 0.0.22. The CLI and seed peer used the same Artery executable.
Each download matched all 540,013 synthetic bytes.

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
- Each queue accepts 8 subscriptions, with 4 exact enclosure approvals each.
  Enclosure URLs and magnets are limited to 2,048 bytes, feed responses to 256 KiB, metainfo responses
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

The exclusion check used Windows 11 x64, Blood 0.0.22, and Artery CLI,
daemon, and HTTP fixture binaries built from the same revision. In both RSS
and Atom runs, the first poll recorded the eligible release and the second
made no enclosure request. Each 540,013-byte download matched the seed byte
for byte.

To exercise exclusion with the process fixture, run
`interop feed SAMPLE.torrent PORT rss` or use `atom` as the last argument.
Configure the corresponding loopback feed and enclosure with the positive
filter `release` and `--exclude-title preview`. The fixture serves a preview
before the eligible release at the same authorized enclosure URL. The first
poll should add one job and the second should make no enclosure request.
`bt feeds ROOT list` should show a receipt for RSS GUID `1` or Atom ID
`urn:local:1`, computed as the lowercase SHA-256 hex digest of the ID prefixed
with `id:`.

Build `bt`, `arteryd` and `interop` from the same checkout to run the automated
subscription controls exercise. On Windows, choose a new directory on a private
local NTFS volume. The runner expects IPv4 loopback on interface index 1.

```powershell
.\interop.exe feed-controls .\bt.exe .\arteryd.exe .\interop.exe .\feed-controls-run --check-trailing
```

The same command checks admission with a running daemon. RSS uses `--start-paused`
and Atom uses `start-mode NAME paused`. Both polls publish a stopped job.
Switching the subscription back to running and polling again must leave the
original transfer quiet. An explicit queue resume then downloads and compares
540,013 bytes. Both formats passed on Windows x64 and isolated Linux x86-64
with Blood 0.0.22.

For each format the runner checks the paused and active sequences below. It
replaces and clears filters while the quiet listener watches for connections.
The runner also edits and clears size rules offline and checks exact
540,013-byte bounds while the fixture advertises a one-byte enclosure.
The runner edits subscription labels before each poll. It checks that the
first job receives the first edit's labels and that the second poll adds no
job and preserves the receipt and published labels. It also edits the filters
after publication and verifies that the receipt and job files survive.
It compares the daemon
download byte for byte with the 540,013-byte synthetic seed. The optional
`--check-trailing` repeats the active RSS sequence in a fresh queue and requires
the listener to reject an extra connection. The run directory retains logs and
test queues.

Before size rules were added, the automated run passed on Windows 11 x64
(build 26300) with Blood 0.0.22
and all three executables built from the same checkout. RSS and Atom each
completed the transfer with matching bytes and unchanged preview snapshots.
The trailing RSS connection produced the fixture's usage diagnostic and exit
code 2, and the runner exited successfully.

To run the subscription controls manually, configure the same filters on a
fresh queue and append `--episodes=S02E05` when adding `local`.
Pause `local`, then start `interop feed SAMPLE.torrent PORT rss-quiet` in
another process. When it prints `Listening`, run these commands within the
fixture's ten-second observation window. Substitute the actual IPv4 loopback
interface index for `INDEX`.

```text
bt feeds ROOT preview local
bt feeds ROOT poll
bt --interface INDEX 127.0.0.1 feeds ROOT preview local
```

Check for `{"paused":true,"enclosures":[]}`, a poll report with zero counts,
and exit code 2 with `Feed networking cannot use --interface`, respectively.
The fixture must exit successfully after observing no connections. Then
resume the subscription and start `interop feed SAMPLE.torrent PORT rss-controls`
on the same port. After readiness, run these commands.

```text
bt feeds ROOT preview local
bt feeds ROOT poll
bt feeds ROOT episodes local S02E03-S02E04
bt feeds ROOT preview local
bt feeds ROOT filter local --stable --exclude-title preview
bt feeds ROOT preview local
bt feeds ROOT filter local release --exclude-title preview
bt feeds ROOT preview local
bt feeds ROOT poll
bt feeds ROOT episodes local
bt feeds ROOT poll
bt feeds ROOT preview local
```

The five previews should return enclosure arrays `[]`, `[0]`, `[]`, `[0]`
and `[]`, each with `"paused":false`. The three polls should each check one
feed and report zero, one and zero added jobs respectively. Compare queue
file hashes and modification times before and after each preview. The fixture
expects six feed requests, one metainfo request and two more feed requests,
followed by a three-second window in which any late
connection fails it. Repeat with `atom-quiet`, `atom-controls` and `feed.atom`.
To verify the fixture detects an extra request, repeat the active sequence
against a fresh fixture and immediately issue another `bt feeds ROOT preview
local` after the final preview. The fixture must exit unsuccessfully.

The original controls fixtures passed on Windows 11 x64 using Blood 0.0.22 and
independent Artery CLI, fixture, seeder and daemon processes from the same
build. Every preview preserved queue file hashes and modification times.
The fixture accepted one metainfo request per format. The pause/resume cycle
preserved the receipt, and each 540,013-byte download matched the seed.
