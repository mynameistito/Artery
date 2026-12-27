# uTP flow control

Artery uses the existing [BEP 29](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0029.rst) version 1 packets on the selected UDP endpoint. Receive credit covers unread and reordered bytes within the same 64 KiB budget. The receiver advertises freed space when draining a low window and responds to data with its current window and cumulative ACK.

When a write has no usable receive credit, Artery starts a timer using the current retransmission timeout. It sends one byte of pending data if nothing is outstanding, or retries the oldest blocked packet with its existing sequence number and payload. The one-byte probe enters the ordinary send queue and consumes one sequence number. A rejected probe leaves the receive sequence unchanged. Retries back off up to four seconds, within the existing ten-second write deadline and the queue's cancellation checks. Valid window updates resume normal sends within the available credit and congestion window.

Blood 0.0.22 exposes `EMSGSIZE` from UDP `send_to`. A synchronous size rejection of new data lowers the session's payload ceiling and retries before assigning the sequence number. Retransmissions retain the original stream bytes, as required by BEP 29. The bounds are 1,500 bytes per incoming datagram, 1,226 bytes per outgoing datagram, and 32 queued packets.

## IPv4 and IPv6 path-size discovery

Native Linux and Windows IPv4 and IPv6 transfer sessions begin with a 1,024-byte stream payload ceiling. With an empty send queue, enough application data, and sufficient window credit, the sender makes one attempt to send a 1,226-byte UDP datagram with fragmentation disabled. With the fixed IPv6 and UDP headers this is 1,274 bytes. The probe starts its extension chain with type 1 (SACK), a four-byte mask, and a link to the skippable type 255 padding extension. This ordering lets the tested libutp implementations accept the first extension. BEP 29 specifies sending SACK only after a gap in the receive sequence. When there is no gap, Artery's probe retains the type 1 header for compatibility and puts four zero bytes in the mask. It acknowledges no additional sequence numbers. A probe with a gap carries the current SACK mask. Ordinary packets include SACK only when the mask is nonzero.

The full UDP datagram counts against congestion credit, and its 1,024 stream bytes count against receive credit. Linux uses `IP_MTU_DISCOVER` with `IP_PMTUDISC_PROBE` for IPv4 and `IPV6_MTU_DISCOVER` with `IPV6_PMTUDISC_PROBE` for IPv6. Windows uses `IP_DONTFRAGMENT` and `IPV6_DONTFRAG`, respectively. Blood must identify the socket as native before changing the option. The caller grants exclusive use of the socket, including its options. If restoring the saved option fails, the session stops without sending a RESET or retrying. A shared listener stops serving on that socket. A caller of `utp_seed` or `utp_seed_filtered` that receives an I/O error with path `restore uTP socket` must close the borrowed socket without further use.

A valid cumulative ACK of a confirmed unfragmented send raises the session ceiling to 1,200 stream bytes only if it arrives strictly before the retransmission deadline. A synchronous rejection sends the original stream bytes immediately without padding. A missing ACK uses the ordinary retransmission timer to send those same bytes under the original sequence. Once fallback starts, an ACK cannot raise the ceiling. An unsupported socket option leaves the session at its base ceiling. Other platforms and the dedicated outgoing uTP magnet path use ordinary uTP without path probes. The discovery has one candidate per session. [IPv6 discovery boundary](../adr/0078-ipv6-utp-path.md)

After promotion, a timeout or size rejection when retrying a packet above 1,024 stream bytes lowers the ceiling for new data. The retry uses the same sequence and complete payload with source fragmentation temporarily permitted by the socket option when available. This preserves stream order even if the receiver already buffered the packet. The existing deadline still applies. Paths that discard fragments or cannot carry base datagrams can stall the write. [Recovery boundary](../adr/0069-utp-path-recovery.md)

When the advertised window is smaller than the oldest outstanding packet, the first timed persist attempt uses the ordinary retry path. If the next persist timer fires with the same sequence still outstanding, an oversized packet uses fragmentation recovery. Reopening the window resets this persist history.

### Reconnect after a path failure

