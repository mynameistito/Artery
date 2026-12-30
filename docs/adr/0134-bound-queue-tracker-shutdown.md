# 0134. Bound tracker traffic during queue shutdown

A silent tracker can keep a daemon alive past its five-second exit test even after outgoing TCP peers have stopped. The queue used separate waits for [BEP 15](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0015.rst) connect and announce, and a new timeout for each acknowledged registration at shutdown.

Pass a monotonic deadline through queue tracker requests. A regular or started request has at most five seconds overall and must observe a stop or superseding job revision while waiting. Limit a completed round to two seconds and recheck before handing off a verified download. Standalone CLI exchanges keep their existing retry policy. A cancelled request that never received an acknowledgement cannot establish a local registration.

Give stopped events two seconds in aggregate. Share the cutoff across lanes and pending handoffs on daemon shutdown. A pause or job replacement has its own local budget. Divide remaining time between outstanding registrations. Retain each registration's URL, identity and final accounting, count only received acknowledgements and never start another request after expiry. These are best-effort [BEP 3 events](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0003.rst). Keep the existing [BEP 27](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0027.rst) approval boundary. Withdraw private admission before cleanup and preserve in-flight upload accounting.

Exercise numeric loopback trackers with controlled silence and independent processes. Blood 0.0.22 can cancel a socket wait. Its synchronous system resolver does not expose a cancellable deadline, and HTTPS trust-store loading can block before a fetch. Timing results for numeric loopback endpoints give no hard upper bound for hostname resolution, system services or disk stalls.

## Completion during shutdown

A receiver may have rechecked and synced every piece before a tracker
sees its stopped event. A queue stop can arrive while the final reply
is in flight. Preserve the verified completion if both the open file
and the named payload still match the checked stamp and the job command
has not changed. The tracker reply alone never authorizes completion.
A newer pause or removal takes precedence. Avoid a second hash pass or
new network work on this shutdown path.

The private queue fixture holds the stopped reply while it requests
daemon shutdown. It checks the settled file, saved phase and terminal
announces after exit and repeats with a superseding pause.
The scheduler checks the command again under the command lock when
publishing the final status. If another writer holds that lock for
100 ms, let the next startup recover the interrupted job. Retain the
verified piece view for public jobs. The HTTP queue fixture checks
that automatic export waits for restart and verifies the result.

Also check for interruption on entry to the exporter and immediately
before creating its staging directory. A stop or newer command observed
there leaves any previous receipt intact. An export already staging
keeps the existing interruption and recovery rules. A silent stopped
request consumes the remaining tracker budget and earns no acknowledgement.
