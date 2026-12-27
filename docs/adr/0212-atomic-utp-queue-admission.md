# 0212. Atomic uTP queue admission

`bt queue ROOT add-utp TORRENT_OR_MAGNET PEERS` queues a public torrent
for uTP download. The operator supplies one to eight distinct numeric
unicast peers on unprivileged ports. Loopback is supported. The saved
queue filter applies at admission and the daemon filters again before
dialing. Magnet metadata resolution uses the explicit peers over uTP.
Magnet hints and embedded tracker URLs grant no peer authority.
For a hybrid resolved through a v2-only magnet, save the v2 swarm choice
in the same record so the payload handshake keeps that identity.

Stage the job with uTP in its initial record and publish it using the
existing command lock and atomic directory rename. Reject live duplicates.
An eligible removed public job resumes with its approved peers and uTP
in one atomic command revision, using the existing payload reuse checks.
The route has no TCP fallback, proxy, tracker, discovery or peer exchange.

The queue uses its existing BEP 29 download workers, one UDP endpoint per
peer, and existing host capabilities. Incoming sharing uses its separate
listener and two uTP slots when enabled.
