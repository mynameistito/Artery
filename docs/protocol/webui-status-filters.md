# Web API transfer status filters

Authenticated requests to `GET /api/v2/torrents/info` can filter the public queue by transfer status. The default is `all`.

| Filter | Visible transfers selected |
| --- | --- |
| `downloading` | Running, queued, checking, stalled or stopped incomplete downloads |
| `seeding` | Completed transfers with a current upload peer |
| `completed` | Transfers with current verification of every wanted file and at least one nonempty wanted file |
| `stopped`, `paused` | Paused transfers and completed transfers without a current upload peer |
| `running` | Transfers outside the stopped filter, including queued transfers |
| `active`, `inactive` | Transfers with or without a positive current upload or verified download rate |
| `stalled` | Transfers in either stalled state |
| `stalled_uploading` | Transfers with a current upload peer and zero measured upload rate |
| `stalled_downloading` | Transfers pending discovery, retry or availability |
| `checking`, `errored` | Transfers in the corresponding compatibility state |

Download observations measure verified bytes. A missing or expired sample provides no evidence of activity. A download in progress can appear inactive while awaiting a verified piece.

A verified finished selection appears in the upload-side stopped state while listing byte counters still describe the full payload. Errors are excluded from completed results.

Fully verified candidates use the compact verification record and the public catalog's wanted-file projection for default or explicit priorities. Each request examines at most 32 additional partial layouts, with one metainfo read per candidate, and admits at most 800,000 physical pieces across those candidates. If that allowance runs out, completion-dependent filters and state sorting return HTTP 400. Other listings and sync report an unknown state for affected rows and retain their normal paging behavior. Hash, category, and tag filters narrow the candidates before partial proof work. A pending command revision invalidates completion until the worker publishes a matching snapshot.

Filtering precedes sorting and paging. Unsupported values, including `moving`, return HTTP 400 even on an empty queue. Private transfers are excluded.
