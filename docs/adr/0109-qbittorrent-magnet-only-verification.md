# 109. Verify offline migration with a magnet-only qBittorrent entry

Add an opt-in scenario to the real-client migration verifier. Use the same
Linux namespace, separate disposable profiles and five valid torrents as the
full-data trial. Add one fixed BEP 9 v1 exact topic with no metadata fixture,
trackers, peer hints or discovery. Give it a dedicated save directory with
a synthetic sentinel. Confirm that the client is waiting for metadata before
requesting clean shutdown and copying its backup byte for byte.

SQLite must report one rejected row on each import and exit with status 1
while processing all five valid rows. Legacy must save a resume record without
a matching torrent file. The legacy import scans torrent files and therefore
skips the resume-only entry. Verify that both imports leave only the five
expected paused jobs with explicit loopback peers, preserve the backups and
source payloads, and leave queue contents intact on repeat. Compare loopback
interface counters across each offline import before any transfer is started.
The namespace blocks external traffic. The counters measure packets on
loopback and do not trace attempted socket calls.
