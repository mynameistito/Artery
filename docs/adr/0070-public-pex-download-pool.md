# 0070. Rotate a larger bounded public PEX download pool

Public TCP downloads that explicitly enable BEP 11 already collect up to 32 pending referrals. Allow an attempt to dial up to 32 distinct endpoints from its approved bootstrap list and eligible referrals combined. Continue to try bootstrap endpoints first and rotate pending referrals by source as described in [ADR 0047](0047-pex-referral-rotation.md).

Keep at most eight active lanes. A lane closes its socket and releases its inventory and piece claims before taking another endpoint. If eligible work is waiting in the pool, a connection whose known inventory has no remaining wanted pieces can retire early. Give in-flight pieces a chance to complete or be released before retiring a peer that advertises them. Use the existing request and frame deadlines. Queue interruption, selected completion and storage errors stop further dispatch.

The existing PEX approval, source filters, frame limits and 32 pending hints still apply. A retry starts with a fresh pool. The change applies to public PEX downloads only.
