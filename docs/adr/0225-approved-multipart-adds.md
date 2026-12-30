# 0225. Accept approved WebUI downloads from multipart forms

Support the [qBittorrent add action](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1150-L1194)
on the existing authenticated compatibility listener. Use the same
[startup grants](0216-startup-download-approvals.md), audit, category checks,
queue filters and [group publication](0220-webui-approved-magnet-lists.md).
The operator still supplies every torrent and peer list before startup.

An uploaded file is a selector. Match its length and SHA-256 against the
original bytes read once when approving a public torrent. Use the in-memory
approval for every queue operation. Never parse an uploaded torrent, use
its filename, reread an approval path or log request bodies. Reject an
unknown, changed, ambiguous or duplicate file before admitting any job.

Accept a narrow [multipart/form-data](https://www.rfc-editor.org/rfc/rfc7578.html#section-4)
form for POST `torrents/add` only. Keep the existing 64 KiB request ceiling.
Require a single case-sensitive boundary of 1 to 70 ASCII characters,
CRLF framing, a final delimiter and one form-data disposition per part.
Allow at most 16 parts with 1 KiB of headers each and 16 KiB of UTF-8
text values in total. Reject duplicate text fields, nested forms, transfer
encodings and unknown fields. Pass literal text through the existing
option checks without URL decoding. Choose exactly one source, either
`urls` with the usual magnet rules or one to eight binary `torrents`
parts with filenames. Share all other supported options across the group.
Keep the existing URL-encoded request rules unchanged.
