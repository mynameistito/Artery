# Persistent DHT protocol

Artery's persistent UDP listener is an opt-in loopback service for controlled testing. It supports BEP 5 `ping`, `find_node`, `get_peers` and `announce_peer`. IPv6 uses the BEP 32 `nodes6` field and 18-byte compact peer addresses. External lookup requires an explicit public source address for BEP 42 identity generation and checks external responder and referral IDs against their addresses. The existing `bt dht` command remains available.

The listener admits only same-family loopback traffic and returns at most one datagram no larger than the request. Artery pads loopback find and lookup queries to make room for compact contacts. Incoming queries can refresh previously verified contacts. New contacts enter the routing table only after matching a solicited response by address, transaction and known identity. The node never starts a query in response to an unsolicited packet.

For `find_node` and `get_peers`, a BEP 32 `want` list can request IPv4 contacts with `n4`, IPv6 contacts with `n6`, or both. A requested family with no eligible contacts receives an empty compact string. The sender’s address family determines which peer values it receives. The listener reserves room for the requested fields and limits the entire response to the smaller of 1,024 bytes and the query size.

Without `want`, a tight `get_peers` reply can omit the implicit empty node field if doing so fits one live same-family peer with the full token. A 104-byte unpadded IPv6 request can receive this reply. See [ADR 0111](../adr/0111-fit-unpadded-dht-peer-replies.md).

Peer publication uses 16-byte HMAC-SHA-256 tags bound to the source IP and torrent hash. The current and previous five-minute epochs are accepted. Each process starts with a fresh random key. Announcements expire after 30 minutes. Keep private torrents out of discovery and publication. The CLI refuses torrents marked private before contacting nodes or opening transfer endpoints.

Each routing bucket holds eight contacts. Full buckets containing the local ID can be split up to 32 buckets, and contacts with two missed queries can be replaced. The node refreshes stale buckets using random targets in their ranges. Only verified contacts heard from in the last 15 minutes are returned. Each ordinary lookup makes at most 12 queries with a two-second deadline each and considers up to 64 addresses. An announcement then contacts up to four nodes that returned tokens. The server accepts datagrams up to 1,200 bytes and keeps at most eight peer entries per hash and 256 entries overall. Invalid requests are dropped.

The atomically replaced snapshot holds the node identity, bind endpoint and up to 64 routing contacts. Keep it and its lock file in a private directory. Reuse the same bind endpoint on restart. Saved endpoints are candidates until they respond again. Peer announcements and token keys are process-local.

## Serve both loopback families

```text
bt dht-node-dual private-state 51491 [::1]:51491 51490 [::1]:51490
```

Create a private state directory first. The service uses fixed `ipv4.snapshot` and `ipv6.snapshot` leaves and a lock for each. The command accepts one IPv4 loopback bind and one IPv6 loopback bind. The port numbers may be equal. Omit both bootstrap operands to use the snapshots alone, or use `-` for either unused bootstrap. A bootstrap must use its bind's family and a different endpoint. The command rejects the single-address `--interface` prefix.

For example, `bt dht-node-dual private-state 51491 [::1]:51491 51490 -` starts with only an IPv4 seed. While the IPv6 table lacks fresh routes, IPv4 maintenance find requests ask for both families. An explicitly requested opposite-family field can supply up to eight contacts from a matched reply. Eligible loopback referrals share the destination family's existing maintenance budget. The listener verifies each candidate on its own socket before advertising or saving it. Once both tables have fresh routes, maintenance requests use their own family by default.

The dual listener maintains independent routing tables, node IDs, snapshot locks, token keys and peer announcements. Either socket can return verified contacts from both tables when requested. Under a tight byte budget it alternates between the closest contacts from each requested family, starting with the receiving family. With no `want`, a dual listener uses the receiving family for contacts and applies the same tight `get_peers` exception. Stopping the process releases both binds and snapshot locks.

