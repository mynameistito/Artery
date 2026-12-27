# 0210. Resolve explicit uTP magnet swarms before opening images

Validate up to eight distinct numeric endpoints and apply the IP filter
before dialing. Use the configured interface-bound UDP service. Only
explicit endpoints participate in BEP 29 transport, BEP 9 metadata and
BEP 52 proof exchange. Authenticated private metadata ends the lookup
before another endpoint is contacted or an image is opened.

Try candidates in order with a shared 40-second monotonic deadline.
Divide time among the remaining candidates so silence cannot consume
their chances. Retain authenticated proof windows and request only
missing windows from subsequent peers.
After resolution, reopen sessions through the verified uTP swarm
picker with the magnet's original wire key and permitted hybrid
upgrade. Resume rechecks whole pieces in the existing image before
requesting data and repairs pure v2 alignment gaps before the final
sync and verification. Single-peer magnet downloads keep their
original metadata-to-payload session.

The pinned [BEP sources](../UPSTREAM.md) define the metadata, transport
and hash exchange. No new capabilities or discovery routes are required.
