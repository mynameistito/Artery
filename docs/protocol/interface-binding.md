# Outgoing interface selection

Prefix a CLI or daemon invocation with `--interface INDEX LOCAL_IP`. The prefix must come first. Use a positive decimal interface index and a canonical numeric unicast address assigned to it. Choose one address family per process. Use `Get-NetIPAddress` on Windows or `ip address show` on Linux to identify the interface. Check the values on your own machine before using the loopback examples.

```text
bt --interface 1 127.0.0.1 get sample.torrent received.bin 51378
bt --interface 1 ::1 utp-get sample.torrent received.bin [::1]:51378
arteryd --interface 1 127.0.0.1 queue jobs 2
bt --interface 1 127.0.0.1 --queue /home/operator/jobs daemon service systemd /opt/artery/bt
```

At startup Artery binds both a TCP and a UDP socket. It requires the numeric source to belong to the selected interface, even where the kernel permits binding other local addresses. Invalid arguments exit with code 2. Startup validation failure exits with code 4. The CLI and daemon recheck the socket option and source ownership for new outbound sockets and before sending or receiving application data. A failed check revokes that socket. A later queue retry opens a fresh socket with the original binding. A partial destination may remain after a failed transfer.

In this mode the resolver accepts numeric unicast addresses only. DNS names, multicast discovery, unspecified sources, scoped IPv6, link-local IPv6 and mapped IPv4 addresses are unsupported. Outgoing connections to a different address family are refused. Listening sockets for local services stay on loopback. On Windows the IPv4 index must fit in 24 bits. See [the socket policy](../adr/0027-interface-binding.md).

## Scope

The prefix applies to the current process. The systemd unit printed by the prefixed service command includes it. The queue and its settings backup do not store this choice. Supply the prefix on every independent CLI or daemon launch, including commands that resolve metadata before submitting a job. The desktop and separate management clients do not inherit it. The prefix does not govern where a SOCKS proxy or other process forwards traffic.

## Verification

Run `interop interface BT DAEMON NEW_DIRECTORY` with absolute paths. Windows 11 x64 and Ubuntu x86-64 under WSL2 had loopback interface 1. Each platform transferred a 540,013-byte hybrid image through the TCP CLI and the uTP queue daemon over both IPv4 and IPv6. All four results matched the original and passed a fresh recheck. An IPv4 trap listener remained quiet on invalid index, missing index and family mismatch. Separate tests assert that the socket setting is readable on TCP and UDP and confirm the observed UDP source.

Windows returned the IPv4 interface index in host byte order even though the setting takes network order. On Linux, setting and reading an unused positive index both succeeded. Resolving the bound device name with `SO_BINDTODEVICE` rejected it. Real VPN failover and adapter replacement are unverified. This feature cannot enforce a machine-wide network policy.

### Linux address loss

Run the fixture with absolute paths to native builds and to iproute2's `ip`. It creates a synthetic IPv4 address on loopback and deletes it during the test. Run it inside a fresh user and network namespace with private profile directories.

```sh
run=$(mktemp -d /var/tmp/artery-interface.XXXXXX)
mkdir -m 700 "$run/home" "$run/config" "$run/data" "$run/cache" "$run/state" "$run/runtime"
env -i PATH=/usr/bin:/bin:/usr/sbin HOME="$run/home" \
  XDG_CONFIG_HOME="$run/config" XDG_DATA_HOME="$run/data" \
  XDG_CACHE_HOME="$run/cache" XDG_STATE_HOME="$run/state" \
  XDG_RUNTIME_DIR="$run/runtime" \
  unshare --user --map-root-user --net --fork sh -ec '
    "$5" link set lo up
    cd "$4"
    exec "$1" interface-loss "$2" "$3" "$4/result" "$5"
  ' sh /absolute/interop /absolute/bt /absolute/arteryd "$run" /usr/sbin/ip
```

With no final argument the fixture runs all cases. Append `tcp`, `utp`, `management` or `sharing` after the path to `ip` to diagnose one case. Use a fresh directory and network namespace for each run. Both transport cases check startup and established connections. The management case exercises loopback access during a source outage. The sharing case removes and restores the IPv6 seed address.

