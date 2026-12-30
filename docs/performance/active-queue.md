# Active TCP queues on shared Linux guests

Three fresh ssh.gift guests each ran the [active queue benchmark](../../benchmarks/README.md#active-tcp-download-queue) at `a2375c7ccbfd222f8100e93d6ef5f110edd9ea0b` on 26 December 2026 UTC. Each guest ran one job, then ten, then a hundred in separate loopback-only namespaces with new profiles. The receiver used four slots and a 512 KiB/s aggregate download limit. Each trackerless v1 job transferred 256 KiB between two Artery daemons.

All 333 payloads matched byte for byte. Both daemons exited cleanly in each trial. With ten and a hundred jobs, every run observed four stable downloads, four established connections and at least one waiting job in the same polling pass. With one job the counts were one, one and zero. The runner brackets the socket count with two queue snapshots and waits up to 10 ms between passes. It cannot associate each socket with a specific job or prove simultaneous payload movement.

| Jobs | Median elapsed, s | Range, s | Median receiver CPU, s | Median receiver RSS, KiB |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2.005 | 2.004–2.006 | 0.01 | 7,332 |
| 10 | 6.119 | 6.118–6.314 | 0.05 | 10,488 |
| 100 | 50.774 | 50.559–51.160 | 0.44 | 13,692 |

Elapsed time includes receiver launch through observed completion. It excludes seed setup, final comparison and shutdown. CPU and resident memory come from the receiver process after completion and before shutdown. CPU covers user and system ticks since launch at 100 ticks/s. RSS is one observation per trial and can miss the peak. At this limit 100 payloads alone require at least 50 seconds. These runs measure paced queue behavior. They cannot establish uncapped throughput or a speed advantage over another client.

## Reproduction

The guests reported Debian 13, kernel `6.12.96+deb13-amd64`, KVM, eight online x86-64 CPUs, AMD EPYC 9254 and 11,966 MiB RAM. Temporary files were on the 8.8 GiB rootfs. Physical host placement and contention were unknown. All three builds used the same source tree `16bb6268905ecc3b1bb3f4ccccf1fd6ceec8d7e5`, pinned Blood 0.0.22 (`#22a8a91f`, store `#97d9c993`) and Debian Clang 19.1.7. For the linked recipe set `BLOOD_JOBS=5`, `BLOOD_THREADS=3` and `BLOOD_DAEMON=0` for the serial release builds. Unset the first two before the trials.

Both binaries had matching SHA-256 digests across the three guests. This checks repeatability within one provider and machine configuration.

| Binary | SHA-256 |
| --- | --- |
| arteryd | `3c6c57f16014981c9ebc8086f2f5e772d25051d504e789d4230f9c0bd3d72dcf` |
| performance | `c5970e71d40616458ee2b0530f3d3bee2f96255f4b1ce82ef5e3d0fd7576c6ed` |

## Recorded samples

The first field replaces the harness record type `active_queue` with the guest number. All other fields follow the harness output.

```csv
guest,jobs,slots,elapsed_ns,verified_bytes,failed,stable,matched,matched_with_backlog,cpu_ticks,rss_kib,receiver_clean,seed_clean
1,1,4,2005944223,262144,0,1,1,0,1,7480,true,true
1,10,4,6313766485,2621440,0,4,4,4,5,12800,true,true
1,100,4,50559283150,26214400,0,4,4,4,44,13692,true,true
2,1,4,2005100867,262144,0,1,1,0,1,7332,true,true
2,10,4,6118047845,2621440,0,4,4,4,7,9932,true,true
2,100,4,51159521939,26214400,0,4,4,4,44,13352,true,true
3,1,4,2004405792,262144,0,1,1,0,1,7296,true,true
3,10,4,6118766479,2621440,0,4,4,4,5,10488,true,true
3,100,4,50774342101,26214400,0,4,4,4,44,15432,true,true
```
