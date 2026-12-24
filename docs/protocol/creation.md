# Creating a torrent

Choose **Create torrent** in the desktop or press Ctrl+N. Select the source file or folder and enter a new output path. The default name comes from the source. An explicit name changes the single file's published filename or the top-level directory name. Subdirectories and their filenames stay intact. The desktop verifies the source again by default.

The command line keeps its generic defaults of `payload.bin` for a file and `payload` for a folder. Choose `create`, `create-v2` or `create-hybrid` for a file. Use `create-tree`, `create-tree-v2` or `create-tree-hybrid` for a directory. Directory commands also produce a new seed image. Supply the options after all paths.

```text
bt create-hybrid lecture.wav lecture.torrent --name "Lecture 2.wav"
bt create-tree-v2 recordings series.torrent series.image --name "Field recordings"
bt create source.bin shared.torrent --tracker https://tracker.example/announce --tracker https://backup.example/announce
bt create-hybrid lecture.wav restricted.torrent --name "Lecture 2.wav" --trackers-file approved.txt --private
bt recheck restricted.torrent lecture.wav
```

## Trackers and privacy

By default the result is public and trackerless. Pass `--tracker URL` once per tracker or `--trackers-file PATH` once. The desktop accepts the list file. Use one distinct URL per line with LF or CRLF, up to eight URLs of at most 2,048 bytes each and 16,400 bytes total. Blank lines are ignored. Use supported HTTP, HTTPS or numeric UDP tracker addresses. Do not include fragments or user information. The first URL goes into `announce`. With multiple trackers, each occupies its own [BEP 12](https://www.bittorrent.org/beps/bep_0012.html) fallback tier, in the supplied order.

A tracker list only supplies metadata. Creation performs no network calls and authorizes no announces. A recipient can read the full tracker URLs including passkeys. Keep sensitive lists outside shared directories and use a list file to avoid putting passkeys in process arguments. Protect both the list and the resulting torrent.

Select **Private torrent** or pass `--private` with exactly one tracker. [BEP 27](https://www.bittorrent.org/beps/bep_0027.html) places `private=1` inside `info`. This changes the torrent identifier. Replacing only the top-level tracker list preserves the identifier. See [private queue admission](private-queue.md) for the narrower set of transfers currently supported. The private flag supplies no content encryption.

## Files and durability

The shared encoder writes 256 KiB pieces and rejects empty payloads, unsafe names and encoded metainfo over 8 MiB. It uses [BEP 3](https://www.bittorrent.org/beps/bep_0003.html) for the v1 layout and [BEP 52](https://www.bittorrent.org/beps/bep_0052.html) for the v2 tree and piece layers. A hybrid read hashes file bytes for v2 and includes checked zero padding in the v1 digest. Keep the input unchanged through creation.

Use trusted parent directories. Artery writes the metadata to an exclusive temporary sibling, syncs the contents and publishes via a hard link that must create a new name. The filesystem must support hard links. Directory CLI commands create the image separately. A failed operation may leave an incomplete image. Recheck the image with the published torrent before seeding. The two files do not form a single crash-atomic transaction.
