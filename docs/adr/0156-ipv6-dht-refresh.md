# Exercise queue publication after an IPv6 DHT snapshot restart

Use the ordinary IPv6 DHT node and queue daemon in the existing loopback-only
Linux network and PID namespace. Seed one synthetic public v1 job continuously
with only the configured DHT route. The node's snapshot contains its endpoint
and identity with an empty contact table. Restart the node at the same endpoint
from that exact file with no bootstrap argument. The fixture covers identity
restore and repopulation of the volatile peer store. It does not exercise
restoration of nonempty routing contacts.

Issue read-only BEP 5/BEP 32 lookups for the fixture hash. Require a matched
source, transaction, identity and token before interpreting a reply. Require
the exact compact IPv6 TCP endpoint before the restart, a valid empty reply
after it and a fresh exact endpoint at the real five-minute publication
boundary. Run the same publisher throughout and leave the job revision alone.
Report the last empty and first populated observation as a bracket.

Only after the refresh, start a fresh qBittorrent-nox 5.1.4 profile with
the restarted node as its sole bootstrap. Reuse the IPv6 receiver's DHT
readiness and IPC admission checks. Disable tracker additions, LSD and PEX,
and submit the public metainfo without embedded discovery hints. Require
byte equality and an independent Artery piece recheck.

## Run on the isolated guest

Use the pinned packages and resolver isolation from the
[guest setup](../compatibility/ssh-gift.md). Build the three exercised entry
points serially into a private directory. The shared dispatch shape accepts
absolute interop and Transmission paths, which this trial does not execute.

```sh
blood build bt.main --dev -o "$out/bt"
blood build daemon.main --dev -o "$out/arteryd"
blood build performance.main --dev -o "$out/performance"
timeout -k 8s 600s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" dht-refresh "$out/bt" "$out/arteryd" "$interop" "$qbit" "$transmission"
```

The publisher has a 30-second initial publication budget. Before terminating
and reaping the first node, check that both the publisher and node are still
live. The refresh must appear by 310 seconds after the initial positive lookup.
Require a refresh-side empty observation at least 297 seconds after the initial
publication's lower bound. Each publication is bracketed from the send time of
the last empty lookup to the receive time of the first positive lookup. The
initial lower bound can also use the publisher launch time. Output reports both
brackets relative to publisher launch and the resulting range of possible
intervals. Reject an interval disjoint from 298 to 310 seconds. The daemon sets
the next due time before the token exchange and polls once per second.
Allow two seconds of lead for that scheduling difference and ten seconds
of delay. Require the same window for the measured wire interval.
Receiver startup, IPC submission, admission, transfer,
recheck and daemon teardown have separate bounds. Children are aborted on
failure and the private temporary directory is removed after child cleanup.

For independent proof of qBittorrent's lookup and dial, start a passive
capture before the fixture in the same network namespace and outside its PID
namespace, as in the [earlier receiver trial](../compatibility/dht-external.md).
Use a 1,200-byte snapshot length, a 1,024-packet limit and this loopback filter.
Stop the capture with SIGINT after the trial.

```sh
tcpdump -p -i lo -nn -U -s 1200 -c 1024 -w "$trial/dht-refresh.pcap" \
  'ip6 and (udp port 49374 or udp port 49376 or (tcp port 49375 and ip6[53] & 2 != 0))'
```

Run `performance dht-capture FILE HASH NODE_ID` with the capture, printed
info hash and restored node ID. Match each successful `announce_peer`
with its own token exchange by source port and publisher ID, and its
acknowledgement by endpoint, transaction and node ID. The publisher can
choose a different ID on its next pass. Measure the interval between the
two acknowledged requests. The lookup brackets alone can include shorter
intervals.
Match the receiver's `get_peers` to the same fixture hash.
Match the reply by source, destination and transaction, and check for one
18-byte compact peer (`::1` followed by port `c0df`). Check for a subsequent
IPv6 TCP SYN to that port. The benchmark's read-only lookups independently
check the advertised peer, and the capture establishes what qBittorrent
itself received and dialed. Preserve the capture and benchmark output together.
