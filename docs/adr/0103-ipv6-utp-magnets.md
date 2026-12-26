# 0103. Independent IPv6 uTP magnet trials

Extend the [independent uTP magnet fixture](0087-qbittorrent-utp-metadata.md)
with a separate `performance utp-metadata6` mode on Linux x86-64. Reuse the Linux PID,
procfs and loopback-only network checks, absolute executable paths and
disposable profiles. Keep the WebUI on IPv4 loopback and bind the peer
session to `::1` on `lo`. Give Artery only the bracketed IPv6 peer endpoint.

Require qBittorrent-nox 5.1.4 and libtorrent 2.0.12.0. Read back the configured
peer interface, address, port and uTP-only protocol from the WebUI and observe
the matching UDP bind in Linux procfs after seeding begins. Require the bound
socket inode to match a descriptor of the launched qBittorrent process before
starting Artery. If procfs restricts descriptor inspection, the trial fails.
qBittorrent maps
its uTP-only setting to enabled incoming and outgoing uTP and disabled incoming
and outgoing TCP in libtorrent. libtorrent can still open a TCP listener and
reject incoming TCP peers. [qBittorrent session settings](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/base/bittorrent/sessionimpl.cpp)
[WebUI preferences](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/appcontroller.cpp)
[libtorrent listener and accept handling](https://github.com/arvidn/libtorrent/blob/v2.0.12/src/session_impl.cpp)

Run metadata resolution and magnet transfer as separate bounded trials for v1,
v2 and hybrid. Verify the original info bytes and identities for resolution.
For transfer, compare every payload byte and run an independent `bt recheck`
against the original torrent. Require a clean cooperative qBittorrent shutdown
before reporting each success. This exercises explicit IPv6 loopback peers
using BEPs 9, 10, 29 and 52. It adds no runtime behavior.
