# Local interoperability

## Queue recovery and sharing

On Windows, three synthetic jobs of 800,007 to 800,009 bytes shared two download slots with a 524,288 B/s aggregate cap. One peer started late. Its job switched to retrying, the other two made progress and all three outputs matched their sources.

The Linux workflow starts a two-slot queue before its peer comes online, waits for retrying, brings up the seed and retrieves a 700,013-byte hybrid image from the queue's loopback listener. It compares bytes, checks the persisted upload count and requires exit 3 with no output data on a second download at ratio 1.0. The commands passed locally under WSL2. Windows also passed a separate live upload, pause and forced restart exercise. These runs used independent Artery processes. Cross-client PEX and local discovery remain unverified.

At `36ddee0` on Windows 11 x64 and Debian 13 x64, `queue-sharing` served two simultaneous uTP copies alongside a TCP copy from a single capped daemon. A later IPv6 uTP magnet transfer used the same payload. Each of the four 710,019-byte copies matched the source and SHA-256 `f9b42810a927101d3c8d9067da54a1a37bd3d67473eab995c92667e500db2816`. The process test checked ratio enforcement across restart and shutdown with an unfinished handshake. The separate TCP-only sample at `311dc6a` required three peers each reporting positive bytes and rate in the same sample.

## External clients

