# Verify v2 metadata and payloads against incomplete clients

Use the [BEP 52 hash request and rejection rules](https://github.com/bittorrent/bittorrent.org/blob/7b7b41f46d57ff1d1cb1e24ed6e9bacfbf958c06/beps/bep_0052.rst)
with an unmodified qBittorrent receiver that also serves data. Check the
[WebUI piece map](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L1024-L1046)
before and after each trial. A process listening on a port is insufficient
evidence that its pieces are usable.

For the proof test, start with the existing 513-piece synthetic v2 file.
Give the independent client a copy with a damaged last piece. A fixture
connection provides metadata, rejects the first 512 hashes and proves the
tail. Only the external client can provide the missing batch. Require an
exact match against the original metainfo, including the piece layer.

For the payload test, split the existing nonuniform benchmark file between
two clients. Damage disjoint ranges in separate copies and require
complementary inventories. Give Artery only their two TCP endpoints. Compare
the entire image, require a successful independent CLI recheck and verify
that both clients remain incomplete. Keep this trial separate so a failure
in hash exchange cannot be mistaken for a payload scheduling failure.

Use separate temporary profiles, numeric IPv4 loopback, no trackers and
disabled discovery. Require a Linux PID namespace with private procfs,
a network namespace with only loopback and no external routes, and the
[pinned disposable peer packages](../compatibility/ssh-gift.md#independent-peers).
Keep application capabilities unchanged and put synthetic peer listeners in
`tests/interop`. These commands are opt-in and have fixed deadlines.
