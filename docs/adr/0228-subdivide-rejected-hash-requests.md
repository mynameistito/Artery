# 228. Recover a rejected piece layer in two aligned requests

A peer that has part of a file may be unable to serve a complete
[hash request](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0052.rst#L437-L478).
After a matching reject during a multi-peer lookup, try the lower and then
the upper half on the same connection. Each half must contain at least two
hashes and start on its own boundary. Keep the original file root, base
layer and proof depth. Authenticate every reply separately and retain
only real piece hashes. A malformed response still ends the peer attempt.

Keep the original request if neither half succeeds. After one succeeds,
keep only the other half pending, even across a disconnect. Subdivide at
most once per original window and at most 32 times per lookup. Try this
only while another peer is available. Preserve the transport deadlines,
one outstanding request, the [existing caps](0048-partial-peer-piece-layers.md)
and the final complete metainfo check. Never publish an incomplete result.
