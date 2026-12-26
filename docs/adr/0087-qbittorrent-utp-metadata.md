# 0087 Independent uTP magnet fixture

Add an explicit benchmark mode for Artery fetching trackerless synthetic
magnets from qBittorrent-nox 5.1.4 with libtorrent 2.0.12. Require the existing
Linux PID and network namespace checks before starting either executable.
Reuse the benchmark's disposable profile and loopback WebUI to import the
torrent, verify its full identities and wait for checked seeding.

Configure and verify uTP-only peer traffic. Use the standalone Artery
`utp-resolve` and `utp-get` commands with one numeric loopback endpoint.
Compare the resolved info bytes and identities, then use a new peer process
and profile to check the downloaded payload. Each trial must finish within
its deadline and obtain a zero exit status from qBittorrent after a
cooperative shutdown. Record outcomes separately for v1, v2 and hybrid.
