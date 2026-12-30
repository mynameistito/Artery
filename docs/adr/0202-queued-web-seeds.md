# 0202. Queue downloads from approved web seeds

Use `bt queue ROOT add-webseed TORRENT APPROVAL_FILE` to create a public
web-only job. Apply [ADR 0188](0188-approved-web-seed-failover.md) once at
admission. Persist only the approved intersection, in file order, in the
private job record. Preserve the existing limits of eight distinct bases
and 2,048 bytes per URL. The job ID derives from the verified info dictionary.
Refuse reuse of an existing directory. Neither the original file nor a mutable
approval file supplies authority after admission. An operator can pause or
remove the job. A later direct readmission must discard the old approvals.

The runner accepts an explicit web range service. No new host grant is needed.
Keep the HTTP parser, literal loopback exception, public address checks,
source binding and range validation of the one-shot client. A nonempty queue
IP filter disables this route because the HTTP client cannot check all DNS
answers against that filter. Never mix this source with a private tracker,
peer discovery, a proxy or uTP. Never publish a base path in activity or
management views. A job can share its verified complete image under the
normal public sharing policy.

Resolve each matching mirror at admission with the HTTP URL parser and
host policy. Save one to sixteen approved numeric addresses for each base.
Validate every address again before a transfer. Keep the original host
for HTTP and TLS. Never refresh DNS from the queue worker. Blood 0.0.22
uses synchronous host lookup, which can outlast an HTTP deadline. A DNS
change requires a new approval. The loopback exception can only use the
literal address in its URL.

Issue separately paced ranges of at most 32 KiB. Reassemble a file segment
in memory and validate the complete piece before its first write.

Use the existing storage reservation, piece picker, rate controls, command
revisions and durable progress. Fetch a single piece at a time. A failed range
or hash retires its mirror for the attempt. Retry the same piece with the next
mirror. When a command interrupts a transfer, cancel the pending HTTP request
and check the job revision before requesting another range. Retain verified data across restart. Complete only
after the normal final image check. Recheck alone never contacts a mirror.

See [BEP 19](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0019.rst)
for URL expansion and range retrieval.
