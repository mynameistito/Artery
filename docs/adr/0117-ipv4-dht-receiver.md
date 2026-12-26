# 0117. Distinguish loopback peers in the IPv4 DHT receiver trial

At `fdf620a` three isolated qBittorrent 5.1.4 receivers admitted the
torrent but timed out without a payload. In each trial the first 91-byte
reply advertised the seed at `127.0.0.1:49375`. The 99-byte reply had
that seed first and the receiver at `127.0.0.1:49376` second. The capture
matched the six compact bytes of each endpoint. No TCP SYN reached the
seed. The last VPS reached its watchdog after reporting all three failed
transfers.

The [qBittorrent 5.1.4 setting](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/base/bittorrent/sessionimpl.cpp#L437)
for multiple connections per IP defaults to false.
[libtorrent 2.0.12](https://github.com/arvidn/libtorrent/blob/v2.0.12/src/peer_list.cpp#L851)
uses it when comparing peer endpoints. The capture alone cannot explain
the receiver's choice.

Enable `Session\\MultiConnectionsPerIp` only in the disposable IPv4
receiver profile. Keep IPv6 as a control. All other conditions of
[the receiver trial](0112-dht-receiver-local-ipc.md) apply, including
a fresh profile and namespace per trial, one numeric DHT bootstrap node
and no direct peer hint. Only a complete byte comparison counts as a
transfer. This changes neither Artery's peer policy nor the receiver's
default profile outside the fixture.
