# Search providers

Artery can query an operator-controlled Torznab-compatible RSS endpoint using a
local JSON configuration. A record authorizes one fixed endpoint. Search runs
against each explicitly selected provider and uses the single-hop HTTP transport
and bounded feed XML parser. Results carry only BEP 9 magnet identities and
display metadata. The configuration format accepts data records with a fixed
schema.

Save this example to `providers.json` and replace the endpoint with an
operator-approved service that serves public, legally redistributable results.

```json
{
  "version": 1,
  "providers": [
    {
      "name": "releases",
      "kind": "torznab",
      "endpoint": "https://search.example/api"
    }
  ]
}
```

```powershell
bt search ./providers.json --list
bt search ./providers.json releases 'public release'
bt search ./providers.json releases 'public release' --json
```

By default, each search sends one GET per provider with `t=search` and a UTF-8 percent-encoded `q`.
To restrict requests from one provider record, add an optional `categories`
field such as `"categories": [1000, 7000]`. Artery sends one `cat=1000,7000`
parameter. Omit the field or use an empty list for the provider's default.
Artery accepts up to 16 distinct IDs from 1 through 4,294,967,295. The
provider determines which results match the categories.
The provider sees the query. The CLI accepts HTTPS with a dotted ASCII host
and an optional port. For local fixtures it also accepts cleartext IPv4 at
`127.0.0.1` with an explicit unprivileged port. The endpoint path is fixed and
identifies a service route. Configuration permits no query string, fragment,
user information, credentials or custom headers. HTTPS uses the system trust
roots and the pinned Blood transport's global address policy. See
[SECURITY.md](../../SECURITY.md).

The response must be an identity-encoded HTTP 200 with UTF-8 RSS 2.0. The
client uses a single hop and applies a 10-second total transport deadline
with shorter connect, header and read-idle phase limits. The synchronous system
DNS resolver can outlast that deadline before control returns to the transport.
Limits are 16 KiB
and eight records for configuration, 256 UTF-8 bytes for a query, and 256 KiB,
128 items, 4,096 tokens and 24 nesting levels for XML. Magnet candidates may
come from a Torznab `magneturl` attribute, RSS enclosure or RSS link. Titles
and numbers are display data supplied by the provider. Items marked private,
with conflicting identities, or without a usable title and magnet are skipped.
Duplicate identities retain the first result in document order. The JSON
response has a provider name and a results array. Each result has a title,
an identity-only magnet, and optional size in bytes and seeder count.

## Filter results locally

```powershell
bt search ./providers.json releases 'public release' --min-seeders=5 --min-bytes=1024 --max-bytes=1048576
bt search ./providers.json --providers=releases,archives 'public release' --json --min-seeders=5
bt search ./providers.json releases 'public release' '--include-title=1080p' '--exclude-title=preview'
bt search ./providers.json --providers=releases,archives 'public release' --json '--include-title=release notes' --sort=title --limit=10
```

Both output formats accept these optional flags after the query, in any order
with `--json`. Each numeric flag accepts one unsigned 64-bit value written with ASCII
decimal digits. The bounds are inclusive and all supplied bounds must match.
A missing seeder count or size excludes a result when that field has a bound,
including a minimum of zero. Duplicate flags, invalid numbers, a minimum size
above the maximum, and flags appended to `--list` cause a usage error before
any requests.

`--include-title=TEXT` requires the title to contain the supplied text.
`--exclude-title=TEXT` drops titles containing the supplied text, even if they
match the include filter. Spaces and punctuation match literally, and case
folding applies only to ASCII letters. Each option may appear once and requires
1 to 128 valid UTF-8 bytes with no C0 or C1 control characters or DEL. Invalid
values, repeated options and title filters on `--list` cause a usage error
before any requests. The title filters combine with all numeric bounds.

Filtering runs after identity validation and deduplication, before sorting and
limiting. The first result
in the group supplies the metadata used for filtering, even when a later
duplicate would match. The filters leave the query, provider categories and
request count unchanged.

## Order and limit output

```powershell
bt search ./providers.json releases 'public release' --sort=seeders --limit=10
bt search ./providers.json --providers=releases,archives 'public release' --json --sort=title --limit=20
```

Both output formats accept `--sort=seeders`, `--sort=size`, or `--sort=title`
after the query. Seeder counts and sizes sort from largest to smallest, with
missing values last. Titles sort in ascending, case-sensitive UTF-8 byte
order. Equal keys retain their order from the deduplicated results. Without a
sort flag, results retain provider selection and document order.