A queue seed remembers an oversized retransmission that needed fragmentation fallback. For the next 120 seconds, a new connection from the same IP starts at 1,024 stream bytes and skips the padded probe, even if its UDP port changed. This affects at most 16 addresses per listener. Scope and family stay distinct. Expiry or listener shutdown restores the usual probe. [ADR 0124](../adr/0124-utp-reconnect-ceiling.md) describes the tradeoff for peers sharing an address.

Run `interop utp-reconnect BT DAEMON NEW_DIRECTORY` with absolute executable paths. An IPv4 loopback relay delivers the probe, drops promoted datagrams and waits for the same missing packet to be retried. It then reconnects from another port. Three Windows x64 trials and three isolated Linux x86-64 trials using Blood 0.0.22 verified all 700,013 bytes, with no probe or DATA payload above 1,024 bytes after reconnect. The earlier daemon at `a2375c7` sent a new padded probe and failed the test on Windows.

This trial drops whole UDP datagrams. It does not reproduce an IP router discarding selected fragments, or recover the lost data on the original connection.

## Loopback verification

Run `interop utp-flow BT NEW_DIRECTORY` with absolute paths. The relay tests a zero window, a lost persist probe and a 31-byte reopening. It then forwards the padded path probe on v1 and hybrid and checks that subsequent datagrams use the larger ceiling. For v2 it drops the padded probe, checks the smaller retransmission's bytes and sequence, and checks that the sender stays at base size. The fixture uses separate downloader and seeder processes, compares their files and runs `bt recheck` for each 700,013-byte transfer.

Set `ARTERY_UTP_IPV6=1` on native Linux or Windows to run the same relay and both peers on IPv6 loopback. Windows 11 at `4b0525c` and isolated Debian 13 at `795692f` passed all three IPv6 transfers and a separate v1 run with `ARTERY_UTP_PATH_SHRINK=persist`. The live MTU reduction below uses IPv4.

### Independent IPv6 magnet peer

Run the following once per format, substituting `v2` and `hybrid` for `v1` in
separate namespaces. Use absolute executable paths and a disposable Linux
x86-64 workspace.

```sh
timeout 180s unshare --user --map-root-user --mount --pid --fork --kill-child --mount-proc --net \
  /bin/sh -c '/usr/sbin/ip link set dev lo up && exec "$@"' sh \
  /absolute/bin/performance utp-metadata6 /absolute/bin/bt /absolute/bin/qbittorrent-nox v1
```

The fixture checks qBittorrent-nox 5.1.4 with libtorrent 2.0.12.0, the uTP-only
setting and ownership of the `[::1]:49371` UDP socket after seeding begins.
Its WebUI uses `127.0.0.1:49372`.
Each format runs separate metadata resolution and magnet transfer trials with
fresh profiles. Resolution compares the original info dictionary and torrent
identities. Transfer compares the entire 8,388,621-byte payload and runs
`bt recheck` against the original torrent. A successful CSV row starts with
`utp-metadata6` and follows clean shutdown of the seeder.
[Fixture boundary](../adr/0103-ipv6-utp-magnets.md)

