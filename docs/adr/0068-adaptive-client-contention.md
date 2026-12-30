# 0068. Attribute adaptive contention to independent receivers

Run four qBittorrent-nox 5.1.4 processes and one Transmission CLI 4.1.1 process against a single bounded adaptive TCP listener. Each client gets a fresh profile, a unique public v1 torrent identity and an exclusive destination. Only Transmission receives a tracker referral. qBittorrent receives the same seed endpoint through its local WebUI. All five jobs compete for the daemon-wide four permits.

Run only as PID 1 in the existing disposable loopback-only Linux namespace. Reuse the controlled tracker and the base handshake probe. Observe the globally sampled permits, concurrent payload writes to both client implementations and payload progress across five distinct torrents before the daemon could have delivered even one full copy. Compare every result to the synthetic source and independently recheck all five torrents. Bound the rate, duration and disk use. Abort and reap remaining children on error.
