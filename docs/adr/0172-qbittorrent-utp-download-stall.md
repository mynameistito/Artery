# 0172. Exercise explicit uTP download recovery against qBittorrent

Run the opt-in experiment in the existing PID 1, loopback-only Linux
namespace, with private process profiles and the synthetic v1 benchmark
fixture. Start qBittorrent-nox 5.1.4 with libtorrent 2.0.12 and require
the Web API to confirm uTP-only seeding. Run one explicit `bt utp-get`
against an IPv4 UDP relay. Use the existing namespace preflight before
creating the fixture or starting either peer.

The relay uses BEP 29 connection IDs and sequence numbers to observe
a cumulatively acknowledged wide seed DATA datagram before piece one.
Reassemble the downloader's stream in sequence order within a 32-packet
window and a bounded frame buffer. Check the original first Request for
piece zero at offset zero. The request for piece one at offset zero shows that Artery has
verified and synced piece zero. Forward the request, then discard
subsequent seed DATA on the original connection. Record the first
missing sequence and require a retransmission with identical stream
bytes. Control packets are forwarded without modification.

Require a fresh SYN with disjoint connection IDs and piece one at
offset zero as its first decoded Request. Check Artery's outbound DATA ceiling
on the replacement. The pinned libtorrent sender manages its own MTU,
so its replacement DATA may exceed Artery's base ceiling. Forward the
replacement unchanged. Require the same downloader process to exit
successfully, compare the downloaded bytes and run `bt recheck`.

The relay exercises persistent DATA loss in userspace. An absent wide
datagram, missing matching retransmission, peer RESET before replacement,
or failed replacement leaves the experiment without recovery evidence.
The harness reports the observed stage and does not inject a qualifying
packet. The [recorded IPv4 trial](../protocol/utp-flow.md#persistent-loss-with-an-independent-utp-seed)
includes both first Requests, the retransmission and both file checks.

After wiring the performance dispatcher, run its binary as PID 1 in
the prepared namespace:

```sh
/absolute/performance utp-stall /absolute/bt /absolute/qbittorrent-nox
```
