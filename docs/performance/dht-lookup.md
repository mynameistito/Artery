# Two-hop IPv4 DHT lookup latency

On 26 December 2026 UTC, all 150 measured lookups at `2e3a9dee1b96bfe092c63f31b448a5e3cb1c634a` returned exactly the expected peer. The median across the three runs was 218,314.5 ns. The second run had a median over six times that of the first. Keep the individual results when comparing changes on shared hosts.

| Run | Lookups | Minimum (ns) | Median (ns) | p95 (ns) | Maximum (ns) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 50 | 195854 | 201669 | 405568 | 1735505 |
| 2 | 50 | 198204 | 1314681 | 3883377 | 5702072 |
| 3 | 50 | 208334 | 221679 | 3526460 | 6038389 |
| Pooled | 150 | 195854 | 218314.5 | 3526460 | 6038389 |

## Method

Follow the [DHT lookup instructions](../../benchmarks/README.md#dht-lookup-latency). Run two smoke samples first and exclude them. For each run, start a fresh network namespace with only loopback and no external routes. Run the unprivileged `performance dht-lookup /work/bin/interop 50` pair and require a successful exit. Each invocation starts a new independent responder. Every sample includes a fresh socket, poller and iterative walk through the synthetic bootstrap and referral. Peer validation happens after the monotonic timer stops. The responder verifies both requested hashes. No peer connection or public DHT traffic occurs.

Compute the median from the two central sorted values. The nearest-rank p95 is observation 48 of 50 or 143 of 150 after sorting. Pool raw values before calculating the combined row.

## Environment

A disposable ssh.gift KVM guest reported an AMD EPYC 9254 host, four CPUs available to the workload (`nproc`), 7,946 MiB RAM, no swap and a 5.9 GiB root filesystem. Debian 13 x86-64 ran kernel `6.12.96+deb13-amd64`. Blood 0.0.22 `22a8a91f` with store `97d9c993` and Debian Clang 19.1.7 built the release targets serially with `BLOOD_CPU=generic`, three jobs and two threads. The measured process inherited no `BLOOD_THREADS` override. Guest scheduling and local IPC contribute to these results. They do not predict Internet latency, dedicated hardware performance or a speed advantage over another client.

## Raw elapsed nanoseconds

| Sample | Run 1 | Run 2 | Run 3 |
| ---: | ---: | ---: | ---: |
| 1 | 459899 | 3016929 | 354707 |
| 2 | 218874 | 1646813 | 214894 |
| 3 | 198504 | 3301375 | 212334 |
| 4 | 195854 | 229684 | 321806 |
| 5 | 197154 | 3883377 | 3054411 |
| 6 | 199844 | 3890407 | 212354 |
| 7 | 200574 | 2126132 | 211134 |
| 8 | 200874 | 2252914 | 2300845 |
| 9 | 199824 | 1474439 | 6038389 |
| 10 | 205524 | 250955 | 1252054 |
| 11 | 198073 | 2221164 | 2239934 |
| 12 | 206155 | 1528140 | 213995 |
| 13 | 205804 | 2242004 | 1469599 |
| 14 | 308866 | 692924 | 2242474 |
| 15 | 199294 | 1154923 | 218804 |
| 16 | 211264 | 220254 | 215074 |
| 17 | 200414 | 220464 | 4121872 |
| 18 | 199604 | 217825 | 223554 |
| 19 | 318216 | 3436417 | 217364 |
| 20 | 201584 | 217565 | 211055 |
| 21 | 202274 | 356397 | 211324 |
| 22 | 199444 | 876237 | 209504 |
| 23 | 197064 | 199504 | 1278785 |
| 24 | 197734 | 198734 | 214544 |
| 25 | 196554 | 199874 | 211724 |
| 26 | 197313 | 206744 | 210855 |
| 27 | 197954 | 198204 | 236274 |
| 28 | 204344 | 200144 | 214255 |
| 29 | 199394 | 201144 | 212664 |
| 30 | 203244 | 1032480 | 216574 |
| 31 | 200364 | 2248204 | 3526460 |
| 32 | 196464 | 3810616 | 224664 |
| 33 | 256115 | 1964158 | 212384 |
| 34 | 254655 | 2265335 | 270026 |
| 35 | 197304 | 461009 | 213124 |
| 36 | 198984 | 3293015 | 211344 |
| 37 | 198844 | 232485 | 208334 |
| 38 | 405568 | 1649872 | 2532660 |
| 39 | 382608 | 2232774 | 236155 |
| 40 | 204434 | 213344 | 215044 |
| 41 | 273495 | 1575572 | 1478479 |
| 42 | 207344 | 5702072 | 1854407 |
| 43 | 201754 | 3173023 | 219804 |
| 44 | 207394 | 3150692 | 371787 |
| 45 | 199854 | 2277785 | 528351 |
| 46 | 208724 | 3746664 | 279145 |
| 47 | 208014 | 580901 | 783216 |
| 48 | 1735505 | 276775 | 2228914 |
| 49 | 213344 | 199414 | 214594 |
| 50 | 203984 | 209205 | 210574 |