For persistent daemon uploads run the [isolated queue seeding harness](../benchmarks/README.md#independent-queue-seeding). On Ubuntu 26.04 x64 under WSL2, qBittorrent-nox 5.1.4 received v1, hybrid and v2 over uTP and Transmission CLI 4.1.1 received v1. The four copies each matched 1,680,021 source bytes with SHA-256 `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`. qBittorrent's v2 transfer accounted for 1,687,552 wire payload bytes including final padding.

Tested on Windows 11 Pro x64. The deterministic 700,013-byte fixture was filled by PowerShell 7.6.11 using System.Random with seed 42 and NextBytes on a byte array. It has SHA-256 `b90b26ff2e03502747cd829037250f934dbc23a154c1fc5a6ee5156c459ba440`. The generated torrent has BTIH `04fae74002612ec2660025844e49f7821565829a` and three pieces.

1. Generate the fixture as payload.bin in a new test directory and run the README create command.
2. Start a separate qBittorrent 5.3.0 profile. Disable DHT, LSD, PeX and port forwarding. Set the interface address to 127.0.0.1 and the peer port to 51379. Load sample.torrent with its save path set to the test directory. Confirm the loopback listener and completed recheck in the log. qBittorrent can still contact its own update or geolocation services.
3. Run `bt get sample.torrent qget.bin 51379`. Compare every byte against payload.bin and stop the isolated process. Both direct comparison and SHA-256 matched. Repeat with create-v2 and create-hybrid. All three downloads matched. A pure v2 magnet also resolved from qBittorrent and transferred correctly.
4. Repeat with separate Artery seed and get processes. Truncate a separate copy to 300,000 bytes and use it as the resume input. One verified piece was reused. Both complete outputs matched the original hash.
5. Run the README daemon with the same input and two successive get processes using distinct filenames. Both matched by byte comparison. The stop command drained the service with exit code 0.

## Private transfers with independent clients

The expanded [live handoff trials](compatibility/private-handoff.md) passed for v1, v2 and hybrid on the [isolated Debian guest](compatibility/ssh-gift.md). In each case the original qBittorrent-nox 5.1.4 seed stopped before a fresh receiver joined. Artery kept its tracker identity while completing the download and serving the second copy. All six files matched the 1,680,021-byte source and passed independent rechecks. The earlier v1-only run at `3bd5895` also passed twelve additional private cases with qBittorrent and Transmission CLI 4.1.1.

On Ubuntu 26.04.1 x86-64 under WSL2, the [private tracker harness](../benchmarks/README.md#private-tracker-transfers) transferred 1,680,021 bytes per case with qBittorrent-nox 5.1.4 (libtorrent 2.0.12) for v1, hybrid and v2, and Transmission CLI 4.1.1 (56442e2929) for v1. Each client seeded a private job through normal daemon intake, then downloaded from the dedicated daemon after a cold restart and from the standalone `bt tracked-seed-private` command in a separate trial. The tests used the approved UDP tracker in a loopback-only namespace with disposable profiles.

Each receiver matched the original byte for byte and passed a separate `bt recheck`. All twelve SHA-256 results were `531aa964c83e08c4b64c288c4395526899c354fcc390e8a3a9d9d62fa4d2a452`. Each daemon upload ended with an acknowledged stopped event and equal durable and tracker upload counters. The pure v2 uploads sent 1,687,552 bytes including padding. This matrix exercises cold daemon registration with independent clients. The [tracked queue fixture](protocol/private-queue.md#loopback-fixture) exercises registration handoff with the Artery CLI.

Early Transmission trials stalled when the legacy uTP setting left uTP first in the transport list. One later trial saw no referral after an initial stop. A trace showed that the client issued an independent scrape during startup. The harness now uses an explicit TCP preference, handles that scrape and checks the receiver's completion event. The fixture does not establish public tracker, HTTPS or third-party tracker service compatibility.

## Independent peers and trackers

Build interop.main. Use unused ports, a private directory and one fresh seed per run. The fixture exits after answering one announce.

- Start `bt seed sample.torrent payload.bin 51498` and `interop sample.torrent local.torrent 51499 51498` in separate consoles. Run `bt tracked sample.torrent udp.bin udp://127.0.0.1:51499/announce`. The fixture writes local.torrent with the same info and a local announce URL.
- Repeat with `interop http sample.torrent 51499 51498` and `bt tracked sample.torrent http.bin http://127.0.0.1:51499/announce`. Both outputs matched.
- For the reverse test, add local.torrent to an isolated empty qBittorrent download directory while the UDP fixture and Artery seed are running. Both v1 and v2 completed with matching content. A reset after sending all payload bytes was observed. Check the receiving file independently.
- On Ubuntu 26.04 WSL2, create a new payload.bin of 700,013 random bytes and its v1 torrent. Use a fresh Transmission 4.1.1 configuration with IPv4/IPv6 loopback binds and DHT, PEX, LPD and port mapping disabled. Run `transmission-cli -g CFG -p 53171 -M -et -w DIR demo.torrent` with DIR containing payload.bin. After verification, `bt get demo.torrent output 53171` passed cmp. Matching SHA-256 was 16136ffbb4b322611b4378e895291af26e7dfc8ce25d4a2a10204967300e7a94. An initial test with a differently named source failed because Transmission could not locate the seed.

- Exercise tier fallback using a torrent with one unavailable local HTTP tracker followed by the HTTP fixture in the next tier. Pass both exact URLs to `bt tiers`. The second tier yielded the seed and the data matched.
- Start `interop webseed sample.torrent payload.bin 51506` and run `bt webseed sample.torrent web.bin http://127.0.0.1:51506/data`. Three 206 responses produced a byte-identical file. The fixture requires single-file v1 metadata.
- With Fast negotiated, qBittorrent sent the extension handshake before announcing availability. The original strict ordering failed. After accommodating that order the reverse download matched byte-for-byte. A regression test also exercises choked request rejection and subsequent unchoke.

- For two-hop DHT discovery, start `bt seed sample.torrent payload.bin 51498` and `interop dht sample.torrent 51499 51498`. Run `bt dht sample.torrent dht.bin 51499` and compare the bytes. The first node refers the client to a second node on an ephemeral port. The second supplies the peer. The fixture validates read-only mode, identity prefix and info hash.
- [DHT transfers with qBittorrent](compatibility/dht-external.md) cover both directions. The receiver trial distinguishes a DHT reply from a full verified download.

## Migration and IPv6

- On Windows, isolated qBittorrent 5.3.0 bencoded backups for v1, v2 and hybrid jobs imported paused. Each separate image adoption verified 700,013 bytes. SHA-256 matched the corresponding source, repeat imports skipped the job and the source backup hashes remained unchanged. The two BEP 52 backups omitted piece layers and provided leaf hashes in resume data.
- A separate v2 tree created by Artery and seeded by qBittorrent 5.3.0 had a 19,031-byte file, an empty file and a nested 601,003-byte UTF-8 file. All extracted files matched. The 863,147-byte image includes alignment gaps. Verified payload is 620,034 bytes. This case revealed a queue progress mismatch that could prevent sharing after completion.
- With independent Windows processes, `interop sample.torrent local.torrent 51499 51498 udp6` served a connect and announce on IPv6 loopback. A seed on `[::1]:51498` and a tracked download via `udp://[::1]:51499/announce` transferred 700,013 matching bytes.
- A watch process observed a new arrival, the daemon retrieved the same synthetic payload and both exited with status zero after queue stop.
- In an isolated Windows queue, terminating image adoption after 3,145,728 bytes left the published payload empty. Retrying copied all 129 pieces and reproduced the 33,554,439-byte source. A separate regression test simulates loss of status after the final rename.

## Piece queries during a transfer

Run `interop management BT ARTERYD MANAGEMENT NEW_DIRECTORY` with absolute executable paths. The test starts a separate TCP seeder and an authenticated, read-only compatibility listener. It independently computes the five expected SHA-1 values from a synthetic 1,048,595-byte file. During the paced transfer it requires a verified piece, an outstanding piece and exactly one source per piece. On completion it requires five verified pieces, no live availability report, byte equality and a separate `bt recheck`. These checks passed on Windows 11 x86-64 and Ubuntu 26.04 x86-64 under WSL2 using Blood 0.0.22.

## Recovery and storage

- A 4,200,103-byte v1 image transferred with two local seeders, IPv6 loopback and an unavailable endpoint in separate trials. Corrupting a middle piece allowed 16 of 17 pieces to be reused.
- A three-file v1 tree with an empty file and nested UTF-8 path transferred via magnet and extracted byte-for-byte. Selecting only its first 19,031-byte file fetched one 262,144-byte piece out of three. Export matched the original.
- With a 33,554,439-byte payload, terminate the test daemon when the payload image reaches 4,194,304 bytes. Restart the seeder on the same port and restart the queue. The saved status lagged at 2,621,440 bytes in the repeat run. After rehashing the image, only 29,360,135 bytes were sent after restart, and the output matched.
- `interop large-file NEW_FILE` verifies distinct writes across the 4 GiB boundary. Allow space for 4,294,967,301 bytes. It leaves the test image for inspection.

Run `blood test --timeout 30` for in-process checks. The [verification workflow](../.github/workflows/verify.yml) includes independent Windows and Linux binaries, approved tracker attempts, TCP and uTP transfers, private queue isolation, search, SOCKS5 and recovery. Real client experiments run separately in isolated network namespaces. Public trackers and swarms remain unverified.
