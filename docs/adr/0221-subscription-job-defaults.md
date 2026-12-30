# 0221. Set transfer defaults for future subscription jobs

Apply the existing picker and per-job bandwidth settings to both metainfo
and magnet subscriptions. The local operator uses
`bt feeds ROOT defaults NAME rarest|sequential normal|first-last DOWNLOAD UPLOAD`.
Rates are bytes per second with the same bounds and zero semantics as other
job rates. A change advances the subscription revision under the feed lock.
Keep approvals, polling state, receipts and existing jobs intact.

Version six of the bounded feed store records these settings. Older records
use rarest-first with ordinary file edges and no per-job caps. Older clients
must refuse a store with active defaults they cannot apply. Require complete,
validated settings in the new representation. Keep the existing approval
budget and bound the additional storage independently.

Prepare all settings before the queue directory becomes visible, including
for jobs configured to start immediately. Duplicate or removed jobs keep
their prior settings. No new network authority or remote setter is added.
