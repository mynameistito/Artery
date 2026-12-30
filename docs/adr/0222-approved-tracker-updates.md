# 0222. Scoped WebUI edits for paused public tracker jobs

Follow the [pinned tracker forms](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1367-L1472)
for one hash at a time. The operator explicitly grants each full queue ID
and a local file of up to eight exact tracker URLs at startup. Up to eight
`--tracker-updates ID FILE` grants can follow `--compat --control`, before
the optional `--peer-updates` and download pairs. Read each trusted regular
file once. Keep grants in memory only. Do not expose URLs in management
output, errors or audit. A grant alone cannot add a job or activate it.

* `addTrackers` takes newline-separated `urls`. A blank line starts another
  tier. Append the requested tiers after the existing tiers.
* `editTracker` takes an existing `url`, and `newUrl` or a zero-based
  `tier` or both. A new tier can be appended. Preserve order within a tier
  when only replacing a URL and remove empty tiers.
* `removeTrackers` takes pipe-separated `urls`. Clearing the last approval
  leaves the existing tracker-cleared behavior. Use one form decoding pass.
  Allow up to 50 KiB on add and remove for eight fully percent-encoded
  2,048-byte URLs, separators and a hash. Keep the 16 KiB cap elsewhere.

Under the command lock, resolve a public hash unambiguously, match the grant
and require a settled pause on a tracker-managed public job. Require every
URL named in the request, including removal and edit sources, in the exact
grant. Preserve unrelated old approvals. Refuse duplicates, missing sources,
unchanged edits or results beyond eight URLs or tiers. Audit the operation
and full job ID before saving through the existing tracker replacement path.
Leave the job paused. No forced announce, URL echo, wildcard or batch target.
Inspection of embedded tracker metadata remains separate from approval status.
