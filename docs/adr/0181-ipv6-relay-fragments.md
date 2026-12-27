# 0181. Exercise Linux IPv6 relay fragmentation and reassembly

Extend the independent queue seed and explicit downloader trial in
[ADR 0165](0165-ipv6-persistent-path.md). Use synthetic data, a fresh private
directory and a disposable Linux network namespace with only loopback and no
external routes. Set the loopback MTU to 1,280. Use an external capture and
operate the fixture as an unprivileged process.

After probe acknowledgement, promotion and the first request for piece one,
select the next seed sequence after the acknowledgement in that request.
Reject a previously forwarded sequence and require a fresh unpadded
1,220-byte seed DATA datagram. Append an ignorable
type 255 extension to the uTP extension chain with 18 padding bytes. Preserve
the original extension order, stream bytes, connection ID and sequence.
Forward the 1,240-byte UDP payload on the relay-to-receiver leg with
the ordinary UDP socket and existing grants. The fixture checks that
each send succeeds. Require a packet capture to establish that Linux
fragmented each datagram.

Run the reassembly control first. Pass both fragments and require the
receiver to acknowledge the selected sequence and finish on the original
connection. Reject a retry of the selected sequence in this control. Then run the persistent loss trial with a fresh namespace and
directory. An external loopback netdev ingress rule drops the noninitial fragments
of the selected datagram and each matching retry. Require unchanged stream
bytes on retry, no cumulative acknowledgement of the selected sequence,
and a disjoint, base-only connection that handshakes and requests piece one
at offset zero. Forward unrelated DATA normally in both trials.

Use the relay's reported endpoints, ID and sequence to correlate the first
fragment with its tail by IPv6 fragment identification. The first fragment
has offset zero and the more-fragments flag. At MTU 1,280, the tail has
offset 1,232 bytes and the flag cleared. For this loopback-only namespace,
match IPv6 source and destination `::1`, IPv6 next header 44, fragment
next header 17 and the tail offset with its flag cleared. The first
fragment carries the UDP ports reported by the fixture. Install the loss
rule before starting the fixture and verify its drop counters and capture. Require zero capture drops.
Fixture output alone does not establish IP-layer fragmentation or loss.

Keep the 28-second relay deadline, existing request-stream bounds and
byte-for-byte comparison and CLI recheck in both trials. This tests kernel
fragmentation via a synthetic relay on Linux loopback.
