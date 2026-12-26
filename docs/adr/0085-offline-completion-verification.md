# 0085 Verify a published completion export offline

An explicit CLI check verifies the current public completion against its queue
records, publication receipt and torrent metainfo. It uses the existing
completion filesystem boundary and opens queue and export entries relative to
pinned directories. It reads the exported logical files and supplies zeroes
for torrent padding. Verification uses the existing per-piece checks and
allocates at most a piece buffer plus bounded read and metainfo storage.

The operator stops the queue and keeps its roots and the export stable during
the check. Recheck the publication and queue records before reporting success.
A successful check describes the bytes read during this invocation. It grants
no authority to move or remove data and supplies no guarantee about later
filesystem changes.

Queue preflight starts after the no-follow root walk and uses only the pinned
queue handle. Literal-name lookup caches bounded directory memberships so a
wide directory needs one traversal during payload verification. The final
record and publication checks scan their directories again with a fresh cache.
