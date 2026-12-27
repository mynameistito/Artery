# 0176. Sixteen independent adaptive TCP receivers

Set `ARTERY_ADAPTIVE_RECEIVERS=16` on the existing
`performance adaptive-eight BT DAEMON INTEROP QBIT TRANSMISSION`
invocation to exercise all [sixteen candidates](0145-adaptive-swarm-capacity.md).
The default still runs the [eight-receiver trial](0162-adaptive-eight-receivers.md).
Use the same Linux network, PID and mount namespace isolation with
loopback only, no external routes and disposable profiles. Use an 8 vCPU,
16 GB guest with at least 320 MiB of private temporary space. Sixteen
qBittorrent-nox 5.1.4 processes use WebUI ports 49380–49395 and peer ports
49400–49415. Each imports a distinct synthetic v1 torrent and receives it
from the native daemon over TCP.

Require one current-run sample of sixteen distinct interested jobs and
four matching grants below one payload in aggregate. Remember the twelve
waiting job revisions. Each must subsequently appear as a live TCP v1
sender with a matching grant and positive bytes on a lane that was occupied
in the full contention sample. Require at least one such handoff below
one payload and all sixteen writers below four payloads in aggregate.
Reject excess grants throughout the trial. The activity record retains
only eight historical writers, so use live samples for per-job evidence.

The rate ceiling is 1,048,576 bytes/s. Sixteen 8,388,621-byte copies require
just over 128 seconds at that rate. Allow 60 seconds for setup, 230 seconds
for transfer and 60 seconds for shutdown and verification. Use
`timeout -k 8 352` for a 360-second outer limit including grace. Every client must
exit cleanly. Compare each final file with the source and run a fresh
`bt recheck`. Require exact per-job agreement between uploaded and charged
bytes and exact agreement between the sum and the last live sample.
The stopped queue must report no active uploads.
