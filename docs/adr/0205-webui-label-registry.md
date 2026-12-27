# 205. Durable WebUI label registries

The pinned qBittorrent API creates categories independently of assignments, accepts newline-delimited category removals and accepts comma-delimited tag deletions. Artery stores explicit categories and tags under fixed queue-root filenames. Category creation accepts an absent or empty save path and rejects other options. Category names are flat, case-sensitive labels. Explicit tags retain their existing ASCII case-insensitive matching and stored spelling.

Remove unused names atomically. Refuse the entire request when any name is assigned to an addressable public job. Clearing assignments spans per-job records and category-policy revisions, so it would require a transaction across files. Hidden jobs do not participate. The queue command lock serializes preflight with label edits. Audit succeeds before publication. Missing names are harmless.

Category and tag reads combine explicit names with visible assignments. Main-data revisions cover both collections. A matching revision returns the revision alone, and a changed or unknown revision receives a full update so removed names disappear without retaining per-client state.
