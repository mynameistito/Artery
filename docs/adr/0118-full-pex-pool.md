# 0118. Exercise all 32 endpoints in the public PEX pool

Extend the synthetic IPv4 loopback peer-pool fixture with an opt-in trial for the attempt limit in [ADR 0070](0070-public-pex-download-pool.md). Count the bootstrap publisher and the explicitly approved stalled socket toward the 32 endpoints. Introduce the remaining 30 sockets one at a time through referrals. Only the final referral has the second piece, and the fixture requires a successful exchange from every listener before accepting the byte comparison.

Keep the stalled handshake, oversized frame rejection, partial first-piece source and 45-second deadline. Handle the later referrals sequentially in one worker so the fixture can bind all 32 listeners without dedicating a blocking task to each. Run the same fixture against the direct CLI and a persisted daemon queue using synthetic peers and ephemeral loopback ports.
