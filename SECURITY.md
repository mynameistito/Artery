# Security boundary

**Experimental local testing only.** Blood 0.0.22 labels its crypto and TLS unaudited. The client uses its SHA-1 for v1 integrity, which cannot authenticate a publisher. SHA-256 has only a vector test. Do not distribute production binaries, accept confidential torrents or expose listeners through port forwarding.

## Threats and current controls

- Metadata and magnet input may be malicious. File parsing caps input at 8 MiB, 100,000 values and depth 48. Numbers are limited to unsigned 64-bit magnitude. Magnet input is limited to 8 KiB. URL hints are inert. No tracker URL, DNS name or web seed is fetched.
- File names are untrusted. Only operator-specified paths reach Fs. Output creation is exclusive. The program never deletes payloads. Use a private directory without shared writers, junctions or symlinks. Parent directory confinement, special files, local link races, Windows device paths and free space are not fully checked. A failed transfer can leave a partial output. Recheck it before use.
- Peers may send malformed or excessive frames. The engine limits piece size to 16 MiB and count to 400,000. Frame lengths are checked before allocation. Requests are capped at 16 KiB. Downloaded data is hashed before writing. Rechecked seed data is verified again when loaded into cache. The daemon serves one peer at a time.
- Peer reads have a ten-second idle wait. A slow sender or blocked write can still occupy a session. There is no absolute session deadline, send timeout, upload rate control or active cancellation. The stop marker drains between sessions.
- Only loopback is used. This does not authenticate other local users. Anyone able to reach the port and supply the info hash can retrieve data. The session file and stop marker rely on directory permissions. Keep both in a trusted location. No HTTP admin, cookies, remote commands or delete endpoints exist.
- Private torrents are inspectable and cannot enter peer or tracker handshakes. Trackers must be selected explicitly. UDP replies must match the source, action and random transaction ID. The test client accepts only loopback peer hints.
- No analytics or telemetry. Inspection exposes identifiers on stdout. Avoid sharing logs containing local paths or hashes.

Production gates include audited primitives, path confinement, authenticated local IPC, bounded cancellation, repeated hostile-input testing, disk failure recovery and platform review. An administrator API would also need explicit origin and host validation, CSRF controls, scoped permissions, secure transport and request budgets.
