# 0066. Search explicitly selected Torznab providers

Add `bt search CONFIG --providers=NAME,NAME QUERY [--json]`. Resolve two
through four distinct configured names and validate their requests before
opening a connection. Send one request per provider in selection order using
the existing category, endpoint, interface and transport policies. Each
request retains the 10-second transport limit. The four-request ceiling
bounds transport time to 40 seconds apart from synchronous system DNS.

Aggregate up to 512 RSS candidates from at most four batches. Enforce both
limits at the merge boundary. Index exact normalized BEP 9 v1 and v2 topics
separately and compress parent paths during lookups. A hybrid result can
link both identities. If a connected group claims multiple distinct topics
for either version, discard the group. Retain the first row's metadata and
magnet for consistent groups and report the contributing provider names.
These identities are provider claims until metainfo is verified.

Report success, request failure and invalid RSS separately for each provider.
Emit partial results with exit status 7 when any request fails. Diagnostics
use validated names and fixed status text. The existing single-provider
command keeps its output schema and exit statuses.
