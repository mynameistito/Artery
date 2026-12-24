# Artery

Experimental native Blood BitTorrent client for controlled local transfers. The Windows CLI can create, inspect, recheck, seed and retrieve single-file v1 torrents. The desktop inspector and headless seed service share the engine. Only use synthetic data on a trusted machine. Read [SECURITY.md](SECURITY.md) before running.

## Build

Install the [Blood 0.0.22 release](https://github.com/anomalyco/blood/releases/tag/v0.0.22) with its matching standard store. Check the archive against [the reference manifest](docs/UPSTREAM.md). Windows x64 needs PowerShell 7, Clang 16+, lld-link, MSVC Build Tools and the Windows SDK. Run in an x64 developer shell. The lockfile pins the first-party UI packages.

```powershell
blood --version
blood pkg fetch
blood check
blood test --timeout 20
blood lint
blood build bt.main -o bt.exe
blood build daemon.main -o arteryd.exe
blood build desktop.main -o Artery.exe
```

## Transfer a file

Use an empty trusted directory containing the binaries and a nonempty synthetic file named payload.bin. Start a one-peer seed in one console.

```powershell
./bt.exe create payload.bin sample.torrent
./bt.exe inspect sample.torrent
./bt.exe seed sample.torrent payload.bin 51378
```

Run the receiver from a second console in the same directory.

```powershell
./bt.exe get sample.torrent copy.bin 51378
./bt.exe recheck sample.torrent copy.bin
./Artery.exe sample.torrent copy.bin
```

The seed exits after the session. Restart it for another transfer. After an interruption, run `./bt.exe resume sample.torrent recovered.bin 51378 copy.bin`. The receiver copies consecutive complete verified pieces from copy.bin into a new file and fetches the rest. All outputs require unused paths. The generated torrent names the file payload.bin regardless of input name. The client never chooses a destination from metadata.

An optional final UDP port on `seed` sends one started announce to a controlled loopback tracker. `inspect` also accepts a quoted v1 magnet and prints its normalized BTIH. It never fetches magnet metadata. Exit codes are 0 for success, 2 for usage or refused mode, 3 for invalid input or protocol failure and 4 for I/O errors.

## Persistent seeding

Save the following as session.json in a directory writable only by the operator. Relative paths resolve against the process working directory.

```json
{"torrent":"sample.torrent","source":"payload.bin","port":51378}
```

Run `./arteryd.exe session.json` or `./bt.exe daemon start session.json` in the foreground. Both recheck the whole file before listening. Run `./bt.exe daemon stop session.json` from the same directory to create session.json.stop. The service checks for that marker between peers and every half second while idle. Remove your stop marker before starting the session again. JSON lines on stdout report listening, disconnects and shutdown. This service accepts one peer at a time.

See [compatibility](COMPATIBILITY.md), [parity](FEATURE-PARITY.md), [benchmarks](BENCHMARKS.md), [architecture](ARCHITECTURE.md) and [roadmap](ROADMAP.md).
