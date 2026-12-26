# 0047. Rotate pending download referrals by source

Artery tries approved bootstrap endpoints first. The remaining dial budget is shared by eligible BEP 11 referrals. Selecting the first eligible hint each time lets a source with consecutive hints consume the remaining attempts before another source gets a turn.

After selecting a referral, move that source's remaining hints behind the other pending hints. Keep the order within each group and preserve independent drop tracking per source. A duplicate endpoint still receives at most one dial per attempt. A source can use another turn when there are no other eligible referrals.

Keep eight attempted endpoints and eight active lanes per transfer attempt, at most 32 pending hints, and one outstanding piece per lane. Existing BEP 3 and BEP 6 requests, rejection handling, timeouts, verification and queue retries still apply. Rotation applies to referrals already available when a lane claims work. Addresses arriving after the budget is exhausted wait for a future discovery attempt. This policy does not implement adaptive upload choking or optimistic unchoking.

On an established TCP socket, check for completed shared work every 100 ms during the handshake poll. Preserve the original handshake deadline and the queued interruption checks. Negotiated peers keep their normal final messages and Fast reply drain.
