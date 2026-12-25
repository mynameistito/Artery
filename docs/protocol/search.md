# Search providers

Artery can query an operator-controlled Torznab-compatible RSS endpoint using a
local JSON configuration. A record authorizes one fixed endpoint. Search runs
once against the named provider and uses the existing single-hop HTTP transport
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

Each search sends one GET with `t=search` and a UTF-8 percent-encoded `q`.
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

Artery strips display names, trackers, web seeds and peer hints from magnets.
It does not retrieve URLs mentioned in the response or queue any results. A
magnet alone cannot establish whether the underlying torrent is public. To add
a selected public release, explicitly pass its returned magnet and your own
approved peers to `bt queue ROOT add MAGNET PEERS`. That command checks the
retrieved metainfo against the magnet and refuses private torrents.

## Loopback verification

The Blood fixture starts an ephemeral IPv4 loopback listener and runs the
CLI as a separate process. It checks request encoding and scope, both output
formats, and refusal of redirects, oversized bodies, unsupported encodings,
malformed RSS and a stalled response.

The fixture passed on Windows 11 x64 with both executables built in development
mode using Blood 0.0.22.

```powershell
$env:BLOOD_JOBS = '2'
blood build bt.main --dev -o bt.exe
blood build interop.main --dev -o interop.exe
.\interop.exe search (Resolve-Path .\bt.exe).Path
```
