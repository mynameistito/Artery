# WSL2 one-shot seeder shutdown follow-up

The [original performance run](wsl2-x86_64.md) recorded six one-shot seeder errors alongside byte-identical v1 downloads. In a three-trial rerun, qBittorrent 5.1.4 again received all 8,388,621 bytes each time from the historical `08c1e575b786e9d4df688a24690e09762f0c5fc2` binary. Each of its three seeder traces showed `read(fd, "", 4) = 0` followed by `exit_group(3)`. A separate libtorrent `client_test` 2.0.12 download of an 8,388,621-byte zero-filled fixture also matched by `cmp`. The receiver exited 0 and the historical seeder showed the same read and exit 3. With `1d28b4e`, that standalone test showed the same read, an explicit `peer reset: false` report and seeder exit 0.

The read was at the boundary before the next four-byte peer-wire frame header. The historical reader treated TCP EOF there as an invalid frame. Commit `f307282` already corrected that path. The new Blood loopback tests cover an orderly EOF after the peer sends `Have` without `Not Interested` and require an error when EOF interrupts the header or body. Another test first reproduced a remaining bug on `1d28b4e`, where a malformed `Not Interested` followed by EOF yielded a successful exit from the upload session. The seeder now rejects control frames 0–3 with a payload, as specified in BEP 3 and BEP 52.

The benchmark still checks the receiver's completion and every byte. It then waits for the Artery seeder and reports its exit code and shutdown outcome separately. Running the updated harness with the historical binary produced a qBittorrent download row for all 8,388,621 verified bytes, followed by the original seeder diagnostic and `Artery seed for qbittorrent exited with code 3 after verified delivery`. The benchmark exited 2. Its `reset` classification is covered by a Blood test using the CLI's explicit reset report.

The final three-trial run exited 0. All 18 v1 transfers matched the original bytes and all nine metadata resolutions matched the 734-byte info dictionary. Each of the nine one-shot Artery seeders used for the download cases exited 0 with a `clean` result. The harness collected three such results per receiver, including all six third-party cases. `clean` describes the seeder's peer-wire session. qBittorrent's supervised WebUI process is stopped after the receiver completes.

## Magnet rerun

The libtorrent 2.0.12 Python binding (`2.0.12.0`) exercised one v2-only magnet and one hybrid magnet carrying both `btmh` and `btih`, with TCP peers supplied explicitly. Artery resolved and downloaded the 8,404,981-byte v2 fixture from libtorrent. Both directions matched SHA-256 `31d81bb127e9277fd04a617598bffdc41e2ca691aeeadc98e26ef5d8058967bf`. For the hybrid, Artery's received 1,048,576-byte image matched the original image byte for byte. libtorrent's three output files matched the original 524,297-byte, three-byte and empty files. Both Artery seeders exited 0 and reported `peer reset: false`. libtorrent logged two hash requests and responses for v2 and one each for hybrid. These runs covered TCP and explicit peers in libtorrent. qBittorrent and Transmission magnet paths were outside this rerun.

## Environment and commands

Ubuntu 26.04.1 LTS on WSL2, Linux `6.18.58.1-microsoft-standard-WSL2` x86_64. The Blood 0.0.22 compiler (`#22a8a91f`) used store `#97d9c993` and cached Clang 21.1.8. qBittorrent-nox `5.1.4-dmo1` and its runtime libraries were extracted under a private cache directory. `client_test` was rebuilt there with GCC 15.2.0 and the libtorrent 2.0.12 sources and libraries from the original report. Every external client ran with a fresh profile or session and synthetic data inside a new PID and network namespace. Each namespace had only `lo` and empty IPv4 and IPv6 main routing tables.

```sh
export BLOOD_JOBS=2 BLOOD_THREADS=1
blood pkg fetch
blood build bt.main -o "$out/bt"
blood build daemon.main -o "$out/arteryd"
blood build performance.main -o "$out/performance"
blood test packages/artery/transfer_tests.blood -k seed --timeout 30
blood test benchmarks/network_tests.blood --timeout 30
blood check
blood lint
blood test --timeout 30
blood test -k 'binary strings retain' --engine vm --fuzz 256
timeout 180s unshare --user --map-root-user --net --pid --fork --mount-proc --kill-child \
  bash -ec 'ip link set lo up; exec "$@"' bash \
  "$out/performance" network "$out/bt" "$out/arteryd" "$qbit" "$client_test" 3
```

For the traced comparison, a wrapper ran `strace -qq -ff -ttt -s 64 -xx -e trace=network,read,epoll_wait,epoll_pwait,exit_group,write` only for the Artery `seed` invocation inside the namespace. The historical `bt.main` build used the original source revision and its own verified lockfile. For the benchmark's failure check, the same isolated command used that CLI binary and one trial.

The workspace suite reported 169 passing tests, including two cached verdicts, with zero skipped or refused. The VM parser fuzz run passed 256 cases. `blood check` and `blood lint` exited 0. Lint reported advisory findings in the workspace and dependencies.
