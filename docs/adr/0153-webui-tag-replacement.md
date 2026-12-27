# Replace tags on one public WebUI job

## Decision

The [pinned qBittorrent handler](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L2084-L2103)
requires `hashes` and `tags` and replaces the target torrent's tag set.
Artery accepts a form POST with each field exactly once and resolves a
single verified visible public job through the compatibility catalog.
Reject query parameters, unknown fields, bulk selectors and ambiguous
identifiers. An explicitly empty `tags` value clears the job's tags.

Resolve the alias and edit the labels under the same queue command lock.
Use the existing label validation and preserve the
category and apply the existing limits on tag size, count and duplicates.
Write an audit record with the operation and canonical job identifier
before saving. An audit failure prevents the edit.

The existing info, tags and maindata projections read the saved labels.
The tag list reflects tags attached to visible jobs.
