# 0092. Bounded public queue tracker candidate rotation

Public queued downloads request 32 peers on started and regular announces. Scan replies within the existing HTTP and UDP wire limits so unusable entries before a usable endpoint cannot consume its admission slot. Continue requiring exact tracker approval, transport address checks and the queue IP filter.

Keep an ordered sweep of at most 32 unique eligible endpoints per download attempt. Consume up to eight at a time through the existing verified TCP workers. A successful refresh during a sweep can append new endpoints within its remaining capacity. Empty, failed and repeated replies preserve its order and cursor. Once the sweep drains, the next scheduled successful announce can start another sweep, allowing peers that later become available to be tried again.

Keep the existing request and worker limits for standalone tracker transfers and private queues. Seed registrations with zero left do not enter this download pool. DHT and PEX maintain their own discovery state.
