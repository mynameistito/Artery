# 0024. Operator-approved private queue downloads

Apply [BEP 27](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0027.rst) to explicit private v1 and hybrid metainfo intake. Require one exact operator-approved URL in the effective embedded tiers. qBittorrent clears peers when replacing private trackers, and libtorrent suppresses private peer exchange, metadata exchange and discovery. This queue binds each private job to one tracker for its lifetime and only connects to TCP peers returned by that tracker.

Commit the approval in the typed job record and keep only that announce URL in the persisted metainfo, preserving the original `info` bytes and piece layers. Require both records and the directory identifier to agree before starting a session. Legacy job records default to public mode. Direct peers, proxies, uTP and public tracker approvals cannot coexist with private approval. Approval edits require a new explicit intake in a different job directory.

Reuse bounded discovery and terminal announces. A private attempt advertises a reserved loopback port with no accepting worker and keeps its peer ID, key and port for the duration of the attempt. Verified completion sends `completed`; a drained attempt sends best-effort `stopped` after an acknowledged `started`. Automatic retries use a new session, and process death can prevent a terminal announce.

Keep private payloads and metadata out of the queue sharing listener. Local queue commands can inspect status and announce counts. Keep private rows out of desktop and management listings, peer sampling, exported settings and job event logs. The queue directory remains the operator's trusted control plane.
