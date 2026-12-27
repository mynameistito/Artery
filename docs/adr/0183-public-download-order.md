# Public download order

The queue supports moving an incomplete public download one position up or
down, or to either end of the public download order. These operations follow
the queue-position controls in the pinned qBittorrent
[WebUI controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1720).
Paused incomplete downloads retain a position.
Until a user saves an order, dispatch uses ordinary arrival order and the
priority display uses canonical IDs. Once saved, new downloads follow the
saved entries in canonical ID order both on screen and at dispatch.

Keep a bounded list of canonical IDs in the queue root. Resolve aliases and
validate the existing record under the command lock. Audit the canonical ID
before publishing the replacement through the queue's atomic write path.
Discard stale entries when projecting priorities or saving a new order.

On startup and during wake polling, load the saved order for subsequent
claims. Only eligible ready downloads participate in ordering. Their original
ready positions are shared among those downloads, while other work keeps its
positions. Active claims, retry deadlines and seed scheduling retain their
existing lifecycle. If the order cannot be read, dispatch continues in its
ordinary ready order and management reports the record error.
