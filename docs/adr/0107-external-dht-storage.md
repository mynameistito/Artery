# 0107. Query an isolated libtorrent DHT peer store

Verify the existing [BEP 5](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0005.rst#L330-L406)
client with a second implementation. Start qBittorrent-nox with DHT
enabled, an explicit numeric loopback address and only a numeric local
bootstrap. Use a disposable network namespace with loopback as its only
interface, no external routes, fresh profiles and synthetic public v1
metainfo. Disable local discovery, PEX, UPnP and NAT-PMP. Supply no
tracker, saved peers or explicit payload peer to the receiver.

Ask the external DHT node for peers. Use its token to publish a separate
Artery TCP seed. Have a fresh Artery process discover the seed from the
same node and compare the received image with the synthetic input.
A successful client launch, a routing-table count or a successful
announce alone cannot establish retrieval. Report individual stages
and keep a failed lookup distinct from a failed transfer.

Test IPv4 and [IPv6](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0032.rst#L176-L191)
independently with same-family endpoints, unprivileged ports and bounded
timeouts. Reuse the isolated external-client harness and existing CLI.
Keep local-only endpoint checks, token validation, the response-size
limit and process cleanup intact. The experiment grants no discovery
or publication authority to saved jobs. Reverse-direction discovery
requires separate evidence.