`--limit=N` accepts ASCII decimal digits for an integer from 1 through 512.
Artery applies the limit to the combined results after deduplication, filtering,
and any requested sort. Omit the limit to emit every remaining result. Provider
statuses, candidate counts, request targets, and exit statuses are independent
of sorting and limiting. Duplicate or invalid options and either option on
`--list` cause a usage error before any requests.

## Search multiple providers

After adding each approved provider to the configuration, select two to four
distinct names in the order you want them queried.

```powershell
bt search ./providers.json --providers=releases,archives 'public release' --json
```

Each selected provider receives the same query and its own configured
categories. Artery validates the entire selection and query before connecting.
By default, it makes one request per selected provider in order, with up to 40 seconds
of transport time across four providers. System DNS can extend the elapsed
time. The per-provider limits bound aggregate RSS input to 1 MiB and output
to at most 512 results, each with a title capped at 1,024 bytes before
serialization.

The JSON response has `providers` and `results` arrays. Each provider entry
has a `provider` name, a `status` of `ok`, `request failed` or `invalid RSS`,
and a `candidates` count before deduplication and local filtering. An empty
successful response has status `ok` and zero candidates. Exit status 7 indicates one or more
provider failures, with results and status entries still emitted. Exit status
0 indicates that all selected providers responded successfully, including when
filters leave zero results.

Each result entry has `providers` with the contributing names and `result`
with the original result fields. The first matching row in selection and
document order supplies its title, magnet and optional counts. A hybrid can
connect matching v1 and v2 rows. If the resulting group contains different
hashes for the same version, Artery omits the group. The text format also
shows each provider's status and labels each result with its contributing
names.

Artery strips display names, trackers, web seeds and peer hints from magnets.
It does not retrieve URLs mentioned in the response or queue any results. A
magnet alone cannot establish whether the underlying torrent is public. To add
a selected public release, explicitly pass its returned magnet and your own
approved peers to `bt queue ROOT add MAGNET PEERS`. That command checks the
retrieved metainfo against the magnet and refuses private torrents.

## Fetch multiple pages

```powershell
bt search ./providers.json releases 'public release' --pages=3 --page-size=20
bt search ./providers.json --providers=releases,archives 'public release' --pages=2 --page-size=32 --json --limit=10
```

Supply both flags after the query. `--pages` accepts 2 through 4 and
`--page-size` accepts 1 through 32, using ASCII decimal digits. These bounds
apply separately to each explicitly selected provider. Requests reuse the
approved origin and path with the original query and categories. They append
Torznab `limit` and `offset` parameters. Offsets start at zero and advance by
the page size. Artery ignores server-provided paging metadata and links.

A provider stops on an empty or short page, a byte-identical response, a
repeated set of candidate identities with the same multiplicities, or an
error. Page length counts RSS items before candidate extraction. A page with
more items than requested is invalid RSS. A failed page discards that
provider's batch and uses the existing request or RSS failure status. A
successful provider's candidate count includes accepted pages before
deduplication. First results retain precedence in provider and page order.
`--limit` applies after local deduplication, filtering and sorting.

Pagination permits up to 16 requests, 4 MiB of RSS responses and 512
candidate rows. Each provider has a transport budget of 10 seconds per
requested page with a 10-second maximum per request. System DNS can outlast
the transport deadline. See [the pagination decision](../adr/0195-bounded-torznab-pagination.md).

## Loopback verification

The Blood fixture starts an ephemeral IPv4 loopback listener and runs the
CLI as a separate process. It checks request encoding and scope, both output
formats, and refusal of redirects, oversized bodies, unsupported encodings,
malformed RSS and a stalled response. Multi-provider cases cover selection
validation before I/O, ordered category requests, duplicate attribution,
successful empty responses, partial results after HTTP or RSS failures, and
the exit statuses for selections where all providers succeed or all fail.
Filter cases cover inclusive bounds, missing metadata, duplicate precedence,
unchanged request targets and usage errors before any connection.
Ordering and limit cases cover selection after deduplication and filtering,
including preserved provider attribution and statuses in partial JSON output.

The fixture passed on Windows 11 x64 with both executables built in development
mode using Blood 0.0.22.

```powershell
$env:BLOOD_JOBS = '2'
blood build bt.main --dev -o bt.exe
blood build interop.main --dev -o interop.exe
.\interop.exe search (Resolve-Path .\bt.exe).Path
```
