# 0112. Submit the reverse DHT fixture after receiver startup

In the [reverse DHT trial](0108-external-dht-receiver.md), start
qBittorrent-nox with an empty profile and wait for a DHT ping response
on its numeric UDP endpoint before submitting the torrent. Libtorrent
2.0.12 can skip a torrent's early DHT announce while DHT is starting.
Its default periodic announce interval is 900 seconds, outside the
trial budget. A ping establishes that the DHT responder is running.
[Libtorrent torrent](https://github.com/arvidn/libtorrent/blob/v2.0.12/src/torrent.cpp)
[Libtorrent defaults](https://github.com/arvidn/libtorrent/blob/v2.0.12/src/settings_pack.cpp)

Use the supported second qBittorrent 5.1.4 invocation with the same
fresh profile, environment and working directory. Pass the absolute
fixture path and save directory. This release uses a filesystem Unix
socket named `ipc-socket` in the profile config directory with Qt user
access. Both invocations share the profile filesystem within the
disposable PID and network namespace. Require that socket before
launching the second process. The secondary can exit successfully even
when delivery fails, so also require the original instance to persist
the fixture's exact v1 torrent ID in its fresh backup directory.
[qBittorrent main](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/app/main.cpp)
[qBittorrent argument dispatch](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/app/application.cpp)
[qBittorrent local peer](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/app/qtlocalpeer/qtlocalpeer.cpp)

Bound UDP readiness, command delivery, torrent admission and transfer
independently. Keep the full payload comparison, namespace isolation
and discovery settings from ADR 0108. Report admission separately from
the lookup or transfer deadline. Guest runs are required to establish
the outcome for each address family.
