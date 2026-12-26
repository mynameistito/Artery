# Additive metadata extension handshakes

[BEP 10](https://www.bittorrent.org/beps/bep_0010.html) makes each peer's
extension IDs local to that peer. The shared TCP and uTP metadata code
applies handshake updates to the outbound `ut_metadata` ID. An omitted
mapping preserves the current value, zero disables the extension, and a
positive byte replaces the ID for future sends. Artery continues to receive
[BEP 9](https://www.bittorrent.org/beps/bep_0009.html) messages on its
advertised ID 1.

Serving handshakes count against the connection's frame limit. Serving
requests still consume the original metadata reply budget across remaps.
Resolving charges every handshake and unrelated frame against the existing
64-frame allowance. A declared metadata size must be positive, within the
existing metadata ceiling, and consistent for the exchange.

The resolver sends one request at a time once both a size and an enabled ID
are known. Sending the first or a subsequent request starts a response
window within the existing lookup deadline. Handshakes preserve the
outstanding request and its deadline. Incidental hash rejects use the
same active deadline for writes on either transport. Data received while
disabled or without an outstanding request is
invalid. After a valid block, the next request uses the latest enabled ID.
Existing block validation and metadata identity verification still apply.
Unknown BEP 9 message types consume the applicable frame allowance and
leave the request, reply budget and deadline intact.
