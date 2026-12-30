# 0211. Verify transfers across the 2 GiB boundary

Run the large-transfer workload in a disposable Linux guest with the same PID
and loopback-only network namespace requirements as the native performance
harness. Use absolute paths to the locally built benchmark and `bt` binaries.
The optional qBittorrent-nox 5.1.4 receiver also requires `/usr/bin/curl` and
uses a fresh profile with TCP and one explicit peer.

```sh
timeout 780s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" large-transfer "$out/bt" full
```

Use `smoke` for 8 MiB + 13 bytes or append an absolute qBittorrent-nox path
to select that receiver. Run each receiver separately. Allow at least 5 GiB of
free local filesystem space for the full run. The temporary fixture and both
child profiles live under the benchmark's temporary directory.

The workload writes 2 GiB + 13 deterministic bytes for `full` and uses the
first-party v1 authoring path with 256 KiB pieces. It compares both files
through the final short read with 1 MiB chunks and checks their lengths.
Transfer time covers the receiver from invocation or explicit peer injection
through receiver completion. Fixture generation, seed recheck and readiness,
shutdown and byte comparison are outside that interval. Useful work is the
number of matched payload bytes. The result row is
`large-transfer,verified,receiver,verified_bytes,transfer_ns,compare_ns,bytes_per_second`.
The benchmark emits it only after both processes succeed and the complete
comparison passes.
