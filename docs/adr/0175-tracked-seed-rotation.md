# 175. Exercise rotation through four tracker registrations

The opt-in `ARTERY_TRACKED_SCALE=16` case extends the independent-process
`interop tracked-queue-scale BT DAEMON DIR` fixture. It uses a fresh directory,
synthetic public torrents and ephemeral IPv4 loopback endpoints. The default
invocation still exercises five jobs.

Retain four download registrations and complete twelve more downloads while
those slots are occupied. Each overflow download closes its original
registration. Keep three of the initial registrations in place and use the
fourth slot to serve each waiting torrent in the order observed at the tracker.
Pause each replacement after a separate CLI process verifies its bytes. Check
BEP 3 event counts, peer identity, transfer totals and unsolicited announces
through daemon shutdown. The test uses the existing queue controls and grants.

Run the opt-in case under a 300-second process watchdog. The fixture also checks
a 240-second elapsed budget between stages. Use a disposable loopback-only
environment for process verification.
