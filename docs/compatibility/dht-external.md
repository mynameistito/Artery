# DHT transfers with qBittorrent

The two directions use separate processes, isolated profiles and public
synthetic v1 metainfo without trackers, peer hints, web seeds or embedded
bootstrap nodes. Use a fresh network and PID namespace for each run,
with only loopback up and no external routes. Follow the [guest setup](ssh-gift.md)
for the tools, package checks and resolver isolation. Keep peer traffic
inside the namespace throughout each run.

```sh
blood build bt.main --dev -o "$out/bt"
blood build performance.main --dev -o "$out/performance"
```

Run one command per isolated namespace with absolute paths. Pass either
`ipv4` or `ipv6` as the last argument.

```sh
"$out/performance" dht-external "$out/bt" "$qbit" ipv4
"$out/performance" dht-receiver "$out/bt" "$qbit" ipv4
```

## qBittorrent as the peer store

At `43469ac`, the [BEP 5 peer store trial](../adr/0107-external-dht-storage.md)
used qBittorrent-nox 5.1.4 with libtorrent 2.0.12. An Artery seed
announced to that one node. A separate Artery process with no direct
peer list queried the same node, downloaded 8,388,621 bytes and verified
the image against the synthetic source.

| Loopback family | Verified bytes | Reported lookup and transfer time |
| --- | ---: | ---: |
| IPv4 | 8,388,621 | 61,872,440 ns |
| IPv6 | 8,388,621 | 56,180,018 ns |

The ssh.gift guest ran Debian 13 x86-64 on shared KVM hardware with
an AMD EPYC 9254, six online CPUs and 9,950 MiB RAM. Blood 0.0.22 used
compiler `22a8a91f` and store `97d9c993`. Each row is a single functional
trial. Neither measures a public DHT or a dedicated host.

## qBittorrent as the receiver

In the [reverse trial](../adr/0108-external-dht-receiver.md) the Artery
node listens on port 49374 and the Artery seed on port 49375. The
qBittorrent receiver uses port 49376. At `e383c6f` both families passed
Artery publication and receiver TCP readiness. Neither produced a payload
file within 60 seconds. A bound TCP port alone does not establish a
successful DHT lookup.

