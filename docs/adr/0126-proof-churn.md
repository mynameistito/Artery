# 126. TCP peer churn during v2 magnet proofs

Run `interop proof-churn BT NEW_DIRECTORY` with a separately built Artery CLI. The fixture uses synthetic trackerless metainfo and ephemeral IPv4 loopback listeners. All listeners bind before the resolver starts. It reuses the two aligned windows of the existing 513-piece fixture.

The first peer delivers metainfo and a valid first window, then closes after sending one complete hash of the tail response. The next peer changes the real tail hash while preserving the padding and proof siblings. With no other peer, resolution must fail and leave the output absent. With an extension-capable third peer, the resolver's first frame after the handshake must request only the tail. The valid response must produce the exact expected torrent. Check output absence at the wire checkpoints before sending the valid tail. Bound listener and read waits, and reap the resolver on every exit.
