# WebUI transfer status filters

The pinned qBittorrent [API controller](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/webui/api/torrentscontroller.cpp#L537-L576) and [status predicates](https://github.com/qbittorrent/qBittorrent/blob/a423f85fc6eac2907716615091979cdde6aa3d3e/src/base/torrentfilter.cpp) distinguish running, payload activity and stalled states. Include stopped incomplete transfers in downloading, and retain the paused alias.

Use the public catalog. For activity, use positive upload or verified download rates from existing current observations. Inactive is the complement, including unavailable observations. Read each required download sample once and use it for filtering, sorting and rendering. Stalled combines the existing stalled state mappings. Running is the complement of stopped. A completed job without a current upload peer and a paused job count as stopped even if stale completion evidence prevents reporting their display state.

Validate filter names before queue access. Reject unsupported names, including moving, which Artery does not represent, with HTTP 400. Keep the existing privacy policy and listing bounds.

Classify a settled selection as completed only when the current verified file view covers every wanted file and includes at least one nonempty wanted file. Compare the queue snapshot and priority record across the observation. Check settled selections even after a pause or priority change. A verified finished selection uses the upload-side stopped state unless an eligible upload is already running. Errors never qualify as completed. Keep listing byte counters tied to the physical payload and leave engine seeding eligibility unchanged.

Compare the snapshot with the committed command revision before and after proof work. Allow an incomplete snapshot to qualify after a priority edit. Evaluate partial status proof after label and hash selection, and defer it to the returned page when the filter and sorting do not depend on it. Fully verified jobs use the compact verification record and a projection of the current priorities and wanted files from the catalog parse.

Padding can leave a selection complete before all physical pieces are verified. Use one additional validated metainfo read per partial candidate and bound those reads across each listing or sync request. Exhaustion returns HTTP 400 when completion can change membership or state sort order. Displays with independent membership and sorting use the unknown state for unproved rows and keep paging available.
