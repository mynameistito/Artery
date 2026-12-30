# 7. Queue storage checkpoints

Queue payloads follow the piece layout and digest rules in BEP 3 and BEP 52. Checkpoints are local to one Artery queue. Torrent files, imports, backups and peer messages have no authority to supply verified-piece state.

Fast resume is opt-in. An account-private queue key authenticates a bitmap of previously verified pieces and binds it to the metainfo, payload identity, size, modification time, change time and Linux boot. The queue's exclusive writer lease and an operator-controlled local filesystem are prerequisites. Blood 0.0.22 exposes reliable change metadata on Linux but reports fallback timestamps on some other platforms. Use a narrow Linux ext-family filesystem check and fall back to whole-image verification whenever any prerequisite is missing.

Commit a checkpoint only after verification and a stable payload flush. A checkpoint can accelerate recovery from a process exit after publication. Writes after publication invalidate its payload stamp. A process exit during a write or a different boot still permits ordinary piece-by-piece recovery. Manual recheck always reads and hashes the payload.

Keep on-demand allocation as the default. An optional per-image logical byte limit bounds the image size before a download or adoption writes. The operator may request native reservation before writes. Report unsupported reservation and allocation failures explicitly. See [Queue storage](../protocol/storage.md).
