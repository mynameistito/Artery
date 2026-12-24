# Outgoing interface selection

Prefix a CLI or daemon invocation with `--interface INDEX LOCAL_IP`. The prefix must come first. Use a positive decimal interface index and a canonical numeric unicast address assigned to it. Choose one address family per process. Use `Get-NetIPAddress` on Windows or `ip address show` on Linux to identify the interface. Check the values on your own machine before using the loopback examples.

```text
bt --interface 1 127.0.0.1 get sample.torrent received.bin 51378
bt --interface 1 ::1 utp-get sample.torrent received.bin [::1]:51378
arteryd --interface 1 127.0.0.1 queue jobs 2
bt --interface 1 127.0.0.1 --queue /home/operator/jobs daemon service systemd /opt/artery/bt
```

The application first opens and binds a TCP and a UDP socket. Invalid arguments exit with code 2. If the OS rejects the selection, startup exits with code 4. Each new outgoing socket gets its own interface check and source bind. A later failure follows the ordinary transfer error or queue retry path, with the same interface restriction. A partially written destination may remain after a failed transfer.

In this mode the resolver accepts numeric unicast addresses only. DNS names, multicast discovery, unspecified sources, scoped IPv6, link-local IPv6 and mapped IPv4 addresses are unsupported. Outgoing connections to a different address family are refused. Listening sockets for local services stay on loopback. On Windows the IPv4 index must fit in 24 bits. See [the socket policy](../adr/0027-interface-binding.md).

## Scope

The prefix applies to the current process. The systemd unit printed by the prefixed service command includes it. The queue and its settings backup do not store this choice. Supply the prefix on every independent CLI or daemon launch, including commands that resolve metadata before submitting a job. The desktop and separate management clients do not inherit it. The prefix does not govern where a SOCKS proxy or other process forwards traffic.

## Verification

Run `interop interface BT DAEMON NEW_DIRECTORY` with absolute paths. Windows 11 x64 and Ubuntu x86-64 under WSL2 had loopback interface 1. Each platform transferred a 540,013-byte hybrid image through the TCP CLI and the uTP queue daemon over both IPv4 and IPv6. All four results matched the original and passed a fresh recheck. An IPv4 trap listener remained quiet on invalid index, missing index and family mismatch. Separate tests assert that the socket setting is readable on TCP and UDP and confirm the observed UDP source.

Windows returned the IPv4 interface index in host byte order even though the setting takes network order. On Linux, setting and reading an unused positive index both succeeded. Resolving the bound device name with `SO_BINDTODEVICE` rejected it. Real VPN failover and adapter replacement are unverified. This feature cannot enforce a machine-wide network policy.
