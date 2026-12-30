# Idle queue scheduling on Linux x86-64

The original four workers repeatedly listed the entire queue and read every saved command. The new scheduler reads a shared, bounded notification file, assigns a job to one worker and rescans the queue on startup, after a gap in notifications or after a minute. The daemon still reads the committed command and current state before acting.

## Measured results

Three trials per build used the same synthetic paused queues on WSL2. The table shows medians. One CPU tick is 10 ms of process CPU time. The idle window lasts three seconds. A value of zero is below the sampling resolution. Acknowledgement measures the second pause command through its new visible revision.

| Paused jobs | Prior CPU ticks | New CPU ticks | Prior RSS, KiB | New RSS, KiB | Prior ack, ms | New ack, ms |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 0 | 0 | 5636 | 5472 | 306.2 | 112.0 |
| 10 | 2 | 1 | 5552 | 5444 | 306.0 | 111.8 |
| 100 | 14 | 1 | 5696 | 5524 | 347.0 | 112.1 |
| 1,000 | 128 | 1 | 6760 | 5788 | 142.7 | 81.5 |
| 10,000 | 705 | 2 | 16172 | 6844 | 122.1 | 112.0 |

At 10,000 paused jobs the median first acknowledgement including startup fell from 528.4 ms to 274.5 ms. Shutdown fell from 403.4 ms to 96.5 ms. The observed idle CPU time ranges were 6.59–7.98 seconds and 0.01–0.02 seconds across the four workers. Process CPU time sums all threads and can exceed wall time.

The [raw observations](dispatch.csv) include all queue sizes, startup, idle interval, resident memory, command latency and shutdown. Polling samples acknowledgements every 10 ms. The relative timing of the pause against each worker scan can hide or add almost an entire scan interval. Do not extrapolate to interactive UI performance or active transfers. The three-second window excludes the periodic 60-second reconciliation pass, and other compilation was occurring on this shared host.

## Reproduction

Use the [scheduler harness](../../benchmarks/README.md#daemon-scheduling) with daemon revisions `9ea422f30c4d1f45d496311401621e624e4cd0c0` and `4ed36e3e65bb735711f028e5c2084268a4cbb311`. The Blood benchmark sources match `a30a0866db1ca29cf346f313de8083035c2f05d2`. The original daemon predates the harness. Build each daemon from its own checkout. Build the benchmark with the corresponding engine and identical harness sources. For these samples both executables used `--dev`, `BLOOD_JOBS=2` and `BLOOD_THREADS=2`. Use `TMPDIR=/dev/shm` with a fresh PID and loopback-only network namespace. The trial order was prior, new, new, prior, prior, new.

The host was the [Ryzen 7 7700 WSL2 machine](wsl2-x86_64.md#environment) using the pinned Linux x86-64 Blood 0.0.22 compiler and Ubuntu 26.04. The scheduler used four download slots, no sharing listener and no management listener. Jobs had one payload byte each and no network activity. All measured daemons acknowledged both commands and exited successfully.
