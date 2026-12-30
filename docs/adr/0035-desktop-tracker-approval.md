# 0035. Review public tracker jobs before queue admission

Torrent metadata may list arbitrary endpoints and some tracker URLs contain credentials. A file picker grants permission to read a torrent. It does not grant permission to contact its trackers.

## Decision

The desktop accepts a separate operator-controlled text file containing up to eight exact URLs. A read-only worker prepares a review of the public torrent, its identifier, payload size and the effective tracker origins in BEP 12 tier order. Paths, user information, queries and raw approvals stay out of the view. No URL from the torrent can enter a tier unless it was also supplied by the operator. Private torrents remain restricted to the CLI private workflow.

Submitting a review requires a separate action. On submission the worker reads both inputs again. It compares first-party SHA-256 digests of the metainfo and ordered approval list, checks the displayed values, and commits the exact parsed second snapshot. A mismatch, unreadable file, changed route, stale form, occupied job or cancellation before publication cannot enqueue the reviewed job. The reviewer may return to editing. No additional network service, package grant or foreign binding is required.

The daemon remains the only announcer for these jobs. Existing tracker policy, DNS filtering, timeouts and response checks apply when the daemon runs. Review can reject literal local targets before publication but cannot verify DNS results or availability. The HTTP loopback exception is limited to the existing controlled test endpoint. Raw approved URLs in the queue still require an account-private directory.
