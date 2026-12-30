# 8. Fast extension and endgame peer traffic

Artery uses the existing TCP peer connections for BEP 3 endgame and BEP 6 Fast messages. Both endpoints must advertise Fast before sending Fast frames. The seeder derives the IPv4 Allowed Fast set from the connected socket address, the torrent identifier and the first-party SHA-1 implementation. IPv6 peers negotiate the other Fast messages without an Allowed Fast offer.

Download workers share only bounded in-flight piece assemblies. A block must match a request on that connection. The first matching block fills its assembly position and the other workers cancel any outstanding copies. A complete assembly has one verifier and writer. Failed verification or writes release the claim without reporting progress.

Endgame starts when every selected missing piece has a worker and every missing block is pending, with a bounded tail and at most two live copies of a block. Chokes, rejections and disconnects release work for retry. The picker still controls initial piece selection and ignores skipped pieces. The private-torrent gate and existing frame and connection limits apply to all traffic.
