# 0022 Explicit magnet resolution over uTP

Extend the standalone uTP stream with BEP 10 negotiation, BEP 9 metadata and BEP 52 hash messages. Allow `utp-resolve` and `utp-get` to use one explicit numeric endpoint. Reuse the existing metadata, identity and Merkle proof validation, and continue a magnet download on the same stream after resolution. The IP filter applies before dialing and before accepting a SYN. A seed serves only validated public metainfo, and a downloader checks the private flag before requesting piece layers or creating an output.

Retain the existing peer-wire and uTP deadlines and resource limits. Keep one metadata or hash request outstanding. Preserve ordinary uTP bitfield negotiation and the separate TCP and queue entry points. Verify with independent local processes using loopback and synthetic data.
