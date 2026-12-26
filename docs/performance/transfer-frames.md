# Native transfer list frames

The [frame checker](../desktop.md#transfer-list-timings) measures how long the native desktop takes to compose and read back a populated view. It runs separately from the interactive application. It needs no user profile, queue files, network connection or active daemon.

## Reproduce on Windows x64

With Blood 0.0.22 and a verified package cache, run these commands from a clean checkout in PowerShell 7. The commands create a private scratch directory for the checker and CSV files.

```powershell
$out = (New-Item -ItemType Directory -Path (Join-Path $env:TEMP ([guid]::NewGuid().ToString()))).FullName
$env:BLOOD_JOBS = '1'
$env:BLOOD_THREADS = '1'
$env:BLOOD_DAEMON = '0'
blood pkg fetch --offline
if ($LASTEXITCODE) { throw 'Package verification failed' }
blood build frames.main --dev -o "$out/frames.exe"
if ($LASTEXITCODE) { throw 'Frame checker build failed' }
foreach ($run in 1..3) {
    & "$out/frames.exe" --measure-transfers > "$out/frames-$run.csv"
    if ($LASTEXITCODE) { throw "Incomplete run $run" }
}
```

For each list size the checker sorts synthetic transfers by name in reverse identifier order. The 1120 × 780 dark surface uses 1× backing, 42-point rows and a 340-point viewport with up to nine rows. The graph is hidden. The first warmup renders the top. The second scrolls to the bottom and changes the final job from queued to paused so that even a one-row list has distinct reference images. Both warmups compare the mounted rows with the expected range.

Twenty more frames alternate between these two states. Each frame invalidates the scene. The first timer covers stepping the UI and submitting the offscreen draw. The second covers readback into a reused buffer, including any wait for outstanding graphics work. After timing, the checker verifies the expected row and compares the full pixel digest with the corresponding warmup. It fails on a stale frame. Checks between samples affect the pacing.

These measurements exclude loading, sorting, user input, window presentation and display refresh. The timings cannot predict the frame rate of an active desktop session.

## Windows results

At `81076c7` three consecutive runs on Windows 11 Pro x64 build 26300 produced [300 checked samples](transfer-frames-windows.csv). Blood `#bf91a928` used standard store `#97d9c993`. The host had a Ryzen 7 7700 with 8 cores and 16 logical processors, 31.1 GiB of visible RAM, NVIDIA GeForce RTX 5060 Ti and AMD Radeon graphics. The checker did not identify the selected adapter. The workstation was shared with other tasks.

All times are milliseconds. Total adds submission and readback for each individual frame before sorting. The median averages ranks 10 and 11. The 95th percentile uses rank 19. The CSV includes a trial column in addition to the raw instrument fields.

| Trial | Rows | Median submit | Median readback | Median total | p95 total | Max total |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | 3.332 | 1.279 | 4.719 | 13.498 | 14.664 |
| 1 | 10 | 6.610 | 3.164 | 10.042 | 19.716 | 21.490 |
| 1 | 100 | 3.816 | 1.186 | 5.239 | 6.010 | 6.210 |
| 1 | 1000 | 3.479 | 1.182 | 4.891 | 5.798 | 6.293 |
| 1 | 10000 | 3.423 | 1.034 | 4.429 | 5.188 | 5.244 |
| 2 | 1 | 1.931 | 0.910 | 2.860 | 3.195 | 4.424 |
| 2 | 10 | 3.470 | 0.984 | 4.456 | 5.901 | 8.605 |
| 2 | 100 | 3.404 | 0.973 | 4.365 | 5.360 | 5.554 |
| 2 | 1000 | 3.367 | 1.004 | 4.409 | 4.963 | 4.999 |
| 2 | 10000 | 3.376 | 0.962 | 4.337 | 4.739 | 4.975 |
| 3 | 1 | 2.288 | 0.977 | 3.217 | 3.460 | 4.173 |
| 3 | 10 | 3.487 | 1.044 | 4.530 | 6.196 | 7.848 |
| 3 | 100 | 3.391 | 0.968 | 4.366 | 4.635 | 4.951 |
| 3 | 1000 | 3.397 | 0.996 | 4.414 | 4.986 | 5.044 |
| 3 | 10000 | 3.520 | 1.004 | 4.501 | 6.534 | 14.481 |

The 10,000-row median was 4.337–4.501 ms. One ten-row frame took 21.490 ms in the first run. The ten-row maximum in the next two runs was 8.605 and 7.848 ms. These short samples do not isolate the source of that variation.
