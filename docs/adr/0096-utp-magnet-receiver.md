# Exercise qBittorrent as a uTP magnet receiver

ADR 0087 exercises the Artery download path. Add a standalone performance mode that reverses the roles with qBittorrent-nox 5.1.4 and libtorrent 2.0.12.0. Use one fresh receiver, one real `bt utp-seed` and one trackerless synthetic single-file torrent per invocation.

The pinned clients expose the magnet import, explicit peer addition and metainfo export operations needed to drive the trial. Import only the exact topics, confirm the job identity before adding its sole peer, then compare the exported info dictionary and received payload to the source. Recheck the payload with Artery. Require zero exit status from both children before reporting success. This covers the BEP 9 and 10 exchange over BEP 29, with BEP 52 metadata and hashes for the v2 fixture and both topics for hybrid.

Reuse the existing Linux namespace gate, private profile and fixture. Keep the receiver's download directory separate from the source. Check the WebUI's effective uTP protocol and port before import. Use a monotonic trial deadline and bound the child waits. Run the guest trial under an outer watchdog so the PID namespace and temporary files can be cleaned up after a failure.

The receiver path remains unverified until all three formats pass on a disposable Linux guest. No dependency or capability changes are required.

[qBittorrent 5.1.4 Web API source](https://github.com/qbittorrent/qBittorrent/blob/release-5.1.4/src/webui/api/torrentscontroller.cpp) · [libtorrent 2.0.12 magnet parser](https://github.com/arvidn/libtorrent/blob/v2.0.12/src/magnet_uri.cpp)