On Ubuntu 26.04.1 x86-64 under WSL2 (Linux `6.18.58.1-microsoft-standard-WSL2`), the fixture passed for TCP and uTP against independent Artery CLI seeders built from `623787b`. It starts a daemon with `192.0.2.10/32` on loopback, removes the address before resuming a paused job and observes two zero-byte retry events. A fresh CLI invocation must exit with code 4, and a live loopback trap must receive no TCP connection or UDP datagram during the outage. The fixture then starts the seeder at the same endpoint, restores the source address and waits for the same daemon to complete its retry. It compares all 540,013 bytes and runs a fresh recheck.

Linux controls whether an address is bindable. For example, the kernel can accept other addresses in `127.0.0.0/8` while the loopback route remains installed, so removing an alias can leave it bindable.

### Established IPv4 transfers on Linux

A separate trial used the same loopback-only namespace, build and synthetic address as above. For each transport, start an independent CLI seed, set the download queue limit to 524,288 bytes per second, and run the daemon with `--interface 1 192.0.2.10`. Use a 4,194,461-byte hybrid payload and monitor IPv4 frames destined for the seed port on `lo`. Remove the source after queue status reports the first verified 262,144 bytes. Check `bt queue ROOT health` before removal and during the outage, then restore the address after a 1.25-second hold. For uTP, start a fresh seeder at the same endpoint after restoring the address and let the running daemon retry. Compare the completed payload to the source and run `bt recheck`.

The daemon lease stayed held and verified bytes stayed at 262,144 during both holds. The loopback capture showed no TCP segment or uTP datagram destined for the seed port during the holds. Every observed client packet before and after used `192.0.2.10`. TCP continued on the same source port. uTP recovered on a new source port with the replacement seeder. Both downloads reached 4,194,461 verified bytes and passed byte comparison and recheck.

A separate socket-level probe pinned already-open TCP and UDP sockets to loopback with `SO_BINDTOIFINDEX`. During removal, TCP accepted a one-byte write into the local socket while the peer read timed out. UDP returned `ENETUNREACH`. The same endpoints delivered data after restoration. A successful TCP write is therefore insufficient evidence of peer delivery.

## Active sockets

The earlier trial predates [ADR 0077](../adr/0077-interface-address-ownership.md). The current implementation requires the same Windows interface LUID and a preferred unicast address with a valid lifetime. On Linux it checks the interface name and a complete route netlink address dump for the same family, index and local endpoint. The dump accepts at most 64 datagrams of 32 KiB each. Each poll waits at most 10 ms. A result older than 640 ms is rejected. A system call waiting for a kernel lock can itself take longer.

The daemon exempts only connections accepted by its designated loopback management listener. Uploads to peers accepted on a separate loopback listener require a fresh check of the selected source. The restriction applies at application I/O boundaries. It cannot retract a queued packet, interrupt a system call already in progress or detect every transient outage or instance of identifier reuse. Interface binding does not provide a machine-wide VPN kill switch.

With `--utp-seeds`, the initial UDP bind must succeed before the queue starts. An idle shared socket also performs a nonblocking receive after a 100 ms poll timeout. An ownership failure retires both uTP sessions and discards their routes. The daemon keeps its TCP listener, queue and management service running. After the workers exit, it retries the same UDP binding at 250 ms intervals until the original owner returns or the queue stops. A failed restoration of the socket's fragmentation setting still stops sharing.

In an isolated Linux network namespace at `c90f065`, both the TCP and uTP fixtures refused startup without the configured IPv4 address, stopped established transfers on address loss and recovered 540,013 matching bytes after restoration. That run failed a separate management assertion about the default rate limits.

The authenticated management trial passed at `65c5448`. At `f2ad557`, the isolated Debian 13 run also passed uTP recovery and mixed sharing. The stronger IPv6 trial at `6704f69` verified that the old stream could not resume after restoration, that a fresh stream on the same tuple delivered matching bytes and that management and shutdown worked during a second outage. The retry loop rechecks shutdown after backoff before binding a new socket.

Live adapter removal, index reuse, address migration between adapters and an established Windows connection losing its source still need controlled verification.
