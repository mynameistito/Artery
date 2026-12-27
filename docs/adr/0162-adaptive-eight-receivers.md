# 0162. Eight independent adaptive TCP receivers

Add an opt-in `performance adaptive-eight BT DAEMON INTEROP QBIT TRANSMISSION`
trial under the existing Linux seed interop isolation checks. Keep the same
five absolute executable arguments so the namespace launcher can select the
trial by name. This trial launches only qBittorrent-nox 5.1.4, with eight
disposable HOME and XDG profiles, WebUI ports 49380–49387 and peer ports
49390–49397. Discovery stays disabled and each client receives one distinct
completed public v1 job over TCP from 192.0.2.20:49370.

The daemon shares four upload permits across all eight jobs, caps aggregate
upload at 524,288 bytes/s and applies a 2× upload ratio per job. Each synthetic
payload is 8,388,621 bytes. The trial requires a current-run snapshot with all
eight distinct jobs interested and four grants while aggregate sent bytes
are positive and below one payload. That bound puts the contention sample
before any receiver could have completed. The runner rejects invalid live
slots and requires TCP v1 sender evidence. Match each sender to its
granted job and revision. Ignore an observation where separate sender and
candidate snapshots straddle a permit change. Before aggregate sends reach
one payload, require all eight jobs to have sent data, including a first
write on a handed-off lane for a job seen waiting before that write.
Remember the earliest matching contention sample per waiting job.

Each client must reach seeding and exit cleanly. After daemon shutdown, each
file must match the source byte for byte and pass a fresh `bt recheck`.
Each settled upload counter must cover the payload and fit within its job
budget and match its settled charge. This rejects partial sends that
consumed quota without completing a block. Check the aggregate rate
through the last observed write. The sum
of all settled counters must equal that last sample and the stopped daemon
must report no active uploads.

Use the [independent queue seeding namespace](../../benchmarks/README.md#independent-queue-seeding)
with the loopback aliases and route, isolated PID and mount namespaces, and
private writable temporary space. Allow at least 192 MiB of temporary disk
space. The fixture allows 60 seconds for setup, 190 seconds for transfer
and 60 seconds for shutdown and verification. Use an outer timeout of 320
seconds with an eight-second kill grace. This is a rate-limited correctness
trial.
