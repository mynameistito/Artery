# 0195. Opt in to bounded Torznab pagination

Accept `--pages=2..4` and `--page-size=1..32` together on an explicit
single or multiple provider selection. Resolve all selected endpoints locally
before connecting. Append only numeric `limit` and `offset` parameters to the
validated request, starting at offset zero and stepping by the page size.
The [Torznab draft](https://torznab.github.io/spec-1.3-draft/torznab/Specification-v1.3.html)
defines these query parameters. Response metadata and links confer no authority.

Stop a provider on a short, empty or repeated page. Count RSS items before
candidate extraction. Refuse a response exceeding the requested size.
Discard a provider's batch on any request or RSS error and apply the existing
exit policy. Merge successful pages in request order before deduplication and
local filtering, sorting and limiting.

At most four providers, four pages per provider, 256 KiB per response and
512 candidate rows preserve the existing result ceiling. Each request retains
the 10-second transport deadline, for a maximum of 160 seconds of transport
time across providers. Synchronous system DNS can extend elapsed time.