The `interop dht-dual BT NEW_DIRECTORY` fixture starts independent Artery processes on both loopback families, checks compact contacts, restarts the dual node without bootstraps, and verifies a payload transfer over each family. It also holds an IPv6 verification reply to check that a joiner configured with just an IPv4 seed reports an empty IPv6 table until verification succeeds. The fixture then checks a byte-identical transfer through the joiner's IPv6 socket. Run it in a loopback-only Linux network namespace with a private temporary directory.

On Windows 11 x64 build 26300 with Blood 0.0.22, the snapshot restart scenario recovered both identities and routes. Its original IPv4 and IPv6 transfers passed `bt recheck` and a direct comparison of all 180,003 bytes against the source.

## Loopback transfer

Run these commands from a private test directory with `bt` on the path and a synthetic `payload.bin`. Start each long-running command in its own terminal.

```text
bt create payload.bin sample.torrent
bt dht-node storage.snapshot 51490
bt dht-node entry.snapshot 51491 51490
bt dht-test 51491
bt dht-seed sample.torrent payload.bin 51492 51490
bt dht-fetch sample.torrent copy.bin 51491
bt recheck sample.torrent copy.bin
```

Stop the entry process and start `bt dht-node entry.snapshot 51491` to exercise saved routing. Verify `dht-test` prints the same identity. Start another seed and fetch to a new output file to verify that the restarted entry node can still refer the receiver to the storage node. For IPv6, replace each bare port with `[::1]:PORT`. The seed verifies the image, publishes its listening address and serves one TCP peer. If a seed is already listening, use `bt dht-announce TORRENT PEER_ENDPOINT BOOTSTRAP`.

The Windows x64 verification used Artery peers built from this change with Blood 0.0.22. On both loopback families, independent processes transferred 350,000 bytes across two clean TCP peer sessions. `fc.exe /b` matched the original in both runs. The entry node kept its identity and recovered the route to the storage node after restart without a bootstrap argument. The legacy `bt dht` command also fetched a byte-identical copy through the restarted IPv4 entry node.

The lookup clients also accept BEP 32 responses with both IPv4 and IPv6 compact peer addresses. They select peers from the lookup family and reject a response containing a malformed address length. The two-hop `interop dht` fixture returned a mixed list to separate `bt dht` and `bt dht-fetch` processes on Windows 11 x64 with Blood 0.0.22. Both downloaded the same 350,013-byte synthetic file over IPv4 loopback, passed `bt recheck` and matched the source byte for byte.

## Persistent queue jobs

Use this mode when payload peers can change between attempts. Choose a trusted loopback node and a public torrent. To try it with separate processes, create the torrent, run `bt dht-node storage.snapshot 51490` and start `bt dht-seed sample.torrent payload.bin 51492 51490` as above. In another terminal run the following commands.

```text
bt queue jobs init
bt queue jobs add-dht sample.torrent 51490
arteryd queue jobs
```

Use `bt queue jobs list` to inspect progress and `bt queue jobs stop` for cooperative shutdown. For IPv6 use `[::1]:PORT` consistently. To download over uTP, run a uTP seed and `bt dht-announce sample.torrent 51492 51490`, then set `bt queue jobs transport ID utp` before starting the daemon.

`bt add-dht SOURCE BOOTSTRAP --queue ABSOLUTE_PATH --json` supports the same route. A local torrent file can be admitted offline. A magnet needs TCP metadata resolution at admission. Supply a seed that stays available or announce another for the payload. The job stores the checked metadata and the bootstrap. For a one-time peer snapshot instead use [`add MAGNET --dht BOOTSTRAP`](magnet-discovery.md).

Each attempt checks the image and selection first. An incomplete download asks for peers using the v1 hash for v1 and hybrid torrents and the first 20 bytes of the v2 digest for v2-only torrents. The lookup uses the queue's IP filter, checks for stop or a changed job revision at most 100 ms apart while polling, and has an eight-second overall budget. A miss follows the normal retry schedule. By default the job only looks up peers and never contacts metadata-supplied trackers. A separately authorized sharing listener can serve public jobs.

