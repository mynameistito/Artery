# 0206. Standalone downloads from explicit uTP peers

Accept up to eight distinct numeric UDP endpoints for a public torrent.
Validate the list before filtering peers or opening the image. Use the
existing interface-bound network service and BEP 29 queue download workers,
with one socket and one piece in flight per peer. Workers share a picker
and finish within the existing session and frame limits when peers make
no progress. After the last piece is verified, give the finishing peer
its normal FIN linger before stopping idle workers. The command uses
only the supplied endpoints.

Keep the single-peer and magnet download paths. A multi-peer download
creates a new image exclusively. Resume opens an existing regular,
singly linked image without following the final symlink and hashes each
whole piece already present. Workers write and sync verified pieces and
the command rechecks the whole image before reporting success. A failed
transfer can leave a partial image for another explicit resume.