All six trials passed on 26 December 2026 UTC at `51e9568` on an isolated
Debian 13 x86-64 guest with Blood 0.0.22. Each run checked the [configured
interface](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/appcontroller.cpp#L350-L355)
in `current_network_interface`, the address in `current_interface_address`
and the UDP inode in the launched process. An earlier preflight used
`current_interface_name`, which may be empty even when the device ID is
`lo`. It stopped all three formats before contacting the peer.

| Magnet | Verified info bytes | Verified payload bytes |
| --- | ---: | ---: |
| v1 | 734 | 8,388,621 |
| v2 | 162 | 8,388,621 |
| Hybrid | 851 | 8,388,621 |

The clients used IPv6 for peer traffic and IPv4 for local management.
This run used the default loopback MTU. It does not establish behavior on
a routed path or during MTU changes.

### Path-size recovery

With `ARTERY_UTP_PATH_SHRINK=1` on native Linux or Windows, the v1 relay drops the first larger packet after promotion and withholds gap ACKs until the timer retry arrives. It verifies that retries of outstanding oversized sequences preserve their bytes and that newly assigned sequences stay at base size. This simulates packet loss after promotion.

Set `ARTERY_UTP_PATH_SHRINK=persist` for a v1-only run that advertises 31 bytes of credit after dropping the first oversized packet. The relay also drops its first byte-identical retry. It requires the next retry to carry the same sequence and complete payload, then passes the receiver's actual window only after an ACK covers the recovered sequence. The relay gives recovery and reopening eight seconds from the initial drop. The fixture still compares the completed image and runs `bt recheck`.

These wire assertions verify recovery while the relay advertises reduced credit. Both sender timers can emit the same two retries within the fixture's deadline. Timing and the absence of fresh DATA during that interval cannot establish which timer ran, since either congestion or receive credit can limit fresh sends.

### Native Linux MTU reduction

Prepare absolute paths to the Linux `bt` and `interop` binaries and a new output directory under a disposable workspace. From an unprivileged account, start a private namespace with `unshare --user --map-root-user --mount --pid --fork --kill-child --mount-proc --net bash`. Inside that shell, verify that both `$$` and the first field in `/proc/self/stat` are 1 by reading the latter with the Bash builtin `read`. Confirm that `ip -o link show` lists only `lo` and that both IPv4 and IPv6 main routing tables are empty. Stop if any guard fails. Bring up only loopback at MTU 65,536.

Start a loopback packet capture with `tcpdump -i lo -n -s 0 -U -w /absolute/scratch/shrink.pcap ip`. In the same private namespace, start a second capture using `tcpdump -i lo -n -l -c 1 'ip and udp[4:2] > 1052 and udp[4:2] <= 1228 and udp[8] = 1'`. This selects oversized DATA while excluding the padded probe. Once both captures are listening, run the v1-only fixture under `strace`.

```sh
ARTERY_UTP_PATH_SHRINK=only strace -f -tt -e trace=setsockopt,sendto,sendmsg -o /absolute/scratch/shrink.trace \
  /absolute/bin/interop utp-flow /absolute/bin/bt /absolute/scratch/shrink-output
```

As soon as the second capture observes the first oversized DATA packet, run `ip link set dev lo mtu 1140` inside that namespace. The capture and MTU command can run as one prestarted background shell job joined by `&&`. Check the trace for `IP_MTU_DISCOVER` changing to `IP_PMTUDISC_DONT` around the oversized retry and then restoring the saved value. Check the capture for IPv4 fragments with `tcpdump -nr /absolute/scratch/shrink.pcap 'ip[6:2] & 0x3fff != 0'`. Require fragments for the retry, a successful v1 fixture byte comparison and `bt recheck`. If the MTU change misses the retry, repeat with a fresh namespace and output directory. Exit the private shell to tear down the namespace.

On 26 December 2026 an isolated Debian 13 x86-64 guest at `095e0b9` started
with MTU 65,536. A capture of a 1,220-byte DATA datagram triggered the
change to 1,140. The sender set `IP_MTU_DISCOVER` to 0, retried 1,220 bytes
on that socket and restored 1. The capture showed two IPv4 fragments on the
sender-to-relay hop with one IP identifier, offsets 0 and 1,120, and total
lengths 1,140 and 128. The relay observed the original sequence and payload.
The copy matched all 700,013 bytes and passed `bt recheck`. The separate
reduced-credit trial also passed. Both files had SHA-256
`aeda56c56a88cd07cd599ca313d65bcb7bb156302107970b844a3a8aa5ccec81`.
The test covers a path that delivers IPv4 fragments.

### Loss of one IPv4 fragment

In a disposable Linux guest, repeat the [namespace checks](#native-linux-mtu-reduction).
Use a fresh directory and start a full loopback capture of
`ip and ip proto 17 and ip[6:2] & 0x3fff != 0` before each trial. Run
`ARTERY_UTP_PATH_SHRINK=fragment interop utp-flow /absolute/bt /absolute/new`
as an unprivileged user. Keep the fixture on IPv4 and start at MTU 65,536.

1. The relay waits for the probe ACK, withholds the first 1,220-byte
   promoted datagram and reports its ports, connection ID and sequence
   in `FRAGMENT_LOSS`. Keep forwarding the rest of the stream.
2. At that marker use a private [nftables](https://netfilter.org/projects/nftables/manpage.html)
   netdev ingress chain on `lo` at priority −500, before reassembly. Match
   IPv4 UDP first fragments of length 1,140 with MF set, offset zero,
   both reported ports, `@th,80,16` equal to the connection ID and
   `@th,192,16` equal to the sequence. Remember their IP IDs in a dynamic
   set of 32 entries expiring after 15 seconds. For a matching UDP tail
   of length 128 and offset 140 in eight-byte units with MF clear, count
   each match and drop only the first using `numgen inc mod 65536 0`.
   Then lower the loopback MTU to 1,140. Keep the filter and capture
   inside the disposable namespace.
3. Require one counted drop, a second fragment pair for the same uTP
   sequence and stream bytes, `FRAGMENT_RETRY`, a covering cumulative
   `FRAGMENT_ACK`, new 1,044-byte DATA on that connection, completion,
   an exact comparison and a successful recheck. The relay cannot
   establish kernel packet loss on its own. Discard a run that missed
   the drop or lost capture packets.

Two trials of `ca9875a` on Debian 13 x86-64, Linux 6.12.96+deb13-amd64
and Blood 0.0.22 each counted two matching first fragments, two tails
and one 128-byte drop. Each capture also contained the relay's forwarded
pair, with zero kernel capture drops. The retry changed the IP ID and
preserved the full stream payload. Both 700,013-byte v1 copies matched
the source and passed recheck.

| Connection | Sequence | Lost IP ID | Delivered IP ID | Cumulative ACK |
| --- | --- | --- | --- | --- |
| 50192 | 27137 | 53819 | 54056 | 27141 |
| 58488 | 44217 | 57691 | 57824 | 44221 |

### Persistent IPv4 fragment loss

An [explicit uTP download](../adr/0158-utp-download-path-recovery.md)
can retire a stalled connection once. After accepting in-order wide
DATA, including a padded probe, it allows nine seconds for the current
block request, including its ACK, status frames and piece response. The
normal budget is ten seconds. Expiry can trigger a fresh handshake with
the same endpoint and disjoint connection IDs. The downloader retains
only verified, synced pieces and requests the interrupted piece from
offset zero. A peer RESET, EOF or invalid response ends the transfer.
The replacement skips probing and sends up to 1,024 stream bytes per
datagram. It cannot force another implementation to reduce its replies.

Run `interop utp-persistent BT DAEMON NEW_DIRECTORY` using separate
executables. The relay withholds promoted DATA for piece 1 after piece
0 completes. It checks the retry against the missing bytes and watches
both directions for oversized DATA or padding on the new connection.

For the kernel trial, use the isolated Linux setup above. Run the same
command with `ARTERY_UTP_PERSISTENT_FRAGMENT=1`. At `FRAGMENT_PERSIST`,
match the reported sequence and endpoint as above, lower the MTU to
1,140 and drop **every** matching final fragment for that sequence.
Require at least two first fragments, equal first, tail and drop counts,
no capture loss, a fresh SYN, an offset-zero request for piece 1, an
exact byte comparison and a successful recheck. Keep the packet
capture and trace with the counters. A successful process exit alone
does not establish fragment loss.

On Debian 13 x86-64 (Linux 6.12.96, shared KVM, AMD EPYC 9254, 8 vCPUs,
7,946 MiB visible), Blood 0.0.22 passed four relay trials and the two
kernel trials below. Every copy matched all 700,013 bytes and passed
`bt recheck`. Both captures reported zero kernel drops.

| Initial ID | Interrupted sequence | Matching tails dropped | New ID | First replacement request |
| ---: | ---: | ---: | ---: | --- |
| 52119 | 28800 | 4 of 4 | 46023 | Piece 1, offset 0 |
| 2727 | 35389 | 4 of 4 | 33903 | Piece 1, offset 0 |

### Persistent IPv6 datagram loss

Run `interop utp-persistent6 BT DAEMON NEW_DIRECTORY` with the fragment
flag unset. The IPv6 relay on `::1` drops oversized datagrams, including
a byte-identical retry. It checks the fresh handshake and the first
replacement request, then verifies the replacement stays at base size.

With Blood 0.0.22, both independent-process trials requested piece 1
at offset zero on the new connection, compared all 700,013 bytes and
passed `bt recheck`.

| Platform | Initial ID | Interrupted sequence | New ID |
| --- | ---: | ---: | ---: |
| Windows x64 | 34236 | 46728 | 44894 |
| Debian 13 x86-64, shared KVM | 53947 | 33277 | 24708 |

### Persistent loss with an independent uTP seed

Run `performance utp-stall BT QBIT` with absolute paths in the
[isolated peer environment](../compatibility/ssh-gift.md). The
[relay](../adr/0172-qbittorrent-utp-download-stall.md) orders
downloader DATA by sequence number and decodes complete Requests,
including split and batched frames.

On Debian 13 x86-64 (shared KVM, Linux 6.12.96, 8 vCPUs, AMD EPYC
9254), qBittorrent-nox 5.1.4 with libtorrent 2.0.12.0 seeded over
IPv4 uTP only. Artery requested piece 0 at offset 0 on connection
59422. After the relay observed the first Request for piece 1 it
dropped subsequent seed DATA on that connection, including a matching
13-byte retransmission of sequence 22530. The same downloader opened
connection 6025 and its first Request was piece 1, offset 0. All
8,388,621 bytes matched the source and `bt recheck` passed. Blood
0.0.22 built the programs from tree `7f8ffa70bd5d52ade9fb7101250ec30c953e3743`.

This test drops whole DATA datagrams on loopback. It supplies no
evidence about IPv6 fragment loss or wide-area paths.

### Live IPv6 reduction to the minimum link MTU

On 26 December 2026 the [Debian 13 x86-64 guest](../compatibility/ssh-gift.md)
at `6ffd6e5` passed all 63 uTP tests. For the process run, follow the
[namespace checks](#native-linux-mtu-reduction) above and confirm that
`::1/128` is on `lo`. Use an `ip6` capture and a second one-packet
trigger with this filter for UDP DATA with no extension header.

```text
ip6[6] = 17 and ip6[44:2] > 1052 and ip6[44:2] <= 1228 and ip6[48] = 1 and ip6[49] = 0
```

Start the unprivileged fixture with `ARTERY_UTP_IPV6=1` and
`ARTERY_UTP_PATH_SHRINK=1`. On the first trigger run
`ip link set dev lo mtu 1280` inside the same namespace. The 1,220-byte
UDP payload triggered a change from 65,536 to 1,280. The relay forced
a same-sequence v1 retry after promotion, a v2 probe loss and fallback,
and a successful hybrid probe. The trace showed Linux restoring
`IPV6_MTU_DISCOVER`. All three 700,013-byte copies matched the source
and passed recheck. The capture recorded 9,101 packets, zero kernel
drops and no packets with a Fragment header directly after the IPv6
header.

The 1,226-byte probe plus plain IPv6 and UDP headers fits within the
[IPv6 minimum link MTU](https://www.rfc-editor.org/rfc/rfc8200.html#section-5)
with six bytes to spare. The relay induced the loss. This run leaves
fragment handling with additional headers and paths that drop fragments
unverified.

### Initially small MTU

In a disposable Linux network namespace with only loopback, lower the loopback MTU to 1,140 and set `ARTERY_UTP_REDUCED_MTU=1` for the fixture. This makes the 1,226-byte UDP candidate exceed the interface MTU after IPv4 and UDP headers. The relay checks that there is no padded datagram or promotion and verifies all three files.

Blood 0.0.22 built both Artery fixture executables on Windows x64 build 26300 and Ubuntu 26.04.1 x86-64 under WSL2, kernel 6.18.58.1. Independent Artery processes passed all three formats on Windows and on Linux at loopback MTU 65,536 and 1,140. An isolated Linux socket check at MTU 1,140 returned `EMSGSIZE` for the DF candidate and delivered the 1,044-byte base datagram.

On the same WSL2 release, Artery seeded a 700,013-byte v1 torrent to Transmission 4.1.1 (56442e2929) and qBittorrent 5.1.4 in separate loopback-only namespaces. A local UDP tracker advertised the relay on a second loopback address. Each client ran twice with a separate disposable profile. In the forwarded case, the relay observed an ACK covering the padded sequence before any fallback, followed by larger unpadded packets. In the dropped case, it observed the original sequence and stream bytes in the base-size retransmission and no promotion. All four payloads matched SHA-256 `aeda56c56a88cd07cd599ca313d65bcb7bb156302107970b844a3a8aa5ccec81` and passed `bt recheck`. The controller stopped the processes after checking the completed images, so these runs cover delivery and path decisions.