At `6f15399` the fixture [waited for the receiver's DHT socket](../adr/0112-dht-receiver-local-ipc.md)
and submitted the torrent through the same profile. Both receivers wrote
the expected resume record. The Artery node used the [bounded peer reply](../adr/0111-fit-unpadded-dht-peer-replies.md)
for queries with little spare room.

- **IPv6** transferred and compared all 8,388,621 bytes in 4,699,887,384 ns.
- **IPv4** timed out without a payload. The receiver sent two 104-byte
  UDP datagrams to the Artery node, which answered with 91 and 99 bytes.
  The loopback capture saw no TCP connection to the seed. Packet sizes
  do not establish which endpoints the client accepted.

These observations used qBittorrent-nox 5.1.4 and libtorrent 2.0.12 in
separate loopback-only namespaces on a shared Debian 13 guest with six
online CPUs and 9,950 MiB RAM. A timeout fails the combined run.

### IPv6 refresh after a node restart

The [restart trial](../adr/0156-ipv6-dht-refresh.md) kept a single public
queue publisher running while the IPv6 node restarted from an empty-contact
snapshot. On Debian 13 x86-64 (Linux 6.12.96, shared KVM, AMD EPYC 9254,
8 vCPUs, 11,966 MiB visible) the restored node kept identity
`b82927263047142a064d621e8dbec7d5a74573d4`. Its peer store was empty
1.267 seconds after publisher launch. Lookups bracketed the interval
between publications of `[::1]:49375` at 299.754794500 to 300.256167089
seconds for v1 hash `c55b30562edd3630497dbae1862c271a7330af2e`.

The Blood 0.0.22 capture checker measured **300.168932 seconds** between
acknowledged announce requests. It also matched the receiver's lookup,
compact peer reply and subsequent TCP SYN. The 77,230-byte capture had
376 packets and zero reported kernel drops. Its SHA-256 was
`2c17af16339150186460f795fb173fae18b585ab63cd3d31ce4a3977cbee249e`.
qBittorrent 5.1.4 with libtorrent 2.0.12 received all 8,388,621 bytes.
Both the byte comparison and a fresh Artery recheck passed. This covers
republication after a restart. The full 30-minute expiry interval exceeds
the lifetime of a single disposable guest.

### Receiving with two IPv4 peers on one address

At `b2b27c2`, the [disposable IPv4 profile](../adr/0117-ipv4-dht-receiver.md)
allowed multiple connections per IP. The IPv6 profile kept its default.
The receiver discovered the seed and saved an exact copy in all three
trials, each with a new network namespace and profile.

| Run | Loopback | Bytes compared | Reported receiver time |
| --- | --- | ---: | ---: |
| 1 | IPv4 | 8,388,621 | 5,445,926,959 ns |
| 2 | IPv6 | 8,388,621 | 5,656,139,714 ns |
| 3 | IPv4 | 8,388,621 | 5,386,296,973 ns |

The shared ssh.gift guest ran Debian 13 x86-64 on KVM with an AMD EPYC
9254, eight online CPUs and 9,950 MiB RAM. The receiver was
qBittorrent-nox 5.1.4 with libtorrent 2.0.12. The IPv4 results apply to
this setting. The reason earlier receivers did not connect remains
unconfirmed. These timings describe loopback trials only.

### IPv4 receiver with the default connection setting

The repository's pinned qBittorrent source defaults
`MultiConnectionsPerIp` to false and passes it to libtorrent. The pinned
libtorrent peer list uses address-only matching at that setting. Its
peer update code also protects an existing connectable port from a DHT
update until the existing candidate has failed enough times. That
distinction leaves the cause of the earlier seed-first, no-SYN capture
unconfirmed. The source revisions are in the [reference manifest](../UPSTREAM.md).

The [source-address decision](../adr/0135-ipv4-dht-default-profile.md)
records why a TCP relay on `127.0.0.2` alone cannot make the current
Artery node advertise a second IPv4 address. Source translation on the
UDP side would alter the endpoint Artery records for the receiver.

[ADR 0142](../adr/0142-distinct-dht-receiver.md) keeps the seed and node
on `127.0.0.1` and moves only the receiver to `127.0.0.2`. The interop
node accepts that specific source and port alongside the usual IPv4
loopback sources. It uses the sender reported by the socket for tokens
and peer records. The CLI and daemon keep their original address rules.

Run `blood build interop.main --dev -o "$out/interop"` alongside the
two binaries above. In the isolated namespace add `127.0.0.2/32` to
`lo`. Capture the following traffic on `lo` with a 1,200-byte snapshot
length and a 256-packet limit. Keep the capture process outside the
benchmark's PID namespace. Run the benchmark as an unprivileged PID 1
with a private procfs, profile and loopback-only network.

```sh
tcpdump -p -i lo -nn -U -s 1200 -c 256 -w - \
  'udp port 49374 or udp port 49376 or (tcp port 49375 and tcp[tcpflags] & tcp-syn != 0)' > "$trial/capture.pcap"
```

```sh
"$out/performance" dht-receiver "$out/bt" "$qbit" ipv4-default "$out/interop"
```

Stop the capture with SIGINT after the benchmark exits. Check the result
with `tcpdump -nn -X -r "$trial/capture.pcap"`. Match the target hash in
the seed's `announce_peer` and the receiver's `get_peers`. Check for
the advertised endpoint in `values` and a SYN from the receiver to it.
A successful IPC submission alone does not establish a transfer.

At `0227cf6` two new profiles left `MultiConnectionsPerIp` unset. Both
captures showed an announcement from `127.0.0.1` for port 49375, a
104-byte query from `127.0.0.2:49376` for the same hash and a compact
`7f000001c0df` peer. Both receivers initiated TCP to `127.0.0.1:49375`.
Each capture contained 28 packets with zero kernel drops.

| Receiver TCP source | Bytes compared | Submission to verified copy |
| --- | ---: | ---: |
| `127.0.0.2:59651` | 8,388,621 | 5,010,099,123 ns |
| `127.0.0.2:39967` | 8,388,621 | 5,138,449,475 ns |

The shared Debian 13 x64 KVM guest reported eight online CPUs, AMD EPYC
9254 and 9,950 MiB RAM. The client used qBittorrent-nox 5.1.4 and
libtorrent 2.0.12. An earlier invocation failed the PID 1 check before
sending any packets. Each successful run used its own network namespace.
These results cover isolated discovery and byte equality on loopback.
