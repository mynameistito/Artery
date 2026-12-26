# 0019. Explicit uTP queue downloads

Store the peer transport in the existing atomic job record alongside its revision and endpoints. A record without a transport uses TCP. A transport change revises the job so an active worker stops before the scheduler starts the revised job. Use only the saved protocol against the configured numeric endpoints.

Dispatch uTP after the queue validates the torrent, filters its peers and recovers the image. Reuse the queue picker, download budget, progress sampling and storage lifecycle. Each worker owns one outgoing UDP socket and one piece, requests one block at a time, and checks for cancellation between short poll waits. Keep the existing TCP session and sharing listener. Queue uTP downloads require explicit endpoints and public metainfo.

Standalone uTP uses the same address filter as queue downloads. The UDP seed checks each candidate source before acknowledging a SYN. Each accepted session pins the source endpoint as before. No new listeners, discovery services or permissions are needed for queue downloads.
