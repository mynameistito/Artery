# 0229. Share a piece picker across explicit TCP and uTP peers

Use one download and one output image for a public torrent with separate
operator-supplied TCP and uTP lists. Both speak the
[BEP 3 peer protocol](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst).
Each [uTP connection](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst)
retains its own congestion control, acknowledgement and retransmission state.

Require at least one explicit numeric destination per transport and at most
eight in total before filtering. Reject repeated endpoints within a transport.
An address and port can name both a TCP and UDP listener when explicitly listed
for both. Filter each list independently and keep the surviving transport if
the other is fully denied. Never infer another protocol for an address.

Assign disjoint worker slots, initialize rarity for the combined width and
share piece ownership, verification, storage errors and cancellation.
Join every worker before final sync and verification. Use standalone fresh
and resume downloads first. Require exact local metainfo. Exclude private
jobs, magnets, discovery, proxy routes and web seeds. Exercise complementary
partial senders in separate processes and compare the complete image.
