# 9. BEP 52 hash exchange and hybrid trees

Use TCP peer messages 21–23 to resolve missing piece layers and to serve hashes for the complete torrent selected by the handshake. Check every response against its outstanding request and authenticate each batch against the file root in the verified info dictionary. A metainfo-backed seed can derive upper nodes from validated piece layers. For leaf requests, verify the relevant local piece against metainfo before using its block hashes.

Limit requests to 512 aligned hashes at the leaf or piece layer, and bound proof depth by the file tree. Keep one outstanding hash request during magnet resolution. Bound frames, local read work, the number of served requests and the size of reconstructed metainfo. Refuse private metainfo before serving or requesting any file hashes.

Use BEP 47 padding when creating a hybrid directory torrent. Both info hashes describe the same piece-aligned files. Hash the actual file ranges for v2 and the aligned image for v1, including zero padding. Use the existing no-follow collection and exclusive image creation.