The `interop routed-magnet` fixture starts the runner against a silent node and requests shutdown during the wait. It then interrupts a live TCP download, replaces both the node and the seed, and restarts the runner. On Windows 11 x64 and Ubuntu x64 under WSL2 with Blood 0.0.22, the IPv4 TCP and IPv6 uTP cases each recovered 262,144 verified bytes of an 870,015-byte hybrid payload. The new seed sent 607,871 bytes. Direct byte comparison and `bt recheck` passed.

On Windows 11 x64 and isolated Ubuntu x64 under WSL2 the fixture also queried each entry node for both contact families and then for the opposite family alone. It verified the compact contact's port against the actual storage node, the empty opposite-family field, and the response size before continuing each transfer.

## Publish completed queue seeds

Run the daemon with a TCP sharing bind and explicitly select the same node used by the job's saved `add-dht` route.

```text
arteryd queue jobs 1 51492 --dht-seeds 51490
bt dht-fetch sample.torrent copy.bin 51490
```

Use `127.0.0.1` or `::1` for both endpoints with unprivileged ports. The UDP node and TCP listener can use the same port number. The option requires a TCP job and a matching loopback sharing listener. Interface pinning, dedicated private seeding and `--utp-seeds` are incompatible. The queue filter applies. The daemon verifies the complete image and remaining upload allowance before asking the specified node for a token. It refuses private jobs and known private aliases. The daemon sends at most two requests per attempt to the selected node, with the queue DHT deadlines, and ignores referrals.

One worker reserves eight slots for the lowest IDs among complete jobs with matching routes that the listener can serve. With [adaptive choking](adaptive-choking.md), hybrid torrents use their v1 identity and pure v2 jobs take no slot. Failed attempts keep their slots and retry after 30 seconds. A ninth job waits until a lower ID leaves that set, for example after pause or removal.

The worker refreshes a successful publication every five minutes. Pausing or removing a job, exhausting its upload allowance or stopping the daemon ends refresh. A cooperative stop can race with one send that already passed its final check. The worker sends no further requests once it observes the stop. Artery's node can still return the stale endpoint for up to 30 minutes after the last announcement. A paused or removed job refuses uploads on the sharing listener. Restarting without a sharing bind closes the listener. A separately authorized sharing bind can still serve eligible public jobs. Restarting with the publication option verifies the image again.

The `interop queue-dht-seeds BT DAEMON NEW_DIRECTORY` fixture uses independent loopback node, daemon and fetch processes. The original ordinary-listener run on Windows 11 x64 build 26300 with Blood 0.0.22 transferred two byte-identical 180,003-byte IPv4 images. The fixture checked read-only defaults, pause while the entry was still visible, restart with sharing disabled and a cold opt-in restart. It also paused the job between `get_peers` and the token reply and observed no `announce_peer` before the daemon exited. A separate IPv6 loopback run used the same UDP and TCP port number, transferred the image in one clean peer session and shut down cooperatively. `fc.exe /b` matched all three copies.

The mixed queue run on Ubuntu 26.04.1 x86-64 under WSL2 used Blood 0.0.22 and a fresh loopback-only namespace. The ordinary listener served a 70,007-byte pure v2 torrent and a 180,003-byte hybrid. A cold adaptive restart with a fresh node published and served only the hybrid. All three downloads passed `bt recheck` and independent `cmp` comparisons. A separate queue test put nine pure v2 IDs ahead of one hybrid and observed only the hybrid's v1 lookup in adaptive mode.

## Scope

The persistent listener, probe and announcement commands accept only `127.0.0.1` and `::1`. `bt dht-fetch TORRENT NEW_IMAGE BOOTSTRAP OWN_PUBLIC_IP` explicitly enables external read-only discovery with numeric endpoints. It reveals the torrent hash to queried nodes. Public swarm interoperability is unverified. Automatic bootstrap, torrent `nodes` import and peer-protocol `PORT` exchange remain open.
