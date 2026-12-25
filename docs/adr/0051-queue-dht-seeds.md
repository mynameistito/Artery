# 0051. Publish verified queue seeds to a chosen loopback DHT node

`add-dht` grants read-only discovery. A daemon invocation may additionally select `--dht-seeds BOOTSTRAP` with an explicit same-family loopback sharing bind. Only a job whose saved DHT route names that exact endpoint qualifies. The option is incompatible with interface pinning, private seeding and uTP. No authorization is stored when the process exits.

Before publishing the BEP 5 wire hash and TCP port, check the current complete job and its ratio, verify the stable image, and refuse a wire topic shared with a known private queue entry. Use the existing loopback token exchange directly with the chosen node and apply the queue IP filter. Use an independent worker, cap the jobs considered per pass and use the existing queue DHT send and poll deadlines. Refresh every five minutes. No referrals are needed to publish to one specifically authorized node.

BEP 5 has no withdrawal operation. Stop refreshing after a pause, removal, authorization change or daemon shutdown. A cooperative stop can race with one send that already passed its final check. The worker sends no further requests once it observes the stop. A node can still return the old endpoint until its entry expires. The queue listener checks the current job and verifies pieces before uploads. Starting without a sharing bind closes access even if the node still returns an endpoint. A separately authorized ordinary sharing listener can still serve eligible public jobs.

The eight slots go to the lowest IDs among complete jobs with matching routes. A failed attempt holds its slot for retry. The ninth job waits until a lower ID leaves that set.
